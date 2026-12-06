---
layout: blog_layout
title: Blog
permalink: /blog/
---

<h2>Blog Posts</h2>
<p>My latest thoughts, tutorials, and project updates. <a href="/feed.xml" aria-label="Subscribe via RSS" title="Subscribe via RSS"><svg viewBox="0 0 24 24" width="16" height="16" aria-hidden="true" focusable="false" style="vertical-align:-3px"><path fill="currentColor" d="M6.18 15.64a2.18 2.18 0 0 1 2.18 2.18C8.36 19 7.38 20 6.18 20 5 20 4 19 4 17.82a2.18 2.18 0 0 1 2.18-2.18M4 4.44A15.56 15.56 0 0 1 19.56 20h-2.83A12.73 12.73 0 0 0 4 7.27zm0 5.66a9.9 9.9 0 0 1 9.9 9.9h-2.83A7.07 7.07 0 0 0 4 12.93z"/></svg></a></p>
<br>

<table style="width:100%;border:0px;border-spacing:0px;border-collapse:separate;margin-right:auto;margin-left:auto;">
  {% assign sorted_posts = site.posts | sort: 'date' | reverse %}
  {% for post in sorted_posts %}
  {% if post.categories contains 'blog' or post.categories == 'blog' %}
  {% unless post.hidden %}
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
  {% endunless %}
  {% endif %}
  {% endfor %}
</table>
