---
permalink: /
title: "Robin Guillaume-Castel"
layout: splash
redirect_from:
  - /about/
  - /about.html
---

<section class="home-hero">
  <img class="home-hero__photo" src="{{ base_path }}/images/{{ site.author.avatar }}" alt="{{ site.author.name }}" fetchpriority="high">
  <div class="home-hero__text">
    <h1>{{ site.author.name }}</h1>
    <p class="home-hero__role">{{ site.author.fellowship | replace: "<br>", ", " }} &middot; {{ site.author.employer }}, {{ site.author.location }}</p>
    <p>
      I study how climate extremes work and how far we can trust the machine-learning models used to predict them.
      My current research uses explainable AI to test whether neural networks capture physically meaningful processes behind
      midlatitude extreme rainfall, with the aim of building confidence in their use for future climate projections.
      I also work on the Earth's global energy budget and the SST pattern effect, and on upwelling dynamics in tropical coral reefs.
    </p>
    <ul class="home-hero__links">
      <li><a href="mailto:{{ site.author.email }}"><i class="fas fa-fw fa-envelope" aria-hidden="true"></i> Email</a></li>
      <li><a href="{{ site.author.googlescholar }}"><i class="ai ai-google-scholar ai-fw" aria-hidden="true"></i> Google Scholar</a></li>
      <li><a href="{{ site.author.orcid }}"><i class="ai ai-orcid ai-fw" aria-hidden="true"></i> ORCID</a></li>
      <li><a href="https://github.com/{{ site.author.github }}"><i class="fab fa-fw fa-github" aria-hidden="true"></i> GitHub</a></li>
    </ul>
  </div>
</section>

<nav class="home-cards" aria-label="Site sections">
  <a class="home-card" href="{{ base_path }}/publications/"><i class="fas fa-book-open" aria-hidden="true"></i><span class="home-card__title">Publications</span><span class="home-card__desc">Papers and theses</span></a>
  <a class="home-card" href="{{ base_path }}/talks/"><i class="fas fa-chalkboard-user" aria-hidden="true"></i><span class="home-card__title">Talks</span><span class="home-card__desc">Conference and seminar talks</span></a>
  <a class="home-card" href="{{ base_path }}/posters/"><i class="fas fa-image" aria-hidden="true"></i><span class="home-card__title">Posters</span><span class="home-card__desc">Poster gallery</span></a>
  <a class="home-card" href="{{ base_path }}/teaching/"><i class="fas fa-graduation-cap" aria-hidden="true"></i><span class="home-card__title">Teaching</span><span class="home-card__desc">Courses and course material</span></a>
  <a class="home-card" href="{{ base_path }}/cv/"><i class="fas fa-file-lines" aria-hidden="true"></i><span class="home-card__title">CV</span><span class="home-card__desc">Education and experience</span></a>
</nav>

<section class="home-news">
  <h2>Latest news</h2>
  <ul>
  {% for item in site.data.news limit: 3 %}
    <li><span class="home-news__date">{{ item.date }}</span> {{ item.text | markdownify | remove: '<p>' | remove: '</p>' }}</li>
  {% endfor %}
  </ul>
  <p><a href="{{ base_path }}/news/">All news &rarr;</a></p>
</section>
