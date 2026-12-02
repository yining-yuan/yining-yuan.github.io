---
layout: site
title: "CV"
permalink: /cv/
redirect_from:
  - /resume
---
<div class="cv">
<h1>Curriculum Vitae</h1>

<h2>Education</h2>
<div class="row">
  <h3>PhD Computer Science, University of Bristol</h3><span class="when">Jan 2024 – Jan 2028</span>
  <p class="sub">Project: Prosocial Decision-Making Agents in Socio-Technical Systems.</p>
</div>
<div class="row">
  <h3>MSc Data Science, University of Bristol</h3><span class="when">Sep 2022 – Sep 2023</span>
  <p class="sub">Distinction. Dissertation: Multi-Granular Evaluation of Diverse Counterfactual Explanations.</p>
</div>
<div class="row">
  <h3>BSc Information Management and Information Systems, Dalian University of Technology</h3><span class="when">Sep 2019 – Jun 2023</span>
  <p class="sub">Overall grade 89.5/100.</p>
</div>

<h2>Publications <a href="{{ '/research/' | relative_url }}">With figures →</a></h2>
{% assign papers = site.publications | sort: "date" | reverse %}
{% for p in papers %}
<div class="row">
  <h3><a href="{{ p.url | relative_url }}">{{ p.title }}</a></h3><span class="when">{{ p.venue_short }}{% if p.status %} · {{ p.status }}{% endif %}</span>
  <p class="sub">{{ p.authors | replace: "Y. Yuan", "<strong>Y. Yuan</strong>" }}</p>
</div>
{% endfor %}

<h2>Experience</h2>
<div class="row">
  <h3>Research Associate, PolicyBristol, University of Bristol</h3><span class="when">May 2026 – now</span>
  <ul>
    <li>Built reproducible Python pipelines that aggregate deprivation indicators from UK national sources.</li>
    <li>Developed an interactive data-story website on deprivation and inequality in Bristol, covering education, housing, health and economy, with ten-year trend charts and ranked comparisons against other major cities.</li>
  </ul>
</div>
<div class="row">
  <h3>Data Scientist, Ask-JGI, University of Bristol</h3><span class="when">Sep 2025 – Sep 2026</span>
  <ul>
    <li>Handled 20 research queries providing AI support across the university, scoping problems with non-specialist researchers in medicine, social policy, history and the arts.</li>
    <li>Worked in a team delivering NLP and topic modelling, probabilistic record linkage, Bayesian and multilevel statistical modelling, automated data-extraction pipelines, and web-based research tools.</li>
    <li>Developed a statistical pipeline to discover and confirm musical features predicting listener preference across 800 AI-generated chord progressions and a 5-session repeated-listening study.</li>
  </ul>
</div>
<div class="row">
  <h3>Teaching Assistant, University of Bristol</h3><span class="when">Jan 2024 – now</span>
  <ul>
    <li>Co-supervised a bachelor's thesis on building trustworthy LLMs for coding tasks; the paper is under review.</li>
    <li>Created labs for <a href="https://uob-coms30094.github.io/2026/">COMS30094 Intelligent Agents (2026)</a>, a final-year unit on intelligent agents and multi-agent systems: gridworld agents, search and rescue coordination, strategic interactions, learning agents, and multi-LLM agents. Also created the coursework, on norms and learning in a factory environment.</li>
    <li>Supported and graded master's courses in data visualisation, NLP and statistics.</li>
  </ul>
</div>
<div class="row">
  <h3>Product Support Intern, SAP, Dalian</h3><span class="when">Jun 2022 – Sep 2022</span>
  <ul>
    <li>Developed an automatic email notification system in Python.</li>
    <li>Provided back-end system testing and debugging for international customers.</li>
  </ul>
</div>
<div class="row">
  <h3>Remote Intern, World Association for Sustainable Development, London</h3><span class="when">Mar 2022 – Jun 2022</span>
  <ul>
    <li>Bibliographic work on knowledge management; data entry and analysis for several international projects.</li>
  </ul>
</div>

<h2>Talks</h2>
<div class="row">
  <h3>Social AI and Multi-Agent Systems at Bristol</h3><span class="when">Apr 2025</span>
  <p class="sub">CCAIS Seminars, online.</p>
</div>
<div class="row">
  <h3>MAS for Tackling Social Dilemmas</h3><span class="when">Mar 2025</span>
  <p class="sub">AI UK, London.</p>
</div>

<h2>Awards and scholarships</h2>
<div class="row">
  <h3>University of Bristol – China Scholarship Council Joint PhD Scholarship</h3><span class="when">Jan 2024</span>
</div>
<div class="row">
  <h3>First Prize, China Undergraduate Mathematical Contest in Modelling</h3><span class="when">Feb 2022</span>
</div>
<div class="row">
  <h3>Third Prize, China Undergraduate Market Research and Analysis Competition</h3><span class="when">Sep 2021</span>
</div>
</div>
