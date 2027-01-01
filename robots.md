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
      <p class="card-title">
        {%- if r.url -%}
        <a class="ilink" href="{{ r.url | escape }}" target="_blank" rel="noopener">{{ r.name }}</a>
        {%- else -%}
        {{ r.name }}
        {%- endif -%}
        {%- if r.full_name %} <span class="robot-fullname">({{ r.full_name }})</span>{% endif -%}
      </p>
      <span class="entry-when">{{ r.when }}</span>
    </div>
    {%- if r.images %}
    <div class="robot-photo">
    {% include gallery.html images=r.images %}
    </div>
    {%- endif %}
    <p class="card-sub"><i class="fas fa-building-columns"></i>
      {% for o in r.orgs %}<a href="{{ o.url | escape }}" target="_blank" rel="noopener">{{ o.text }}</a>{% unless forloop.last %} &middot; {% endunless %}{% endfor %}
    </p>
    {%- if r.work %}
    <ul class="robot-work">
      {%- for w in r.work %}
      <li>{{ w }}</li>
      {%- endfor %}
    </ul>
    {%- endif %}
    {%- if r.highlights %}
    <ul class="robot-highlights">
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
      <li>{% if pub.url %}<a href="{{ pub.url | escape }}" target="_blank" rel="noopener">{{ pub.title }}</a>{% else %}{{ pub.title }}{% endif %} ({{ pub.short | default: pub.year }})</li>
      {%- endif %}
      {%- endfor %}
      {%- endfor %}
    </ul>
    {%- endif %}
  </li>
{%- endfor %}
</ul>
