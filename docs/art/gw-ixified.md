---
title: "Ghostwire's iX UI"
shorttitle: "Ghostwire's iX UI"
description: "migrating from Material Design to Siemens Industrial Experience (iX)"
---

# Ghostwire's iX UI

After many years of Material Design (using the famous [MUI
React](https://mui.com/) implementation), Ghostwire has moved on to [Siemens
Industrial Experience](https://ix.siemens.io/) (or "iX"[^ix] for short).

This is not just a UI component swap, but also a good time to fix at least the
worst of Ghostwire's UI crimes, most notably sticking a navigator inside the
side drawer. Apropos "drawer": probably most of Edgeshark users never realized
that there's a drawer with multiple views and navigation and thought the
hamburger to be decoration that should not be touched.

Anyway, here's how the iX-based UI now looks:

![Ghostwire with Industrial Experience UI](_images/gw-ixified.png)

- to the left is the (normally collapsed) app menu that gives access to
  Ghostwire's multiple views – yes, there's more than just the signature "wiring
  view", such as the view of _open and forwarded host ports_.

- the navigation functionality has moved into the left-hand pane that can be
  collapsed. The filter functionality has landed here and new features a small
  UX improvement: in addition to regular expressions it now interprets in plain
  mode filters like "foo,bar" to mean "foo|bar", showing all elements that
  contain "foo" or "bar".

- the navigation pane is now organized into sections such as _Host_, _Compose
  Projects & Apps_, _Kubernetes Pods_, _Standalone Containers_, or _Development
  Containers_. Individual sections can be collapsed and remember their state.

- many small fixes and improvements, such as combining multiple same-name
  top-level processes inside network namespaces into a single badge with names
  like "bash ×2".

On a side note, this is a Siemens OpenSource project and not a Siemens product:
thus, Ghostwire/Edgeshark uses the so-called _iX community theme_ and **not** the
_Siemens AG Corporate Brand Theme_.

----

[^ix]: not to be confused with the Heise Verlag ["iX"
    magazine](https://www.heise.de/ix)
