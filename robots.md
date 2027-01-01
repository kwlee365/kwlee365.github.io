---
layout: page
title: Robots
subtitle: Humanoid robot platforms I have worked with, most recent first.
permalink: /robots/
---

<ul class="card-list">
{%- for r in site.data.robots %}
  <li class="card">
    <div class="entry-head">
      <p class="card-title">{{ r.name }}</p>
      <span class="entry-when">{{ r.when }}</span>
    </div>
    {%- if r.full_name %}<p class="card-sub">{{ r.full_name }}</p>{% endif %}
    <p class="card-sub"><i class="fas fa-building-columns"></i>
      {% for o in r.orgs %}<a href="{{ o.url | escape }}" target="_blank" rel="noopener">{{ o.text }}</a>{% unless forloop.last %} &middot; {% endunless %}{% endfor %}
    </p>
    {%- if r.work %}
    <div class="pill-row robot-work">
      {%- for w in r.work %}<span class="pill plain">{{ w }}</span>{% endfor %}
    </div>
    {%- endif %}
    {%- if r.highlights %}
    <ul>
      {%- for h in r.highlights %}
      <li><i class="fas fa-star"></i>
        {% if h.url %}<a href="{{ h.url | relative_url }}">{{ h.text }}</a>{% else %}{{ h.text }}{% endif %}</li>
      {%- endfor %}
    </ul>
    {%- endif %}
    {%- if r.papers %}
    <p class="robot-label">Related publications</p>
    <ul>
      {%- for key in r.papers %}
      {%- for pub in site.data.publications %}
      {%- if pub.title contains key %}
      <li>{% if pub.url %}<a href="{{ pub.url | escape }}" target="_blank" rel="noopener">{{ pub.title }}</a>{% else %}{{ pub.title }}{% endif %} ({{ pub.year }})</li>
      {%- endif %}
      {%- endfor %}
      {%- endfor %}
    </ul>
    {%- endif %}
    {%- if r.videos %}
    {% include videos.html videos=r.videos label=r.name %}
    {%- endif %}
    {%- if r.images %}
    {% include gallery.html images=r.images %}
    {%- endif %}
  </li>
{%- endfor %}
</ul>
