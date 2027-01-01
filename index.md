---
layout: default
title: Beranda
---

<section class="hero">
  <p class="cmd">$ whoami</p>
  <h1>steganovich.my.id</h1>
  <p>Catatan teknis, write-up CTF, dan dokumentasi cybersecurity.</p>
</section>

<section id="posts">
  <p class="cmd">$ ls -lt ./_posts/</p>
  <ul class="post-list">
    {% for post in site.posts %}
    <li>
      <time class="post-date" datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: "%Y-%m-%d" }}</time>
      <a class="post-list-title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
      {% for tag in post.tags %}
        <span class="badge">#{{ tag }}</span>
      {% endfor %}
    </li>
    {% endfor %}
  </ul>
</section>
