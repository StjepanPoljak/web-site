+++
title = 'Tracing a KVM Guest from the Host, Part 2: Upstream feedback on eBPF over vsock'
date = 2026-12-12T12:00:00+01:00
series = ["Hearth"]
series_order = 16
tags = ["KVM", "eBPF", "Virtio", "vsock", "Tracing", "Linux Kernel", "Upstream"]
featureimage = "images/hearth-vsock-bpf-session.svg"
+++

![A session between Hearth and the guest's BPF loader over vsock](/images/hearth-vsock-bpf-session.svg)

In the [previous article](/posts/tracing-kvm-guests-with-virtio-bpf/), I have
shown how we could use the existing virtio infrastructure in the Linux kernel to
trace the guest OS with eBPF without restarting or modifying the guest. It was a
proof of concept that I thought was good enough and wanted to hear the opinion
from the Linux kernel community.

However, when going through some annoyances in the PoC, like vendor and device
ID, which would definitely be problematic upstream, I realized I could make it
work also over the vsock mechanism.

## From a virtio device to vsock

A new virtio device needs an ID from the virtio specification and every VMM
would have to implement it; vsock is already there: guest and host get
ordinary sockets, carried by virtio-vsock, which the guest kernel already has a
driver for. Hearth only needed the device side, a small virtio-vsock device of
its own that answers this one service.

So the driver became a kernel thread. If the kernel's command line has
`bpf_loader.enable=1`, which Hearth adds when it gets `--bpf-vsock`, the thread
connects to the host on port 191 and answers requests one at a time. Each
request and reply is a `le32` length followed by the struct:

```
  host (VMM)                              guest
                                          kthread: connect(2, 191)
            <---- vsock REQUEST ---------
            ----- vsock RESPONSE ------->
  BPF_MAP_CREATE, RINGBUF 64 KiB  ------>  kern_sys_bpf()
            <---- map_fd ----------------
  OP_RINGBUF map_fd  ------------------->  bpf_map_get_pages(),
                                           keeps a map reference
            <---- 18 page addresses -----
  BPF_PROG_LOAD, insns + "GPL"  -------->  kern_sys_bpf()
            <---- prog_fd ---------------
  BPF_RAW_TRACEPOINT_OPEN prog_fd  ----->  kern_sys_bpf()
            <---- link_fd ---------------

                    events: no messages, no exits
                                          exec -> program runs,
                                          record in the ring buffer
  reads the producer position,
  the record, and writes the
  consumer position, all in
  guest memory

  OP_CLOSE link_fd  -------------------->  close_fd(): detached
            <---- 0 ---------------------
```

Ports up to 1023 are reserved: with vhost-vsock, only a privileged process on
the host can listen on them. `bpf_loader.port` can choose another one in that
range.

The request kept its shape from part 1, with one change. Part 1 had a fixed
array of four buffer descriptors, which was both a limit and a waste. Now
`nr_bufs` descriptors come first, then the `union bpf_attr`, then the buffers.
To load an empty fentry program, Hearth sends a length of 164, then:

```
   off  field                     value
     0  op                        1    VSOCK_BPF_OP_BPF
     4  arg                       5    BPF_PROG_LOAD
     8  attr_size                 112
    12  nr_bufs                   2
    16  bufs[0].attr_off, .len    8, 16    insns
    24  bufs[1].attr_off, .len    16, 4    license
    32  attr: prog_type           26   BPF_PROG_TYPE_TRACING
          insn_cnt                2
          insns, license          0    filled in by the guest
          expected_attach_type    24   BPF_TRACE_FENTRY
          attach_btf_id           the BTF ID of the traced function
   144  buffer 0                  r0 = 0; exit
   160  buffer 1                  "GPL"
```

The loader copies the attr into a zeroed `union bpf_attr`, writes each buffer's
address at its `attr_off` and calls `kern_sys_bpf()`. As with `bpf()` itself, a
shorter attr reads as zeroes and a longer one is accepted only if the part the
kernel doesn't know is all zero.

## Giving the host a ring buffer's pages

Part 1 added `bpf_ringbuf_phys()`, which only ring buffers had and which
returned physical addresses. For the RFC it became a map operation,
`map_get_pages`, that gives the `struct page`s `mmap()` would map, in the same
order, and lets the loader turn them into addresses. It follows the
`snprintf()` pattern: it fills up to `max` pages and returns how many there
are, so a call with `max` 0 sizes the array.

Only maps whose pages never change may implement it. A ring buffer's pages are
allocated once, at creation and the loader keeps a reference to the map until
the host closes it, so the addresses the host has stay valid.

I also considered a scatterlist. It would fit a virtio device that hands pages
to the host in a virtqueue, but here the pages never go through one: their
addresses are just numbers in a reply and vsock copies the reply like any
other data.

## Replacing programs while the guest runs

Hearth got a small QMP monitor, so a script can drive the loader while the
guest runs:

```
{"execute": "bpf-load", "arguments": {"path": "trace.bpf.o", "attach": true}}
{"execute": "bpf-detach", "arguments": {"id": 1}}
{"execute": "bpf-unload", "arguments": {"id": 1}}
{"execute": "bpf-list"}
```

A reload loads and attaches the new programs before unloading the old ones,
so no events are missed in between, and a program the verifier rejects leaves
the running ones alone. Several programs can share one ring buffer.

## Sending the RFC

The series was two patches on Linux 7.4-rc1, 452 added lines: `map_get_pages`
and the loader, with its boot parameters documented. The cover letter
explained the design, compared it with earlier work, and asked three
questions: vsock or a virtio device, whether the trust model was enough and
whether `map_get_pages` was the right interface.

The closest earlier work was
[virtio-trace](https://lore.kernel.org/all/20120724023657.6600.52706.stgit@ltc189.sdl.hitachi.co.jp/),
merged in Linux 3.7: it spliced ftrace's pages to the host without copies,
but through an agent in the guest. In 2024, Joel Fernandes
[suggested](https://lore.kernel.org/all/CAEXW_YR5weKdRD3DfJCUPr4eyXtj=HgTqw0=oV_0Kh2VDVhDdg@mail.gmail.com/)
the VMM could pass BPF programs to the guest, for paravirtualised scheduling.
I found no loader in a guest kernel.

## What upstream said

Two review bots answered within the hour. There were a lot of issues. But, this
was just an RFC so I didn't bother much. I was just interested in upstream
opinion: whether they would accept something like this at all.

Then the people. Stefan Hajnoczi:

> Someone who can use this feature has a great deal of knowledge and control
> over the guest. I think this should be done in guest userspace.

He agreed that vsock was a better fit than a new virtio device and suggested
refusing to run in confidential guests or under lockdown in any case. Alexei
Starovoitov, who maintains BPF:

> Agree. We're not going to expose kern_sys_bpf() to the host.

He pointed to work by Andrea Righi on sharing BPF arena pages between host and
guest: a guest program writes events into pages the VMM maps, so an agent in
the guest only loads the program and never copies events. Stefano Garzarella,
who maintains vsock, agreed that vsock and an agent in the guest is the best
approach.

## Final thoughts

The answer is fair. A loader in the kernel is a door into it, and a kernel
that builds it in has to trust whoever is on the other side of a socket.
Whether that is acceptable is exactly what maintainers are there to decide.

The discussion is on-going, though (kind of). You can follow the RFC thread on
[lore](https://lore.kernel.org/all/20261210185254.555018-1-stjepan.poljak@gmail.com/).

Also link to the code on GitHub: [Hearth](https://github.com/StjepanPoljak/Hearth/tree/vsock-bpf).
