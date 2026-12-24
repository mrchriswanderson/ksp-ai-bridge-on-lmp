---
layout: page
title: All pages
permalink: /site-index/
---

Every page and post on this site, in one list. The daily posts are newest first; the rest is grouped by what it is for.

## Daily posts

{% for post in site.posts %}- [{{ post.title }}]({{ post.url | relative_url }}){% if post.kerbin_date %} (Kerbin {{ post.kerbin_date }}){% endif %}
{% endfor %}
{% assign listed = "|/|/site-index/|" %}{% for group in site.data.pages %}
## {{ group.section }}

{% for p in group.pages %}{% assign listed = listed | append: p.url | append: "|" %}- [{{ p.title }}]({{ p.url | relative_url }}): {{ p.what }}
{% endfor %}{% endfor %}
{% assign others = "" %}{% assign pages_by_url = site.pages | sort: "url" %}{% for pg in pages_by_url %}{% assign key = "|" | append: pg.url | append: "|" %}{% if pg.title and pg.layout == "page" %}{% unless listed contains key %}{% capture line %}- [{{ pg.title }}]({{ pg.url | relative_url }})
{% endcapture %}{% assign others = others | append: line %}{% endunless %}{% endif %}{% endfor %}{% if others != "" %}
## Other pages

{{ others }}{% endif %}
