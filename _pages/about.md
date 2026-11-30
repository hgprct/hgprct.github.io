---
layout: about
title: about
permalink: /
subtitle: AMIAD, École polytechnique, <a href="mailto:hugo.percot@polytechnique.edu">hugo.percot@polytechnique.edu</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular

selected_papers: false # rendered below instead: papers marked `selected={true}` in papers.bib
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # news is rendered in the page body below, so it comes before the selected sections
  show: false # once there are items in _news/, set to true and publish _pages/news.md
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

<div class="bio" markdown="1">

I am a first-year PhD student at [AMIAD](https://www.defense.gouv.fr/amiad-agence-ia-defense), in the Trustworthy AI group, advised by [Gianni Franchi](https://giannifranchi.github.io/) and [Quentin Guimard](https://scholar.google.com/citations?user=nxGwojoAAAAJ&hl=en).

My research focuses on **efficient uncertainty quantification for generative models**: enabling models to recognize the limits of their own knowledge, at a computational cost compatible with modern large-scale architectures.
More broadly, I am interested in how rigorous mathematical foundations can inform state-of-the-art machine learning, with the goal of building systems that remain reliable when their outputs guide real-world decisions.

Previously, I worked on scaling decision-focused learning through Lagrangian decomposition, published at **IJCAI 2026**.
I hold the [MVA Master's degree](https://www.master-mva.com/) (Mathématiques, Vision, Apprentissage, ENS Paris-Saclay, 2026)
and graduated from the [École polytechnique](https://programmes.polytechnique.edu/cycle-ingenieur-polytechnicien/cycle-ingenieur-polytechnicien) engineering program, majoring in Applied Mathematics (2025).

I welcome discussions on research and potential collaborations; feel free to reach out by [email](mailto:hugo.percot@polytechnique.edu).

</div>

{% if page.announcements.show %}
<h2><a href="{{ '/news/' | relative_url }}" style="color: inherit">news</a></h2>
{% include news.liquid limit=true %}
{% endif %}

<!-- Selected publications: add `selected = {true}` to an entry in _bibliography/papers.bib -->
<h2><a href="{{ '/publications/' | relative_url }}" style="color: inherit">selected publications</a></h2>
<div class="publications">
{% bibliography --group_by none --query @*[selected=true]* %}
</div>
<p class="text-right"><a href="{{ '/publications/' | relative_url }}">all publications →</a></p>

<!-- Selected projects: add `selected: true` to a project in _projects/ (ordered by spotlight, then importance) -->

{% assign selected_pool = site.projects | where: "selected", true %}
{% assign selected_projects = "" | split: "" %}
{% for tier in (1..3) %}
{% assign tier_projects = selected_pool | where: "spotlight", tier | sort: "importance" %}
{% assign selected_projects = selected_projects | concat: tier_projects %}
{% endfor %}
{% if selected_projects.size > 0 %}

<h2><a href="{{ '/projects/' | relative_url }}" style="color: inherit">selected projects</a></h2>
<div class="row row-cols-1 row-cols-md-3">
  {% for project in selected_projects %}
    {% if project.spotlight == 3 and project.links.size > 0 %}
      {% assign first_url = project.links.first.url %}
      {% if first_url contains '://' %}{% assign target = first_url %}{% else %}{% assign target = first_url | relative_url %}{% endif %}
    {% else %}
      {% assign target = project.url | relative_url %}
    {% endif %}
    <div class="col mb-4">
      <a href="{{ target }}" class="card h-100 hoverable" style="color: inherit; text-decoration: none">
        {% if project.img %}
          <img src="{{ project.img | relative_url }}" class="card-img-top" alt="{{ project.title }}" loading="lazy">
        {% endif %}
        <div class="card-body">
          <h3 class="card-title">{{ project.title }}</h3>
          <p class="card-text">{{ project.description }}</p>
        </div>
      </a>
    </div>
  {% endfor %}
</div>
<p class="text-right"><a href="{{ '/projects/' | relative_url }}">all projects →</a></p>
{% endif %}
