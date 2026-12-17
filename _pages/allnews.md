---
title: "News"
layout: textlay
excerpt: "CNN group at UoM."
sitemap: false
permalink: /allnews.html
---

# News

{% assign featured_news = site.data.news | where: "featured", true %}
{% if featured_news.size > 0 %}
## Featured News

{% for article in featured_news limit:5 %}
**{{ article.date }}**

{{ article.headline | markdownify }}
{% endfor %}
{% endif %}

## All News

{% for article in site.data.news %}
**{{ article.date }}**

{{ article.headline | markdownify }}
{% endfor %}
