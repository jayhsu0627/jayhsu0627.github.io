---
layout: blog_layout
title: Blog
permalink: /blog/
---

<h2>Blog Posts</h2>
<p>My latest thoughts, tutorials, and project updates. <a href="/feed.xml">Subscribe via RSS</a>.</p>
<br>

<table style="width:100%;border:0px;border-spacing:0px;border-collapse:separate;margin-right:auto;margin-left:auto;">
  {% assign sorted_posts = site.posts | sort: 'date' | reverse %}
  {% for post in sorted_posts %}
  {% if post.categories contains 'blog' or post.categories == 'blog' %}
  <tr>
    <td style="padding:2.5%;width:100%;vertical-align:middle">
      <a href="{{ post.url }}"><h3>{{post.title}}</h3></a>
      <br>
      {% if post.thumb %}
      <a href="{{ post.url }}"><img src="{{ post.thumb }}" alt="" style="width:240px;max-width:100%;height:auto;border-radius:6px;display:block;margin:8px 0 4px;"></a>
      {% endif %}
      <em>{{ post.date | date: "%B %d, %Y" }}</em>
      <br>
      <p></p>
      {{ post.excerpt }}
    </td>
  </tr>
  {% endif %}
  {% endfor %}
</table>
