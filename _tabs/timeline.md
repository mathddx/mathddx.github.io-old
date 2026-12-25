---
layout: default
title: Timeline
icon: fas fa-clock
order: 1
---

<div id="post-list" class="flex-grow-1 px-xl-1">
  {% for post in site.posts %}
    {% unless post.hidden %}
      <article class="card-wrapper card">
        <a href="{{ post.url | relative_url }}" class="post-preview row g-0 flex-md-row-reverse">
          {% assign card_body_col = '12' %}

          {% if post.image %}
            {% assign src = post.image.path | default: post.image %}
            {% assign alt = post.image.alt | xml_escape | default: post.title | xml_escape %}

            {% unless src contains '://' %}
              {% if post.media_subpath %}
                {% assign src = post.media_subpath | append: '/' | append: src | replace: '//', '/' %}
              {% endif %}
              {% assign src = src | relative_url %}
            {% endunless %}

            <div class="col-md-5">
              <div class="preview-img" style="height: 100%; overflow: hidden;">
                <img src="{{ src }}" alt="{{ alt }}" loading="lazy" style="width: 100%; height: 100%; object-fit: cover;">
              </div>
            </div>

            {% assign card_body_col = '7' %}
          {% endif %}

          <div class="col-md-{{ card_body_col }}">
            <div class="card-body d-flex flex-column">
              <h1 class="card-title my-2 mt-md-0">{{ post.title }}</h1>

              <div class="card-text content mt-0 mb-3">
                <p>{{ post.description | default: post.content | strip_html | normalize_whitespace | truncate: 200 }}</p>
              </div>

              <div class="post-meta flex-grow-1 d-flex align-items-end">
                <div class="me-auto">
                  <i class="far fa-calendar fa-fw me-1"></i>
                  <time>{{ post.date | date: "%d/%m/%Y" }}</time>

                  {% if post.categories.size > 0 %}
                    <i class="far fa-folder-open fa-fw me-1 ms-2"></i>
                    <span class="categories">{{ post.categories | join: ", " }}</span>
                  {% endif %}
                </div>
              </div>
            </div>
          </div>
        </a>
      </article>
    {% endunless %}
  {% endfor %}
</div>
