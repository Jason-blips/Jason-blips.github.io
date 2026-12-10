---
layout: academic
permalink: /
title: "Zhuoran Fu (付卓然)"
updated: 2026-12-10
redirect_from:
  - /about/
  - /about.html
---

<main class="academic-home" id="home">
  <header class="academic-home__heading">
    <h1>{{ site.author.name | escape }} <span lang="zh-Hans">付卓然</span></h1>
    <p class="academic-home__updated">Last updated <time datetime="{{ page.updated | date: '%Y-%m-%d' }}">{{ page.updated | date: '%B %Y' }}</time></p>
  </header>

  <div class="academic-home__intro" aria-label="About Zhuoran Fu">
    <div class="academic-home__bio">
      <p>Hi, I’m Zhuoran Fu (付卓然). You can call me Justin. I’m studying <a href="https://www.york.ac.uk/computer-science/">Computer Science</a> at the University of York, specialising in Software &amp; Systems Engineering.</p>
      <p id="research">I’m a research intern supervised by <a href="https://www.cs.york.ac.uk/people/liup">Dr. Pengcheng Liu</a>. His group works on robotics, machine learning and applied control, including underactuated robots, neural-network-based tracking control and bio-inspired trajectory planning.</p>
      <p>My interests include software engineering, machine learning and data science. I also build full-stack applications and interactive systems, including <a href="https://app.jiangluo.uk">Tally Drop</a>, a personal finance app for Android and the web.</p>
    </div>
    <aside class="academic-home__profile" id="contact" aria-label="Photo and contact links">
      <img class="academic-home__portrait" src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" alt="Portrait of {{ site.author.name | escape }}">
      <ul class="academic-home__profile-links">
        <li><a href="mailto:{{ site.author.email }}"><i class="fas fa-envelope" aria-hidden="true"></i>{{ site.author.email }}</a></li>
        <li><a href="https://github.com/{{ site.author.github }}"><i class="fab fa-github" aria-hidden="true"></i>{{ site.author.github }}</a></li>
        <li><a href="https://www.linkedin.com/in/{{ site.author.linkedin }}"><i class="fab fa-linkedin" aria-hidden="true"></i>LinkedIn</a></li>
        <li><a href="https://www.kaggle.com/{{ site.author.kaggle }}"><i class="fab fa-kaggle" aria-hidden="true"></i>Kaggle</a></li>
      </ul>
    </aside>
  </div>

  {% assign featured_papers = site.publications | where: 'featured', true | sort: 'date' | reverse %}
  {% if featured_papers.size > 0 %}
  <section class="academic-home__section" id="papers" aria-labelledby="papers-title">
    <div class="academic-home__section-heading">
      <h2 id="papers-title">Selected papers</h2>
      <a href="{{ '/publications/' | relative_url }}">All publications</a>
    </div>
    {% include academic-papers.html papers=featured_papers %}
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
      <li><time datetime="2025-11">Nov 2025</time><span>Started work on <a href="{{ '/portfolio/quack/' | relative_url }}">QUACK?</a>.</span></li>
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
</main>
