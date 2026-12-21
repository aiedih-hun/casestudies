---
layout: default
permalink: /fullList.html
codename: FullList
title: Minden esettanulmány listája
tags: snippets skipfromindex
authors: Csorba Kristóf
---

<div class="home">
  <h1 class="page-heading">Minden esettanulmány</h1>
  {% assign skippedPageTag = 'skipfromindex' %}
  <table>
    <tr><th>Kód</th><th>Cím</th><th>Címkék</th><th>Szerzők</th></tr>
    {% assign sortedPages = site.pages | sort:"codename" %}
    {% for page in sortedPages %}
    {% if page.tags contains 'mieset' %}
    {% unless page.tags contains skippedPageTag %}
    <tr>
      <td><small>{{page.codename}}</small></td><td><a class="post-link" href="{{ page.url | prepend: site.baseurl }}">{{ page.title }}</a></td><td><small>{% for tag in page.tags %}{% unless tag == 'snippets' or tag == 'mieset' or tag == 'skipfromindex' %}{{ tag }}{% unless forloop.last %}, {% endunless %}{% endunless %}{% endfor %}</small></td><td><small>{{page.authors | default: page.author}}</small></td>
    </tr>
    {% endunless %}
    {% endif %}
    {% endfor %}
  </table>
</div>
