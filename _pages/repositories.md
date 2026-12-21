---
layout: page
permalink: /repositories/
title: repositories
description: You can find my code and projects on GitHub.
nav: true
nav_order: 4
---

## GitHub

[github.com/NadiaRegli](https://github.com/NadiaRegli/)

{% if site.data.repositories.github_repos %}

## Featured repositories

{% for repo in site.data.repositories.github_repos %}
- [{{ repo }}](https://github.com/{{ repo }})
{% endfor %}
{% endif %}