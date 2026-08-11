---
layout: default
title: null
---

{% if site.posts.size == 0 %}
<p class="empty">아직 공개된 글이 없습니다.</p>
{% else %}
<ul class="post-list">
{% for post in site.posts %}
  <li>
    <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    {% if post.summary %}<span class="post-summary">{{ post.summary }}</span>{% endif %}
  </li>
{% endfor %}
</ul>
{% endif %}
