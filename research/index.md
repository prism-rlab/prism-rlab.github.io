---
title: Research
description: How PRISM learns from partial observations, adapts to change and selects new measurements.
---
{% include papers.html %}
<section class="page-hero">
  <div class="container">
    <p class="eyebrow">Research</p>
    <h1>Learning from partial observations</h1>
    <p>Our work starts with three questions. What can we infer from the measurements we have? What changes as new data arrive? What should we measure next?</p>
    <nav class="person-links" aria-label="Research directions">
      {% for theme in site.data.research %}<a href="#{{ theme.id }}">{{ theme.title }}</a>{% endfor %}
    </nav>
  </div>
</section>
<div class="container">
  {% for theme in site.data.research %}
    {% assign figure = site.data.highlights | where: "id", theme.figure | first %}
    <section class="research-row" id="{{ theme.id }}">
      <div>
        <p class="eyebrow">{{ theme.title }}</p>
        <h2>{{ theme.question }}</h2>
        <p>{{ theme.summary }}</p>
        <p>{{ theme.example }}</p>
        <h3>At PRISM</h3>
        <p>{{ theme.ongoing }}</p>
        <div class="reading">{% include paper-links.html ids=theme.papers %}</div>
      </div>
      <figure>
        <a href="{{ figure.image | relative_url }}"><img src="{{ figure.image | relative_url }}" alt="{{ figure.alt }}"></a>
        <figcaption>{{ theme.caption }} <a href="{{ '/publications/' | relative_url }}#{{ figure.id }}">Source →</a></figcaption>
      </figure>
    </section>
  {% endfor %}
</div>
<section class="section section-muted">
  <div class="container">
    <div class="section-title"><h2>Where we apply these methods</h2></div>
    <div class="card-grid">
      <article class="direction"><h3>Navigation and tracking</h3><p>How can a receiver localize interference when buildings distort radio signals?</p><a href="{{ '/publications/' | relative_url }}#hybrid">Radio propagation models →</a></article>
      <article class="direction"><h3>Health and behavior</h3><p>When do physiological signals add information beyond a person’s behavioral history?</p><a href="{{ '/publications/' | relative_url }}#wearable">Wearable sensing →</a></article>
      <article class="direction"><h3>Earth observation</h3><p>How can satellites with different resolutions and revisit times help us track changes in water coverage?</p><a href="{{ '/publications/' | relative_url }}#water">Surface water mapping →</a></article>
    </div>
  </div>
</section>
