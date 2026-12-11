---
layout: single
title: "Blog"
permalink: /blog/
author_profile: true
---

<div class="page-intro">
  Technical articles on data engineering, data modeling, and cloud infrastructure.
</div>

<div class="articles-list">
  {% for article in site.data.articles %}
    <article class="article-entry">
      <div class="article-header">
        <h2 class="article-title">
          <a href="{{ article.url }}" {% if article.external %}target="_blank" rel="noopener noreferrer"{% endif %}>{{ article.title }}</a>
        </h2>
        <span class="article-date">{{ article.date }}</span>
      </div>
      <div class="article-publication">{{ article.publication }}</div>
    </article>
  {% endfor %}
</div>
