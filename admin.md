---
layout: page
title: Admin
permalink: /admin/
noindex: true
sitemap: false
---

<div class="admin-bar">
  <a id="new-post-btn" class="admin-btn" href="https://github.com/{{ site.github_repo }}/new/main/_posts" target="_blank" rel="noopener">New post</a>
  <a class="admin-btn admin-btn-ghost" href="https://github.com/{{ site.github_repo }}/upload/main/assets/images" target="_blank" rel="noopener">Upload images</a>
  <a class="admin-btn admin-btn-ghost" href="https://github.com/{{ site.github_repo }}/edit/main/about.md" target="_blank" rel="noopener">Edit About page</a>
</div>

<ul class="admin-list">
{%- for post in site.posts %}
  <li>
    <div>
      <a class="admin-post-title" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
      <span class="post-meta">{{ post.date | date: "%b %-d, %Y" }}</span>
    </div>
    <div class="admin-bar">
      <a class="admin-btn" href="https://github.com/{{ site.github_repo }}/edit/main/{{ post.path }}" target="_blank" rel="noopener">Edit</a>
      <a class="admin-btn admin-btn-danger" href="https://github.com/{{ site.github_repo }}/delete/main/{{ post.path }}" target="_blank" rel="noopener">Delete</a>
    </div>
  </li>
{%- endfor %}
</ul>

<script>
(function () {
  var d = new Date(), pad = function (n) { return String(n).padStart(2, '0'); };
  var day = d.getFullYear() + '-' + pad(d.getMonth() + 1) + '-' + pad(d.getDate());
  var tpl = '---\nlayout: post\ntitle: "New post"\ndate: ' + day + '\ncategories: lecture\n---\n\nWrite your text here.\n\n## First section\n';
  document.getElementById('new-post-btn').href = 'https://github.com/{{ site.github_repo }}/new/main/_posts?filename=' +
    encodeURIComponent(day + '-new-post.md') + '&value=' + encodeURIComponent(tpl);
})();
</script>
