---
title: "Publications"
layout: gridlay
sitemap: false
permalink: /publications/
---

## Publications

Peer-reviewed work grouped by venue type, newest first. The complete record is in my [CV]({{ site.url }}{{ site.baseurl }}/cv/yasser.pdf).

<nav class="jumpbar" aria-label="Publication sections">
  <a href="#selected">Selected</a>
  <a href="#journals">Journals</a>
  <a href="#conferences">Conferences</a>
  <a href="#workshops">Workshops</a>
  <a href="#chapters">Book chapters</a>
  <a href="#books">Books</a>
  <a href="#local">Local venues</a>
  <a href="#other">Other</a>
  <a href="#patents">Patents</a>
  <a href="#talks">Talks &amp; tutorials</a>
</nav>

<h3 id="selected" class="section-anchor">Selected Publications</h3>

<div class="repcards">
{% bibliography --query @*[keywords ~= important] %}
</div>

<!-- <div class="jumbotron">
### Preprints
{% bibliography --query @unpublished %}
</div> -->

<div class="jumbotron" id="journals">
### Journal Articles
{% bibliography --query @article[keywords != localjournal && keywords != other]%}
</div>

<div class="jumbotron" id="conferences">
### International Conferences
{% bibliography --query @inproceedings[keywords != workshop && keywords != localconference && keywords != other] %}
</div>

<div class="jumbotron" id="workshops">
### International Workshops
{% bibliography --query @inproceedings[keywords = workshop] %}
</div>

<div class="jumbotron" id="chapters">
### Refereed Book Chapters
{% bibliography --query @incollection %}
</div>

<div class="jumbotron" id="books">
### Books
{% bibliography --query @book %}
</div>

<div class="jumbotron" id="local">
### Local Journals
{% bibliography --query @article[keywords = localjournal]%}

### Local Conferences
{% bibliography --query @inproceedings[keywords = localconference] %}
</div>

<div class="jumbotron" id="other">
### Other
{% bibliography --query @*[keywords ~= other] %}
</div>

<div class="jumbotron compact-patents" id="patents">
### Patents
<p class="compact-note">Summaries and diagrams are on the <a href="{{ site.url }}{{ site.baseurl }}/patents/">Patents page</a>.</p>
{% bibliography --query @patent %}
</div>

<div class="jumbotron" id="talks">
### Invited &amp; Industrial Talks
{% bibliography --query @misc[keywords = talk || keywords = industrialtalk] %}

### Tutorials
{% bibliography --query @misc[keywords = tutorial] %}
</div>
