---
layout: default
title: Projects
---

# Projects

<div class="col list">
{% assign projects = site.pages | where: "layout", "project" | sort: "order" %}
{% for p in projects %}
<a href="{{ p.url | remove_first: '/' }}"><img src="{{ p.image }}" alt=""><div><h2>{{ p.title }}</h2><p>{{ p.summary }}</p></div></a>
{% endfor %}
</div>
