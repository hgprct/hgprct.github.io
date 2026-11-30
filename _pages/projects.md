---
layout: page
title: projects
permalink: /projects/
description: A selection of my projects and internships.
nav: true
nav_order: 3
display_categories: [internships, academic, personal]
---

<!-- pages/projects.md
  Each project in _projects/ sets `spotlight`:
    1 = featured  : large horizontal card at the top, links + detail page
    2 = standard  : card grouped by category, links + detail page
    3 = archive   : one line in "other projects", links only
  `importance` orders projects within a tier.
-->

{% assign featured = site.projects | where: "spotlight", 1 | sort: "importance" %}
{% assign standard = site.projects | where: "spotlight", 2 | sort: "importance" %}
{% assign archive = site.projects | where: "spotlight", 3 | sort: "importance" %}

<div class="projects">

{% if featured.size > 0 %}

  <h2 class="category">featured</h2>
  {% for project in featured %}
  <div class="card hoverable mb-4">
    <div class="row no-gutters">
      {% if project.img %}
      <div class="col-md-4">
        <a href="{{ project.url | relative_url }}">
          <img src="{{ project.img | relative_url }}" class="card-img" alt="{{ project.title }}" loading="lazy" style="height: 100%; object-fit: cover;">
        </a>
      </div>
      {% endif %}
      <div class="{% if project.img %}col-md-8{% else %}col-12{% endif %}">
        <div class="card-body">
          <a href="{{ project.url | relative_url }}"><h3 class="card-title">{{ project.title }}</h3></a>
          <p class="card-text">{{ project.description }}</p>
          <div class="d-flex flex-wrap align-items-center">
            <small class="text-muted mr-3 mb-1">{{ project.year }}{% if project.category %} · {{ project.category }}{% endif %}</small>
            <div class="ml-auto">
              {% for link in project.links %}
                {% if link.url contains '://' %}{% assign href = link.url %}{% else %}{% assign href = link.url | relative_url %}{% endif %}
                <a class="btn btn-sm btn-outline-secondary ml-1 mb-1" href="{{ href }}" target="_blank" rel="noopener">{{ link.label }}</a>
              {% endfor %}
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
  {% endfor %}
{% endif %}

{% if site.enable_project_categories and page.display_categories %}
{% assign groups = page.display_categories %}
{% else %}
{% assign groups = "projects" | split: "," %}
{% endif %}

{% for group in groups %}
{% if site.enable_project_categories and page.display_categories %}
{% assign group_projects = standard | where: "category", group %}
{% else %}
{% assign group_projects = standard %}
{% endif %}
{% if group_projects.size > 0 %}
<a id="{{ group }}" href=".#{{ group }}">
<h2 class="category">{{ group }}</h2>
</a>

  <div class="row row-cols-1 row-cols-md-3">
    {% for project in group_projects %}
    <div class="col mb-4">
      <div class="card h-100 hoverable">
        {% if project.img %}
        <a href="{{ project.url | relative_url }}">
          <img src="{{ project.img | relative_url }}" class="card-img-top" alt="{{ project.title }}" loading="lazy">
        </a>
        {% endif %}
        <div class="card-body">
          <a href="{{ project.url | relative_url }}"><h3 class="card-title">{{ project.title }}</h3></a>
          <p class="card-text">{{ project.description }}</p>
          <p class="card-text"><small class="text-muted">{{ project.year }}</small></p>
          {% for link in project.links %}
            {% if link.url contains '://' %}{% assign href = link.url %}{% else %}{% assign href = link.url | relative_url %}{% endif %}
            <a class="btn btn-sm btn-outline-secondary mr-1 mb-1" href="{{ href }}" target="_blank" rel="noopener">{{ link.label }}</a>
          {% endfor %}
        </div>
      </div>
    </div>
    {% endfor %}
  </div>
  {% endif %}
{% endfor %}

{% if archive.size > 0 %}

  <h2 class="category">other projects</h2>
  <ul class="list-unstyled">
    {% for project in archive %}
    <li class="mb-3">
      <strong>{{ project.title }}</strong>{% if project.year %} <small class="text-muted">({{ project.year }})</small>{% endif %}
      — {{ project.description }}
      <div class="mt-1">
        {% for link in project.links %}
          {% if link.url contains '://' %}{% assign href = link.url %}{% else %}{% assign href = link.url | relative_url %}{% endif %}
          <a class="btn btn-sm btn-outline-secondary mr-1 mb-1" href="{{ href }}" target="_blank" rel="noopener">{{ link.label }}</a>
        {% endfor %}
      </div>
    </li>
    {% endfor %}
  </ul>
{% endif %}

</div>
