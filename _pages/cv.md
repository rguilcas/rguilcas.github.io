---
layout: cv-layout
title: "CV"
permalink: /cv/
author_profile: false
redirect_from:
  - /resume
---

{% include base_path %}

<div class="cv-container">

  <div class="cv-section">
    <h1>{{ site.author.name }}</h1>
    <p><a class="btn btn--info" href="{{ base_path }}/files/CV_Guillaume-Castel.pdf"><i class="fas fa-download" aria-hidden="true"></i> Download full CV (PDF)</a></p>
  </div>

  <!-- Employment -->
  <div class="cv-section cv-timeline">
    <h2>Employment</h2>
    <h3>Appointments</h3>
    {% assign entries = site.data.cv_entries.Experience | where: "group", "appointment" %}
    {% include cv/experience.liquid timeline=true %}
    <h3>Research visits &amp; secondments</h3>
    {% assign entries = site.data.cv_entries.Experience | where: "group", "visit" %}
    {% include cv/experience.liquid timeline=true %}
  </div>

  <!-- Education -->
  <div class="cv-section">
    <h2>Education</h2>
    {% assign entries = site.data.cv_entries.Education %}
    {% include cv/education.liquid %}
  </div>

  {% assign teaching_all = site.teaching | sort: "date" | reverse %}

  <!-- Teaching -->
  <div class="cv-section">
    <h2>Teaching</h2>
    <ul class="cv-list">
      {% for post in teaching_all %}{% unless post.type contains "upervisor" %}
        {% include archive-single-cv.html %}
      {% endunless %}{% endfor %}
    </ul>
  </div>

  <!-- Supervision -->
  <div class="cv-section">
    <h2>Supervision</h2>
    <div class="supervision-grid">
      {% for sup in site.data.supervision %}
      <div class="supervision-card">
        <div class="supervision-card__top">
          <span class="supervision-card__year">{{ sup.year }}</span>
          <span class="supervision-card__role{% if sup.role == 'Supervisor' %} supervision-card__role--main{% endif %}">{{ sup.role }}</span>
        </div>
        <div class="supervision-card__name">{{ sup.students | join: " &amp; " }}</div>
        <div class="supervision-card__level">{{ sup.level }} &middot; {{ sup.institution }}</div>
        <div class="supervision-card__topic">{{ sup.topic }}</div>
      </div>
      {% endfor %}
    </div>
  </div>

</div>
