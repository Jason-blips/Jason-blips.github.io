---
layout: academic
permalink: /
title: "Zhuoran Fu"
description: "Zhuoran Fu, Computer Science undergraduate and research intern at the University of York."
updated: 2026-12-10
---

<main class="container page-content">
  <header class="page-heading">
    <h1>{{ site.author.name | escape }}</h1>
    <p>latest update: <time datetime="{{ page.updated | date: '%Y-%m-%d' }}">{{ page.updated | date: '%B, %Y' }}</time></p>
  </header>

  <div class="profile">
    <div class="bio">
      <p>Hi, I’m Zhuoran Fu (付卓然), a BSc (Hons) Computer Science student at the <a href="https://www.york.ac.uk/computer-science/">University of York</a>, expecting to graduate in June 2027. I’m a research intern in York’s Real-Time and Distributed Systems Research Group, supervised by Prof. <a href="https://sites.google.com/view/pliu/">Pengcheng Liu</a>.</p>
      <p>At York, I work on multi-object tracking in sports footage and underwater image enhancement. From July to September 2026, I was a computer vision research intern at the <a href="https://english.ia.cas.cn/">Institute of Automation, Chinese Academy of Sciences</a>, where I worked on detecting transmission-line insulators and surface defects in UAV imagery. I currently have the honor of conducting undergraduate research remotely under the guidance of Prof. <a href="https://zehainiu.github.io/">Zehai Niu</a> as a research intern at <a href="https://ai.szu.edu.cn/">Shenzhen University</a>.</p>
      <p>I am deeply passionate about computer vision. More specifically, my research interests span event-level spatio-temporal video grounding (Event-STVG), multi-object tracking, and underwater image enhancement. I am dedicated to combining rigorous empirical analysis with efficient deep learning to build more robust and deployable vision models.</p>
    </div>
    <aside class="profile-card" aria-label="Photo and contact">
      <img src="{{ '/images/home-profile-photo.webp' | relative_url }}" alt="{{ site.author.name | escape }} taking a street photograph">
      <ul class="profile-links">
        <li><a href="mailto:{{ site.author.email }}"><span class="profile-icon profile-icon--email" aria-hidden="true"></span>{{ site.author.email }}</a></li>
        <li><a href="https://github.com/{{ site.author.github }}"><span class="profile-icon profile-icon--github" aria-hidden="true"></span>{{ site.author.github }}</a></li>
      </ul>
    </aside>
  </div>

  {% assign featured_papers = site.data.research_papers %}
  {% if featured_papers.size > 0 %}
  <section class="content-section" id="papers" aria-labelledby="papers-title">
    <h2 id="papers-title">papers</h2>
    {% include academic-papers.html papers=featured_papers %}
  </section>
  {% endif %}

  <section class="content-section" aria-labelledby="news-title">
    <h2 id="news-title">news</h2>
    <dl class="news">
      <div><dt>Jul 2026</dt><dd>Started a computer vision research internship at the Institute of Automation, Chinese Academy of Sciences.</dd></div>
      <div><dt>Sep 2025</dt><dd>Joined the Real-Time and Distributed Systems Research Group at the University of York as a research intern.</dd></div>
    </dl>
  </section>
</main>
