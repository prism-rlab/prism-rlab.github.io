---
title: Publications
body_class: publications-page
description: Selected publications from PRISM Lab.
---

<section class="page-hero">
  <div class="container">
    <h1>Selected publications</h1>
    <p>Browse papers by topic or see the <a href="{{ site.author.scholar }}">full list on Google Scholar →</a></p>
    <p class="author-key"><strong>*</strong> PRISM student co-author</p>
  </div>
</section>

<section class="section">
  <div class="container publication-groups">
    {% for group in site.data.publications.groups %}
      <section class="publication-topic">
        <div class="publication-topic-heading">
          <h2>{{ group.topic }}</h2>
          <p>{{ group.summary }}</p>
        </div>
        <div class="publication-list">
          {% for pub in group.papers %}
            <article class="publication" id="{{ pub.id }}">
              <div class="pub-year">{{ pub.year }}</div>
              <div>
                <h3>{{ pub.title }}</h3>
                <p class="pub-authors">{% assign authors = pub.authors | split: ", " %}{% for author in authors %}{{ author }}{% if pub.students contains author %}<sup>*</sup>{% endif %}{% unless forloop.last %}, {% endunless %}{% endfor %}</p>
                <p class="pub-meta"><strong>{{ pub.venue }}</strong></p>
                {% if pub.note %}<p class="publication-note">{{ pub.note }}</p>{% endif %}
                <div class="pub-links">
                  {% for link in pub.links %}
                    <a href="{{ link[1] }}">{% if link[0] == "doi" %}DOI{% else %}{{ link[0] | capitalize }}{% endif %}</a>
                  {% endfor %}
                </div>
              </div>
            </article>
          {% endfor %}
        </div>
      </section>
    {% endfor %}
  </div>
</section>
