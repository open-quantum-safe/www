---
layout: default
parent: Algorithms
grand_parent: liboqs
title: XMSS
---

# XMSS

{% include sig_stfl_warning.md %}

See the [overview of stateful signatures in liboqs](overview) for how applications must manage the secret key's state.

{% capture datasheet %}{% include liboqs/docs/algorithms/sig_stfl/xmss.md %}{% endcapture %}
{{ datasheet | remove_first: "# XMSS" }}
