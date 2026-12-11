---
layout: single
title: "Books"
permalink: /books/
author_profile: true
---

<div class="page-intro">
  A chronological log of books I am currently reading and have completed.
</div>

<div class="reading-log">
  {% for year_group in site.data.books %}
    <div class="reading-year-section">
      <h2 class="reading-year-heading">{{ year_group.year }}</h2>
      <ul class="reading-list">
        {% for book in year_group.books %}
          <li class="reading-item">
            <div class="reading-item-main">
              <span class="reading-title">{{ book.title }}</span>
              <span class="reading-separator">—</span>
              <span class="reading-author">{{ book.author }}</span>
              {% if book.status == "Reading" %}
                <span class="reading-now-badge">(Reading)</span>
              {% endif %}
            </div>
            {% if book.note %}
              <div class="reading-note">{{ book.note }}</div>
            {% endif %}
          </li>
        {% endfor %}
      </ul>
    </div>
  {% endfor %}
</div>
