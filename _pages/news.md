---
permalink: /news/
title: "News"
layout: archive
author_profile: false
---

<ul class="home-news__all">
{% for item in site.data.news %}
  <li><span class="home-news__date">{{ item.date }}</span> {{ item.text | markdownify | remove: '<p>' | remove: '</p>' }}</li>
{% endfor %}
</ul>
