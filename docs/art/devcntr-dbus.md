---
title: "Accessing the systemd API from DevContainers"
shorttitle: "systemd from DevContainer"
description: "more CrappArmor security theater."
---

# Accessing the systemd API from Development Containers

systemd provides the [`org.freedesktop.systemd1` dbus
API](https://www.freedesktop.org/software/systemd/man/latest/org.freedesktop.systemd1.html).
This is actually accessible via two differend endpoints:

- the usual `/run/dbus/system_bus_socket` system dbus endpoint,
- but also on the "private" `/run/systemd/private` endpoint.

The fun now is that the private endpoint after bind-mounting it into a devcontainer...

```json
"mounts": [
    "type=bind,source=/run/systemd/private,target=/run/systemd/private"
],
```

...is now accessible by any root process inside the development container
without any shenanigans.

In contrast, successful access to systemd via the bind-mounted system dbus
additionally requires putting AppArmor out of its misery. And no, devcontainers
cannot bring their own suitable profile with them, you would be forced to
download it separately and then install it in order to use a devcontainer. This
is part of performative security.

Anyway, here's the correct devcontainer configuration for this use case.

```json
"securityOpt": [
    "apparmor=unconfined"
],
"mounts": [
    "type=bind,source=/run/dbus/system_bus_socket,target=/run/dbus/system_bus_socket"
],
```

There is actually at least one difference between the systemd private endpoint
and reaching systemd via the system dbus: unit client references only work via
system dbus, not with the private systemd API endpoint. But this is a separate
rabbit hole. The reasoning might have been along the lines of "if you are
passing the system bus into a devcontainer then someone might actually do
something with it!" Seriously, it's already the _system_ bus, what do you
expect?

Considering that the private systemd endpoint is accessible without disabling
CrappArmor, welcome to The Security Theater!
