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
    {% if post.thumb %}
    <td style="padding:2.5%;width:30%;vertical-align:middle;min-width:120px">
      <a href="{{ post.url }}"><img src="{{ post.thumb }}" alt="" style="width:100%;height:auto;border-radius:6px;display:block;"></a>
    </td>
    {% endif %}
    <td style="padding:2.5%;width:{% if post.thumb %}70%{% else %}100%{% endif %};vertical-align:middle">
      <a href="{{ post.url }}"><h3>{{post.title}}</h3></a>
      <br>
      <em>{{ post.date | date: "%B %d, %Y" }}</em>
      <br>
      <p></p>
      {{ post.excerpt }}
    </td>
  </tr>
  {% endif %}
  {% endfor %}
</table>
