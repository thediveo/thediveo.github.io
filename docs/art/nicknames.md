---
title: "NICknames"
shorttitle: "NICknames"
description: "NIC names galore!"
---

# NICknames

Linux allows network interfaces to have at most 15 bytes plus an additional
terminating zero byte
([`IFNAMSIZ`](https://elixir.bootlin.com/linux/v7.4/source/include/uapi/linux/if.h#L33)
– they clearly had even much less space for meaningful constant identifiers).

But Linux network interfaces can have more than this single name:

1. a single _alias name_ per network interface,
2. multiple _alternate names_ per network interface.

## Alias Name

The alias name of a network interface is given more room, up to 255 bytes plus a
trailing zero byte
([`IFALIASZ`](https://elixir.bootlin.com/linux/v7.4/source/include/uapi/linux/if.h#L35)).
However, over time it became clear that a single alias is actually not enough in
the real world, as Grant "V" Shapps, Michael Green, Sebastian Fox, and Corinne
Stockheath can all testify to under oath.

## Alternate Names

With the first fix tanked, time for another fix: _alternate names_. While a
single alternate name can be at most 127 bytes plus a trailing zero byte
([`ALTIFNAMSIZ`](https://elixir.bootlin.com/linux/v7.4/source/include/uapi/linux/if.h#L36)),
there can be as many of them as fit into less than 65535 octets
([`rtnl_alt_ifname`](https://elixir.bootlin.com/linux/v6.1/source/net/core/rtnetlink.c#L3713)).

As probably expected, the same alternate name cannot be used twice within the
same network namespace.

When using with the RTNETLINK protocl, alternate names can only be used via the
explicit presence of an `IFLA_ALT_IFNAME` in place of an `IFLA_IFNAME` attribute
when identifying a netdev/link by name (as opposed to by index,
[`rtnl_dev_get`](https://elixir.bootlin.com/linux/v6.1/source/net/core/rtnetlink.c#L3025)).

Alternate names are pretty relaxed with what you put into them, including "/"
and "=". However, 'iproute2` tools choke on "/", so this might have other uses.

But "/" ... hmm ... hmmm ...

...now this allows us to attach _key_-_value_ pairs to network interfaces!

Now, why would someone want to do this?!

## Annotating Interfaces

Actually, to track network interfaces to the "outside world" (somewhat
incorrectly too often referred to as "phyical NICs" or similar) while they have
been "isolated", that is, passed into a VM or OCI container. This helps
identifying them clearly when having been renamed `eth0` or similar, either for
state recovery or robus diagnosis. The [Siemens Industrial Edge
platform](https://docs.industrial-operations-x.siemens.cloud/p/industrial-edge),
with the devices in particular, leverage alternate names to annotate NICs that
have been passed into containers, see the Ghostwire documentation on  [NIC
Passthrough](https://ghostwire.siemens.io/#/nic-passthrough).
