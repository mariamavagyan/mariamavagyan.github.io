---
layout: page
permalink: /fun/gw-manifold/
title: Gravitational wave manifold explorer
description:
nav: false
---

<iframe id="gw-manifold-frame" src="{{ '/assets/html/gw-manifold/index.html' | relative_url }}" title="Interactive gravitational wave manifold explorer" loading="eager" height="1100" style="display: block; width: 100%; border: 0; border-radius: 10px; background: #0b1b29;"></iframe>

<p class="mt-2"><a href="{{ '/assets/html/gw-manifold/index.html' | relative_url }}">Open the full-window version</a></p>

<script>
  (function () {
    var frame = document.getElementById("gw-manifold-frame");
    window.addEventListener("message", function (e) {
      if (e.origin !== window.location.origin || e.source !== frame.contentWindow) return;
      var h = e.data && e.data.gwManifoldHeight;
      if (typeof h === "number" && h > 0) frame.style.height = h + "px";
    });
  })();
</script>
