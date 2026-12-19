---
title: People
description: Meet the PRISM team and explore student research at UMass Boston.
---
<section class="page-hero">
  <div class="container">
    <h1>People</h1>
    <p>Our students work across computer science, computational sciences and physics at UMass Boston.</p>
  </div>
</section>
<div class="container team">
  <section>{% include director.html %}</section>
  {% assign groups = "phd_students|masters_students|undergraduate_students|alumni" | split: "|" %}
  {% assign titles = "PhD students|Master’s students|Undergraduate students|Alumni" | split: "|" %}
  {% for group in groups %}
    <section>
      <h2>{{ titles[forloop.index0] }}</h2>
      <div class="people-grid">
        {% for person in site.data.people[group] %}
          {% include person-card.html person=person %}
        {% endfor %}
      </div>
    </section>
  {% endfor %}
  <section>
    <h2>Research mentoring</h2>
    <p>Students work with the director in individual meetings to develop questions, test ideas and write papers. For example, Luis González-Gudiño led the development of a Bayesian method for adapting radio maps as interference sources move.</p>
    <a href="{{ '/contact/' | relative_url }}">Interested in joining PRISM? →</a>
  </section>
</div>
