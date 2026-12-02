---
layout: site
icon: research
title: "Research"
permalink: /research/
redirect_from:
  - /publications/
---
{% assign papers = site.publications | sort: "date" | reverse %}

<h2>Conference papers</h2>
{% for p in papers %}{% if p.kind == "conference" %}
{% include paper-row.html %}
{% endif %}{% endfor %}

<h2>Workshop papers</h2>
{% for p in papers %}{% if p.kind == "workshop" %}
{% include paper-row.html %}
{% endif %}{% endfor %}
