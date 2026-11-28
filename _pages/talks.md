---
title: "Talks"
layout: gridlay
sitemap: false
permalink: /talks/
---

## Talks

Invited and industrial talks, and conference tutorials. Materials for each tutorial are on the [tutorials page]({{ site.url }}{{ site.baseurl }}/tutorials/).

<div class="jumbotron">
### Invited Talks
{% bibliography --query @misc[keywords = talk] %}
</div>

<div class="jumbotron">
### Industrial Talks
{% bibliography --query @misc[keywords = industrialtalk] %}
</div>

<div class="jumbotron">
### Tutorials
See the dedicated [tutorials]({{ site.url }}{{ site.baseurl }}/tutorials/) page for full materials, or the list below for the complete record.
{% bibliography --query @misc[keywords = tutorial] %}
</div>

