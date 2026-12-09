---
layout: default
title: Home
permalink: /
---

<div class="home-grid">
  <section class="home-posts">
    <div class="section-heading">
      <h2>Articles <span class="count">{{ site.posts.size }}</span></h2>
      <a href="{{ '/archive/' | relative_url }}">All articles →</a>
    </div>

    {% for post in site.posts limit:5 %}
      <article class="post-preview">
        {% assign minutes = post.content | number_of_words | divided_by: 200 | at_least: 1 %}
        <div class="post-meta">
          <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %-d, %Y" }}</time>
          <span>{% if post.reading_time %}{{ post.reading_time }}{% else %}{{ minutes }} min read{% endif %}</span>
        </div>
        <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
        {% if post.description %}<p>{{ post.description }}</p>{% endif %}
        {% include tag-list.html tags=post.tags %}
      </article>
    {% else %}
      <p class="empty">No articles yet.</p>
    {% endfor %}
  </section>

  {% assign thoughts = site.thoughts | sort: 'date' | reverse %}
  <aside class="home-thoughts">
    <div class="section-heading">
      <h2>Thoughts <span class="count">{{ thoughts.size }}</span></h2>
      <a href="{{ '/thoughts/' | relative_url }}">All thoughts →</a>
    </div>
    {% for t in thoughts limit:5 %}
      {% include thought-card.html thought=t %}
    {% else %}
      <p class="empty">Nothing here yet.</p>
    {% endfor %}
  </aside>
</div>
