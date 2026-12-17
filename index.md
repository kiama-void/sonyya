---
layout: default
title: Home
permalink: /
---

<div class="home-grid">
  <section class="home-posts">
    <div class="section-heading">
      <h2>Articles <span class="count">{{ site.posts.size }}</span></h2>
      <a href="{{ '/archive/' | relative_url }}">all articles</a>
    </div>

    {% for post in site.posts limit:5 %}
      {% assign minutes = post.content | number_of_words | divided_by: 200 | at_least: 1 %}
      <article class="entry" data-path="{{ post.path }}">
        <h2 class="posttitle"><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
        <div class="entry-text">
          <p>{% if post.description %}{{ post.description }}{% else %}{{ post.excerpt | strip_html | normalize_whitespace | truncatewords: 45 }}{% endif %}</p>
        </div>
        <p class="posted">{% include tag-list.html tags=post.tags %}<a href="{{ post.url | relative_url }}">{{ post.date | date: "%B %-d, %Y" }}</a> · {% if post.reading_time %}{{ post.reading_time }}{% else %}{{ minutes }} min read{% endif %}</p>
      </article>
    {% else %}
      <p class="empty">No articles yet.</p>
    {% endfor %}
  </section>

  {% assign thoughts = site.thoughts | sort: 'date' | reverse %}
  <section class="home-thoughts">
    <div class="section-heading">
      <h2>Thoughts <span class="count">{{ thoughts.size }}</span></h2>
      <a href="{{ '/thoughts/' | relative_url }}">all thoughts</a>
    </div>
    {% for t in thoughts limit:5 %}
      <article class="entry" data-path="{{ t.path }}">
        {% if t.heading %}<h2 class="posttitle"><a href="{{ t.url | relative_url }}">{{ t.heading }}</a></h2>{% endif %}
        {% assign words = t.content | strip_html | number_of_words %}
        <div class="entry-text thought-text">{% if words > 80 %}<p>{{ t.content | strip_html | normalize_whitespace | truncatewords: 60 }} <a href="{{ t.url | relative_url }}"><em>read on</em></a></p>{% else %}{{ t.content }}{% endif %}</div>
        <p class="posted">{% include tag-list.html tags=t.tags %}<a href="{{ t.url | relative_url }}">{{ t.date | date: "%B %-d, %Y" }}</a></p>
      </article>
    {% else %}
      <p class="empty">Nothing here yet.</p>
    {% endfor %}
  </section>
</div>
