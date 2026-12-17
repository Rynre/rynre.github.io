---
title: "About"
layout: page
permalink: /about/
---

# About

<div class="section-card">
<div class="pi-card">

<img src="{{ site.photo | prepend: '/images/' | relative_url }}"
     class="pi-photo"
     alt="{{ site.name }}"
     width="160"
     height="160">

<div>

<h2 class="pi-name">{{ site.name }}</h2>

<p style="font-style: italic; color: var(--text-secondary);">
{{ site.title }}, {{ site.institution }}
</p>

<div class="pi-links">

{% if site.email %}
<a href="mailto:{{ site.email }}"
   class="icon-link"
   title="Email"
   aria-label="Email">
{% include icon.html name="envelope" %}
</a>
{% endif %}

{% if site.links.cv and site.links.cv != "" %}
<a href="{{ site.links.cv | prepend: '/' | relative_url }}"
   class="icon-link"
   title="CV"
   aria-label="CV">
{% include icon.html name="cv" %}
</a>
{% endif %}

{% if site.links.google_scholar and site.links.google_scholar != "" %}
<a href="{{ site.links.google_scholar }}"
   class="icon-link"
   title="Google Scholar"
   aria-label="Google Scholar">
{% include icon.html name="google-scholar" %}
</a>
{% endif %}

{% if site.links.github and site.links.github != "" %}
<a href="{{ site.links.github }}"
   class="icon-link"
   title="GitHub"
   aria-label="GitHub">
{% include icon.html name="github" %}
</a>
{% endif %}

</div>

{% if site.data.pi[0].education %}
<ul style="margin-top: var(--space-4);">
{% for education in site.data.pi[0].education %}
<li>{{ education }}</li>
{% endfor %}
</ul>
{% endif %}

</div>
</div>
</div>


## A Little About Me

I am an international student at Saint Cloud State University,
majoring in Computer Science with a minor in Data Analytics.

I was born in Hong Kong and am ethnically Nepalese. Growing up
in different places and constantly finding myself in new
environments has taught me a lot about adapting to change.
Along the way, I've developed an appreciation for different
cultures, traditions, and perspectives.

One of my favorite parts of experiencing new cultures is
definitely the food. I enjoy exploring new places, meeting
people, and getting involved in different activities.
If you happen to see me at a campus event, there's a good
chance I heard something about free food!

My life has been full of unexpected changes and adventures,
and I've come to realize that not everything needs to go
according to plan. Sometimes, it's better to embrace the
unexpected, go with the flow, and enjoy the moment.


## My Philosophy

Maybe it's because I've watched too many Bruce Lee movies,
but I've always liked his philosophy of being like water.

Life doesn't always move in the direction we expect,
and I believe there's value in learning to adapt,
find new paths, and keep moving forward.

To me, being like water means remaining flexible without
losing sight of where you want to go.


## Academic Interests

As a Computer Science student with a minor in Data Analytics,
I am interested in exploring how computational technologies
can improve efficiency and solve problems across different
disciplines.

I am particularly interested in the applications of
Computer Science in medicine, finance, physics, and chemistry.

My long-term goal is to explore how technology can optimize
existing systems, improve decision-making, and accelerate
scientific discovery.

I hope to pursue opportunities that allow me to combine
computing with other fields and contribute to meaningful,
interdisciplinary solutions.
