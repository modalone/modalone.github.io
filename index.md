---
layout: default
title: 首页
---

# 欢迎来到我的博客 👋

这里是我用来分享技术、生活和随笔的地方。

## 最新文章

<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url }}">{{ post.title }}</a>
      <span style="color: #666; font-size: 0.8em;"> - {{ post.date | date: "%Y-%m-%d" }}</span>
    </li>
  {% endfor %}
</ul>

---

[关于我](./about) | [GitHub](https://github.com/{{ site.github.owner_name }})