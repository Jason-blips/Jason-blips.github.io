---
layout: default
permalink: /
title: "Zhuoran Fu (付卓然)"
redirect_from:
  - /about/
  - /about.html
---

<script>
try {
  if (localStorage.getItem('theme') === null) {
    localStorage.setItem('theme', 'dark');
    document.documentElement.dataset.theme = 'dark';
  }
} catch {}
</script>
<link rel="stylesheet" href="{{ '/assets/css/academic-home.css' | relative_url }}">

<main class="academic-home" id="home">
  <header class="academic-home__intro">
    <div>
      <h1>{{ site.author.name | escape }} <span lang="zh-Hans">付卓然</span></h1>
      <p class="academic-home__affiliation">Computer Science undergraduate · <a href="https://www.york.ac.uk/computer-science/">University of York</a></p>
      <p>I’m Zhuoran (Justin) Fu, a Computer Science undergraduate specialising in Software &amp; Systems Engineering. My interests include software development, machine learning and data science.</p>
      <ul class="academic-home__links" aria-label="Profiles">
        <li><a href="mailto:{{ site.author.email }}">Email</a></li>
        <li><a href="https://github.com/{{ site.author.github }}">GitHub</a></li>
        <li><a href="https://www.linkedin.com/in/{{ site.author.linkedin }}">LinkedIn</a></li>
        <li><a href="https://www.kaggle.com/{{ site.author.kaggle }}">Kaggle</a></li>
      </ul>
    </div>
    <img class="academic-home__portrait" src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" alt="Portrait of {{ site.author.name | escape }}">
  </header>

  <section class="academic-home__section" id="research" aria-labelledby="research-title">
    <h2 id="research-title">Research</h2>
    <p>I am a research intern supervised by <a href="https://www.cs.york.ac.uk/people/liup">Dr. Pengcheng Liu</a>. His group works on robotics, machine learning and applied control, including underactuated robots, neural-network-based tracking control and bio-inspired trajectory planning.</p>
    <p>My interests also include systems design, full-stack applications and interactive systems.</p>
  </section>

  {% assign featured_papers = site.publications | where: 'featured', true | sort: 'date' | reverse %}
  {% if featured_papers.size > 0 %}
  <section class="academic-home__section" id="papers" aria-labelledby="papers-title">
    <h2 id="papers-title">Papers</h2>
    {% for paper in featured_papers %}
    <article class="academic-home__paper">
      {% if paper.preview or paper.venue or paper.status %}
      <div class="academic-home__paper-visual">
        {% assign badge = paper.status | default: paper.venue %}
        {% if badge %}
        <p class="academic-home__paper-badge">{{ badge | escape }}</p>
        {% endif %}
        {% if paper.preview %}
        <img src="{{ paper.preview | relative_url }}" alt="{{ paper.preview_alt | default: '' | escape }}" loading="lazy">
        {% endif %}
      </div>
      {% endif %}
      <div class="academic-home__paper-info">
        <h3><a href="{{ paper.url | relative_url }}">{{ paper.title | escape }}</a></h3>
        {% if paper.authors %}
        <p>{{ paper.authors | escape }}</p>
        {% endif %}
        <p>
          {% if paper.venue %}<em>{{ paper.venue | escape }}</em>{% endif %}
          {% if paper.date %}{% if paper.venue %} · {% endif %}<time datetime="{{ paper.date | date: '%Y-%m-%d' }}">{{ paper.date | date: '%b %Y' }}</time>{% endif %}
        </p>
        {% if paper.arxiv or paper.paperurl or paper.codeurl or paper.slidesurl or paper.projecturl %}
        <ul class="academic-home__links" aria-label="Links for {{ paper.title | escape }}">
          {% if paper.arxiv %}<li><a href="{{ paper.arxiv | escape }}">arXiv</a></li>{% endif %}
          {% if paper.paperurl %}<li><a href="{{ paper.paperurl | relative_url | escape }}">PDF</a></li>{% endif %}
          {% if paper.codeurl %}<li><a href="{{ paper.codeurl | escape }}">Code</a></li>{% endif %}
          {% if paper.slidesurl %}<li><a href="{{ paper.slidesurl | relative_url | escape }}">Slides</a></li>{% endif %}
          {% if paper.projecturl %}<li><a href="{{ paper.projecturl | escape }}">Project</a></li>{% endif %}
        </ul>
        {% endif %}
      </div>
    </article>
    {% endfor %}
  </section>
  {% endif %}

  <section class="academic-home__section" id="projects" aria-labelledby="projects-title">
    <div class="academic-home__section-heading">
      <h2 id="projects-title">Selected projects</h2>
      <a href="{{ '/portfolio/' | relative_url }}">Full portfolio</a>
    </div>
    <article class="academic-home__project">
      <p class="academic-home__category">Personal finance</p>
      <div>
        <h3>Tally Drop</h3>
        <p>A personal finance app with Android and web versions.</p>
        <ul class="academic-home__links" aria-label="Tally Drop links">
          <li><a href="https://app.jiangluo.uk">Website</a></li>
          <li><a href="https://github.com/Jason-blips/tally-drop">Code</a></li>
        </ul>
      </div>
    </article>
    <article class="academic-home__project">
      <p class="academic-home__category">Java · libGDX</p>
      <div>
        <h3>QUACK?</h3>
        <p>A 2D maze game with a modular screen architecture, achievements and a persistent local leaderboard.</p>
        <ul class="academic-home__links" aria-label="QUACK? links">
          <li><a href="{{ '/portfolio/quack/' | relative_url }}">Project details</a></li>
        </ul>
      </div>
    </article>
    <article class="academic-home__project">
      <p class="academic-home__category">Java · libGDX</p>
      <div>
        <h3>Escape University</h3>
        <p>A campus-themed 2D adventure game with tile-based maps, dynamic lighting and a pathfinding companion.</p>
        <ul class="academic-home__links" aria-label="Escape University links">
          <li><a href="{{ '/portfolio/escape-university/' | relative_url }}">Project details</a></li>
        </ul>
      </div>
    </article>
  </section>

  <section class="academic-home__section" id="news" aria-labelledby="news-title">
    <div class="academic-home__section-heading">
      <h2 id="news-title">News</h2>
      <a href="{{ '/timeline/' | relative_url }}">Full timeline</a>
    </div>
    <ul class="academic-home__news">
      <li><time datetime="2025-11">Nov 2025</time><span>Started work on <a href="{{ '/portfolio/quack/' | relative_url }}">QUACK?</a></span></li>
      <li><time datetime="2025-09">Sep 2025</time><span>Started work on <a href="{{ '/portfolio/escape-university/' | relative_url }}">Escape University</a>.</span></li>
      <li><time datetime="2024">2024</time><span>Reached the final of Track 1 at the Huawei UK Tech Arena Programming Competition.</span></li>
    </ul>
  </section>

  <section class="academic-home__section" id="achievements" aria-labelledby="achievements-title">
    <h2 id="achievements-title">Achievements</h2>
    <ul class="academic-home__achievements">
      <li>Finalist, Huawei UK Tech Arena Programming Competition, Track 1 (2024)</li>
      <li>Top 1,000 globally on Kaggle, with participation in 5+ public competitions</li>
      <li>Bronze Medal, Cambridge Chemistry Challenge (C3L6, 2023)</li>
      <li>Gold Medal, Singapore Mathematical Olympiad (2022)</li>
      <li>Silver Medal, British Physics Olympiad (2021)</li>
    </ul>
  </section>

  <section class="academic-home__section" id="contact" aria-labelledby="contact-title">
    <h2 id="contact-title">Contact</h2>
    <p><a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a><br>University of York · York, United Kingdom</p>
  </section>
</main>
