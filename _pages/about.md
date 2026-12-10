---
layout: quint
nav_key: about
title: "About"
permalink: /
description: "Computational communication."
---

<div class="q-hero">
  <div class="q-portrait">
    <div class="q-portrait-outline"></div>
    <div class="q-portrait-img">
      <img src="{{ '/images/portrait-new.PNG' | relative_url }}" alt="Zhe Xu">
    </div>
  </div>

  <div>
    <p class="q-lede">
      I am a <a href="https://www.dfg.de/en/research-funding/funding-opportunities/programmes/individual/walter-benjamin" target="_blank" rel="noopener">Walter Benjamin Fellow</a> and Research Associate in the
      <a href="https://www.sw.lmu.de/ifkw/de/das-institut/organisation-und-ansprechpartner/menschen-am-ifkw/kontaktseite/zhe-xu-b7d6b0a9.html" target="_blank" rel="noopener">Department of Media and Communication</a>
      at <a href="https://www.lmu.de/en/" target="_blank" rel="noopener">LMU Munich</a>, where I serve as Principal Investigator of a
      <a href="https://www.dfg.de/" target="_blank" rel="noopener">German Research Foundation (DFG)</a> project. I am also a
      <a href="https://ptml.sjmc.wisc.edu/staff/xu-zhe/" target="_blank" rel="noopener">Research Fellow</a> at the
      <a href="https://ptml.sjmc.wisc.edu/" target="_blank" rel="noopener">Public Tech Media Lab</a>,
      <a href="https://www.wisc.edu/" target="_blank" rel="noopener">University of Wisconsin–Madison</a>.
      I hold degrees in engineering science and media studies and received my PhD in 2023 from the
      <a href="https://www.uni-koeln.de/en/" target="_blank" rel="noopener">University of Cologne</a>, with joint supervision from the
      <a href="https://www.uea.ac.uk/" target="_blank" rel="noopener">University of East Anglia</a>. At Cologne, I served as an Associate Lecturer in Media Studies and received training in natural language processing and machine learning from the
      <a href="https://cds.uni-koeln.de/en/" target="_blank" rel="noopener">Center for Data and Simulation Science</a> and the
      <a href="https://dh.phil-fak.uni-koeln.de/en/" target="_blank" rel="noopener">Department of Digital Humanities</a>. I also undertook a research stay at the
      <a href="https://www.lse.ac.uk/" target="_blank" rel="noopener">London School of Economics and Political Science (LSE)</a>.
      My research has received support from the
      <a href="https://www.dfg.de/" target="_blank" rel="noopener">German Research Foundation (DFG)</a>,
      the <a href="https://www.humboldt-foundation.de/" target="_blank" rel="noopener">Alexander von Humboldt Foundation</a>, and
      <a href="https://www.lmu.de/en/" target="_blank" rel="noopener">LMU Munich</a>.
    </p>

    <div class="q-chips">
      <span>Political communication</span>
      <span>Computational social science</span>
      <span>Computational journalism</span>
      <span>Platformization</span>
      <span>Information manipulation</span>
      <span>Socially responsible technology</span>
    </div>

    <div class="q-shead q-shead--tight">
      <h2>Good News</h2>
    </div>

    <div class="q-now">
      <div class="q-now-row">
        <div class="q-now-label">Sept. 2026</div>
        <div class="q-now-title">Joined the Public Tech Media Lab at the University of Wisconsin–Madison.</div>
        <div class="q-now-meta q-now-meta--accent">UW–Madison</div>
      </div>
      <div class="q-now-row">
        <div class="q-now-label">Nov. 2025</div>
        <div class="q-now-title">Spent time at the London School of Economics and Political Science (LSE) as a visiting researcher, with a detour to Abbey Road and the Beatles on repeat.</div>
        <div class="q-now-meta q-now-meta--accent">LSE</div>
      </div>
      <div class="q-now-row">
        <div class="q-now-label">Sept. 2024</div>
        <div class="q-now-title">Joined the Department of Media and Communication at LMU Munich.</div>
        <div class="q-now-meta q-now-meta--accent">LMU</div>
      </div>
      <div class="q-now-row">
        <div class="q-now-label">June 2024</div>
        <div class="q-now-title">Awarded a €221,430 Walter Benjamin Grant by the DFG.</div>
        <div class="q-now-meta q-now-meta--accent">DFG</div>
      </div>
    </div>
  </div>
</div>

<section class="q-section">
  <div class="q-shead">
    <h2>Selected Work</h2>
    <a class="q-kicker q-kicker--accent" href="{{ '/publications/' | relative_url }}">All research →</a>
  </div>

  <div class="q-shelf">
    {%- for p in site.data.publications.peer_reviewed %}
    {% if p.featured %}
    <a class="q-shelf-card" href="{{ p.doi }}" target="_blank" rel="noopener">
      <div class="q-cover">
        <div class="q-cover-spine"></div>
        <div class="q-cover-img">
          <img src="{{ p.cover | relative_url }}" alt="{{ p.cover_alt }}">
        </div>
      </div>
      <div class="q-shelf-meta">
        <b>{{ p.short_title | default: p.title }}</b>{{ p.short_authors }}
      </div>
      <div class="q-shelf-foot">
        <span>{{ p.short_venue }}</span><b>→</b>
      </div>
    </a>
    {%- endif %}
    {% endfor %}
  </div>
</section>
