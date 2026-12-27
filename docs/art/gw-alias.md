---
title: "Ghostwire's NIC Alias Handling Fixed"
shorttitle: "Ghostwire NIC Aliases"
description: "finally paying an old technical debt."
---

# Ghostwire's NIC Alias Handling Fixed

Since its first days back in early 2018
[Ghostwire](https://github.com/siemens/ghostwire)  carried the technical debt of
me foolishly misappropriating the seemingly unused "[alias
names](/art/nicknames.md)" of network interfaces for user-space custom container
network names. I've never seen it in use in all that years and, anyways, I
couldn't imagine that I would ever need more than one user-space "alias".
(_facepalm_)

Forward the years and Moby introduced "_Allow multiple macvlan networks to share
a parent_" in commit
[528ffa9cae](https://github.com/moby/moby/commit/528ffa9cae) in June 2024 as
part of v27.0.1. However, I only noticed quite some time later and rather by
accident, this unfortunately completely went under my radar.

Good news: as part of maintenance work on Edgeshark this technical dept is now
fixed since v2.11.0
([7fdaad3de9](https://github.com/siemens/ghostwire/commit/7fdaad3de929bc10f4ecc6120e2872380756fa95)).
The old `alias` field of network interface discovery JSON data is kept as is
with its broken semantics and deprecated. The following two new fields have been
introduced with the affected decorators being updated, all the while preserving
upwards compatability:

1. `ifalias` is a new optional field indicating the "alias name" of a network
   interface.
2. `altnames` is a new optional field with a list of "alternate names" for a
   network interface.
