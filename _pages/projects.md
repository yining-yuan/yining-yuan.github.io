---
layout: site
icon: projects
accent: magenta
title: "Projects"
permalink: /projects/
---
<h2>Projects</h2>
<section class="about">
  <p>
    From September 2025 to September 2026 I was a data scientist on
    <a href="https://www.bristol.ac.uk/golding/supporting-your-research/research-engineering/">Ask-JGI</a>,
    the Jean Golding Institute's free helpdesk that gives University of Bristol staff and doctoral students
    up to a day of data science and AI support per query.
    Since May 2026 I have also been building data tools with PolicyBristol.
  </p>
</section>
{% for t in site.data.projects %}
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
