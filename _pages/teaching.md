---
layout: site
icon: teaching
accent: violet
title: "Teaching"
permalink: /teaching/
---
<h2>Teaching</h2>
{% for t in site.data.teaching %}
<article class="paper">
  {% if t.url %}<a class="paper-fig" href="{{ t.url }}" aria-label="{{ t.title | escape }}">{% else %}<span class="paper-fig">{% endif %}
    <img src="{{ t.figure | relative_url }}" alt="" loading="lazy">
  {% if t.url %}</a>{% else %}</span>{% endif %}
  <div class="paper-text">
    <p class="venue">{{ t.role }} · {{ t.when }}</p>
    <h3>{% if t.url %}<a href="{{ t.url }}">{{ t.title }}</a>{% else %}{{ t.title }}{% endif %}</h3>
    <p class="summary">{{ t.summary }}</p>
    {% if t.links %}<p class="links">
      {% for l in t.links %}{% if l.url %}<a href="{{ l.url }}">{{ l.label }}</a>{% else %}<span>{{ l.label }}</span>{% endif %}{% endfor %}
    </p>{% endif %}
  </div>
</article>
{% endfor %}
