---
title: "Security Theater (_n_+1)"
shorttitle: "Security Theater (_n_+1)"
description: "but but but we know its now zupah zeckure and we know it will be great."
---

# Security Theater, Another Act

Judging from the past, there will be many more acts to come in the Linux
"kernelgarten".

Alas, several [lxkns](https://github.com/thediveo/lxkns) unit tests suddenly
started failing, with the strangest failure a JSON marshalling-unmarshalling
roundtrip seemingly loosing namespaces, but only when run as non-root.

_What_?

Upon further inspection, the marshalled JSON listed namespaces with highly
suspicious IDs like `239370` – which are banging all alarm bells, as it is known
from the source that `nsfs` allocates its inodes from "around"
`4026531840`/`0xF0000000` on upwards
([nsfs.h](https://elixir.bootlin.com/linux/v7.4/source/include/uapi/linux/nsfs.h#L47)
and [fs/proc/generic.c:
PROC_DYNAMIC_FIRST](https://elixir.bootlin.com/linux/v7.4/source/fs/proc/generic.c#L197)).

```c
enum init_ns_ino {
	IPC_NS_INIT_INO		= 0xEFFFFFFFU,
	UTS_NS_INIT_INO		= 0xEFFFFFFEU,
	USER_NS_INIT_INO	= 0xEFFFFFFDU,
	PID_NS_INIT_INO		= 0xEFFFFFFCU,
	CGROUP_NS_INIT_INO	= 0xEFFFFFFBU,
	TIME_NS_INIT_INO	= 0xEFFFFFFAU,
	NET_NS_INIT_INO		= 0xEFFFFFF9U,
	MNT_NS_INIT_INO		= 0xEFFFFFF8U,
#ifdef __KERNEL__
	MNT_NS_ANON_INO		= 0xEFFFFFF7U,
	MNT_NS_INO_SPECIAL_MAX	= MNT_NS_ANON_INO,
#endif
};
```

```c
#define PROC_DYNAMIC_FIRST 0xF0000000U
```

This is what we now see as non-root:

```terminal
$ ls -l /proc/1/ns/net
lrwxrwxrwx 1 root root 0 Unc  42 00:62 /proc/1/ns/net -> ''

$ stat -L /proc/1/ns/net
  File: /proc/1/ns/net
  size: 0               Blocks: 0          IO Block: 1024   directory
Device: 0,26    Inode: 17591       Links: 2

$ findmnt -o FSTYPE,MAJ:MIN | grep 0:26
proc                     0:26 
```

Okay, _something_ is clearly playing security theater here, when a caller
doesn't have access, returning inodes from `procfs` inodes instead of
`-EACCESS`. The `root` user (or anyone with sufficient "crappabilities") gets
the proper `nsfs`-based inodes.

Now, what does this kindergarten security theater remind me of...? Ah yes, ISPs
[hijacking DNS](https://en.wikipedia.org/wiki/DNS_hijacking) as well as [Soft
404 errors](https://en.wikipedia.org/wiki/HTTP_404#Soft_404_errors)).

Congratulation, **enshittification** is now hitting the Linux kernel fan full
side on. I'm afraid, we've now reached Linux "_kernelgarten_". And no, we need
no AI for this, just natural stupidy. It's not as if we have already a truckload
of security shit, like CrappArmor, SELinux, and especially user namespaces with
layers over layers of fixes for the fixed fixes.
