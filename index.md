---
layout: home
title: "About"
author_profile: true
---
<div class="intro-text">
  <p>I build data pipelines, data models (3NF and Kimball star schemas), and cloud infrastructure using Python, SQL, dbt, Terraform, Docker, and GCP.</p>
  <p>I am interested in database engineering, distributed systems, and AI engineering. I am also looking to contribute to open source.</p>
</div>

<section class="projects-section" id="projects">
  <h2 class="section-heading">Projects</h2>
  <div class="projects-list">
    {% for post in site.posts %}
      <article class="project-entry">
        <div class="project-header">
          <h3 class="project-title">{{ post.title }}</h3>
          <span class="project-year">{{ post.date | date: "%Y" }}</span>
        </div>
        {% if post.links %}
          <div class="project-links">
            {% for link in post.links %}
              <a href="{{ link.url }}" class="project-link" target="_blank" rel="noopener noreferrer">{{ link.title }}</a>{% unless forloop.last %}<span class="link-sep">&middot;</span>{% endunless %}
            {% endfor %}
          </div>
        {% endif %}
        <div class="project-content">
          {{ post.content }}
        </div>
        {% if post.tools %}
          <div class="project-tools">
            {% for tool in post.tools %}
              <span class="tool-item">{{ tool.name }}</span>{% unless forloop.last %}<span class="tool-sep">&middot;</span>{% endunless %}
            {% endfor %}
          </div>
        {% endif %}
      </article>
    {% endfor %}
  </div>
</section>
