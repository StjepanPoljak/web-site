+++
title = 'Tracing a KVM Guest from the Host: BPF Programs over Virtio'
date = 2026-12-06T12:00:00+01:00
draft = true
series = ["Hearth"]
series_order = 14
tags = ["KVM", "eBPF", "Virtio", "Tracing", "Linux Kernel", "Rust"]
featureimage = "images/hearth-virtio-bpf.drawio.svg"
+++

<p align="center">
  <img src="/images/hearth-virtio-bpf.drawio.svg" alt="virtio-bpf">
</p>

## Motivation

Hearth can already stop a guest at a function: `--break start_kernel`
puts the address into a debug register, and KVM exits to Hearth each
time the guest gets there. But x86 has only four debug registers, and
every hit is a full exit to user space, a few microseconds each.

I wanted what we have on the host: write a small eBPF program, attach
it to a tracepoint, and get events out cheaply, only from the outside.

## How the kernel traces itself

eBPF does not insert hooks of its own. It attaches to the ones the
kernel already has, and most of those are patched code:

- **Static tracepoints** (`TRACE_EVENT`, e.g. `sched_switch`) compile
  to a 5-byte `nop`, a jump label. Enabling the tracepoint rewrites it
  into a `jmp` to code that calls the registered probes.
- **kprobes** write an `int3` over an instruction, and run the
  displaced instruction from a copy when the trap is handled.
- **fentry/fexit** use the `nop5` that `gcc -mfentry` puts at the start
  of every function, patched into a call to a generated trampoline.

All of these run *inside* the kernel that loaded the program: to a
program on the host, the guest's functions are just bytes in guest
memory. So the program has to run in the guest, while the host writes
it, loads it and reads its output, and virtio is how they talk.

## The idea

The guest gets a small driver, once, built into its kernel. After that,
every new program is compiled on the host and loaded at runtime, with
no change to the guest:

``` mermaid
flowchart LR
    subgraph Host
        C["exec.bpf.c"] -- "clang -target bpf" --> O["exec.bpf.o"]
        O --> H["Hearth<br/>virtio-bpf device"]
        R["ring buffer reader<br/>(thread)"]
    end
    subgraph Guest kernel
        D["virtio-bpf driver"] -- "kern_sys_bpf()" --> V["verifier, JIT"]
        V --> P["program on<br/>sched_process_exec"]
        P -- writes --> RB["BPF ring buffer"]
    end
    H -- "requests (virtqueue)" --> D
    D -- replies --> H
    RB -. "read straight from<br/>guest memory" .-> R
```

The driver does not understand BPF: it runs the `bpf()` commands it is
given through `kern_sys_bpf()`, which the kernel's own light skeleton
loaders use, so the guest's verifier checks everything as usual. And
events never cross a virtqueue: Hearth has all of guest RAM mapped, so
it reads the ring buffer's pages directly, costing the guest no exits.

## What Hearth does with exec.bpf.o

The program is plain C, with no headers and no libbpf:

```c
__attribute__((section("tp_btf/sched_process_exec"), used))
int exec(void *ctx)
{
	char *comm = bpf_ringbuf_reserve(&events, 16, 0);

	if (!comm)
		return 0;
	bpf_get_current_comm(comm, 16);
	bpf_ringbuf_submit(comm, 0);
	return 0;
}
```

Hearth never runs or checks it. It is a very small loader, which first
takes the instructions out of the object file: the 120 bytes of the
`tp_btf/` section. clang cannot know where `events` will be, so it
loads 0, and adds a relocation saying that this is the ring buffer:

```
0: 18 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00  r1 = 0 ll   <- &events
2: b7 02 00 00 10 00 00 00                          r2 = 16
3: b7 03 00 00 00 00 00 00                          r3 = 0
4: 85 00 00 00 83 00 00 00                          call 131    bpf_ringbuf_reserve
```

Once the guest has created the ring buffer, Hearth puts its file
descriptor, say 3, into that instruction, and marks the source register as
`BPF_PSEUDO_MAP_FD`, so the verifier puts in the map's real address
when it loads the program, as it does for libbpf:

```
before: 18 01 00 00 00 00 00 00 ...  r1 = 0 ll
after:  18 11 00 00 03 00 00 00 ...  r1 = map fd 3
```

The helper calls need nothing, as helpers are numbered. The tracepoint
is in the section's name, and Hearth looks up its BTF type, the
`btf_trace_sched_process_exec` typedef, in the *guest* kernel's
vmlinux. The rest of the file is ignored.

Then the guest kernel verifies the program, JIT-compiles it and attaches
it, and Hearth prints each record the program writes, as text.

## One queue, one question at a time

In virtio, the device can only write into buffers the driver posted.
Here, the *device* asks, and each question depends on the last answer:
Hearth cannot load the program before it knows the ring buffer's fd.
So the driver keeps one chain on the queue: its reply to the last
request, and room for the next. No request IDs, no second queue:

``` mermaid
sequenceDiagram
    participant H as Hearth (device)
    participant D as Guest driver
    D->>H: chain: [reply: none | room]
    H->>D: BPF_MAP_CREATE, ring buffer of 64 KiB
    D->>H: [reply: map fd | room]
    H->>D: BPF_PROG_LOAD, tracing program for btf_trace_sched_process_exec
    D->>H: [reply: program fd | room]
    H->>D: BPF_RAW_TRACEPOINT_OPEN with the program fd
    D->>H: [reply: link fd | room]
    H->>D: RINGBUF: where are the map's pages?
    D->>H: [reply: physical addresses | room]
    H->>D: chain returned empty: no more requests
```

A request carries one `bpf()` command. But a `union bpf_attr` holds
pointers, and Hearth's mean nothing in the guest, so the request
carries the memory they point to, and says where each address goes:

```c
struct virtio_bpf_req {
	__le32 op;          /* run a bpf() command, or get a ring buffer's pages */
	__le32 arg;         /* the bpf() command, or the map's fd */
	__le32 attr_size;
	__le32 nr_bufs;
	struct {
		__le32 attr_off;  /* where in the attr this buffer's address goes */
		__le32 len;
	} bufs[4];
	__u8 data[];        /* the attr, then the buffers */
};
```

For `BPF_PROG_LOAD`, the instructions' address goes to offset 8 of the
attr (`insns`), and that of `"GPL"` to 16 (`license`). The driver never
checks which command it runs, so another one needs no driver change.

## Reading a ring buffer from outside the kernel

A BPF ring buffer is a consumer position page, a producer position page,
and the data pages, allocated one by one, so scattered over guest RAM.
Where they are is private to `kernel/bpf/ringbuf.c`, and the only way
to reach them is to `mmap()` the map into a user process, as libbpf
does. A driver has no process, so this is the one change I made to BPF
itself, a 20-line accessor:

```c
int bpf_ringbuf_phys(struct bpf_map *map, u64 *addrs, int max)
{
	struct bpf_ringbuf *rb;
	int i, n;

	if (map->map_type != BPF_MAP_TYPE_RINGBUF)
		return -EINVAL;
	rb = container_of(map, struct bpf_ringbuf_map, map)->rb;
	n = rb->nr_pages - RINGBUF_PGOFF;
	if (n > max)
		return -E2BIG;
	for (i = 0; i < n; i++)
		addrs[i] = page_to_phys(rb->pages[RINGBUF_PGOFF + i]);
	return n;
}
```

From `RINGBUF_PGOFF` on, `pages[]` is already in that order. Hearth then
does what libbpf's `ring_buffer__poll()` does, in guest physical memory:
reads `producer_pos`, decodes the records, and writes `consumer_pos`.

## Bumps along the way

- **The verifier log is lost.** It is written with `copy_to_user()`,
  which refuses a kernel buffer, so a failed load only gives an errno.
- **Raw tracepoints take their name from user space.** My first
  `raw_tp/` program got `-EFAULT`: `BPF_RAW_TRACEPOINT_OPEN` copies the
  name with `strncpy_from_user()`, even for the kernel. I kept that fix
  aside and moved to `tp_btf`, which passes no name.
- **`tp_btf` needs BTF.** Hearth reads the guest kernel's `.BTF` for the
  tracepoint's type ID, and Linux 7.4 widened BTF's `vlen` to 24 bits:
  my first parser got lost at a type with more than 65535 members.
- **Busybox doesn't always exec**: it runs `ls` in its own process.

## The result

Booting an initramfs that runs a few commands, Hearth prints each one:

```
virtio-bpf: exec.bpf.o for tracepoint sched_process_exec (BTF type 90317).
virtio-bpf: attached; printing what the program writes.
virtio-bpf: init
virtio-bpf: busybox
Hello from a child shell.
virtio-bpf: cat
virtio-bpf: sh
virtio-bpf: sleep
Guest powered off.
```

The kernel side is two patches on top of Linux 7.4-rc1, 266 added lines
and none changed: the ring buffer accessor, and the driver of about 170
lines. Hearth's side, including the BTF lookup, is about 300.

## Final thoughts

This is a proof of concept: one program, never unloaded, a made-up
device ID, and polling that can miss the last events before power-off.
But the idea holds up: the guest keeps its verifier and its JIT, the
host decides what to trace, and events cross with no copies or exits.

It does mean trusting the host: the driver lets it run code in the
guest kernel. For an ordinary VM that changes little, as the host can
already read and write all guest memory. But confidential VMs (Intel
TDX, AMD SEV-SNP) exist so that the guest need not trust the host, and
it would be a hole there: a real driver must be opt-in, and off in them.

Next, I would like the device to keep a chain on the queue, so the host
can detach and load programs at any time, and to read typed tracepoint
arguments, like the full path being executed, from the same BTF.

The code is tagged `virtio-bpf-v1` in both repositories: see
[Hearth](https://github.com/StjepanPoljak/Hearth/tree/virtio-bpf-v1) and
[the two Linux patches](https://github.com/StjepanPoljak/linux-virtio-bpf/compare/v7.4-rc1...virtio-bpf-v1).
