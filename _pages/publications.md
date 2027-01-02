---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% assign pubs = site.publications | sort: "date" | reverse %}

<h2 class="pub-year">Selected</h2>
{% for post in pubs %}{% if post.selected %}{% include pub-card.html post=post %}{% endif %}{% endfor %}

<h2 class="pub-year">More publications</h2>
<ul class="pub-list">
{% for p in pubs %}{% unless p.selected %}
  <li>
    {% if p.paperurl %}<a class="pub-list__title" href="{{ p.paperurl }}">{{ p.title }}</a>{% else %}<span class="pub-list__title">{{ p.title }}</span>{% endif %}
    <span class="pub-list__authors">{{ p.authors | replace: "Hung-Min Hsu", "<strong>Hung-Min Hsu</strong>" }}.</span>
    <span class="pub-list__venue">{{ p.venue_short }}{% if p.note %} ({{ p.note }}){% endif %}</span>
  </li>
{% endunless %}{% endfor %}
</ul>

{% if site.author.googlescholar %}
<p class="pub-list__more">Full list on <a href="{{ site.author.googlescholar }}">Google Scholar</a>.</p>
{% endif %}
