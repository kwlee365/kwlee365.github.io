---
layout: home
title: About
---

<h1>About me</h1>

<p class="lead">
I am a <strong>Ph.D. candidate</strong> in the
<a href="https://gsai.snu.ac.kr/">Intelligence and Information</a> program at
<strong>Seoul National University (SNU)</strong>, advised by
<a href="https://scholar.google.com/citations?user=XtKmE78AAAAJ&amp;hl=ko&amp;oi=ao">Prof. Jaeheung Park</a>
in the <a href="https://dyros.snu.ac.kr/">Dynamic Robotic Systems Lab (DYROS)</a>.
I also work with
<a href="https://scholar.google.com/citations?user=g3tJiEoAAAAJ&amp;hl=ko&amp;oi=ao">Dr. Yisoo Lee</a>
in the
<a href="https://sites.google.com/view/kist-arc/home/?pli=1&amp;authuser=0">Advanced Robot Control Lab (ARC)</a>
at KIST.
</p>

<p>
I work on making humanoid robots safe and robust in the real world. I focus on
whole-body control for humanoid locomotion and manipulation, leveraging
model-based methods (e.g., model predictive control, control barrier functions)
and learning-based methods (e.g., reinforcement learning), together with system
identification to reduce the sim-to-real gap, with applications to real humanoid
platforms such as <a href="/robots/">TOCABI, P&#8209;73, and KAPEX</a>.
</p>

<p>
Before joining SNU, I received my bachelor's degree (Summa Cum Laude) in Mechanical Engineering from
Inha University.
</p>

<h1>Affiliations</h1>

<ul class="interests">
  {%- for a in site.data.affiliations %}
  <li>
    <span class="topic"><a href="{{ a.url | escape }}" target="_blank" rel="noopener">{{ a.lab }}</a></span>
    &mdash; {{ a.org }}{% if a.note %}. {{ a.note }}{% endif %}
  </li>
  {%- endfor %}
</ul>

<h1>Research interests</h1>

<ul class="interests">
  {%- for item in site.data.interests %}
  <li>
    <span class="topic">{{ item.topic }}</span> —
    {{ item.detail }}{% if item.link %} (<a href="{{ item.link }}" target="_blank" rel="noopener">{{ item.link_text | default: "link" }}</a>){% endif %}
  </li>
  {%- endfor %}
</ul>

<h1>Education</h1>

<ul class="timeline">
  {%- for e in site.data.education %}
  <li>
    <div class="entry-head">
      <span class="entry-title">{{ e.school }}</span>
      <span class="entry-when">{{ e.when }}</span>
    </div>
    <div class="entry-meta">{{ e.degree }} &middot; {{ e.where }}</div>
    {%- if e.note %}<div class="entry-note">{{ e.note }}</div>{% endif %}
  </li>
  {%- endfor %}
</ul>

<h1>Teaching</h1>

<ul class="timeline">
  {%- for t in site.data.teaching %}
  <li>
    <div class="entry-head">
      <span class="entry-title">{{ t.role }}</span>
      <span class="entry-when">{{ t.when }}</span>
    </div>
    <div class="entry-meta">{{ t.org }}</div>
    <ul style="margin-top:.4rem;font-size:.92rem;">
      {%- for i in t.items %}<li>{{ i }}</li>{% endfor %}
    </ul>
  </li>
  {%- endfor %}
</ul>

<h1>Languages</h1>

<ul class="interests">
  {%- for l in site.data.languages %}
  <li>
    <span class="topic">{{ l.lang }}</span> &mdash; {{ l.level }}
  </li>
  {%- endfor %}
</ul>

<h1>Contact</h1>

<p>
Email {{ site.author.email | replace: '@', ' (at) ' }} (SNU)
or {{ site.author.email_alt | replace: '@', ' (at) ' }} (KIST) &mdash;
happy to talk about humanoid robots.
</p>
