---
layout: default
title: "WriteOps Press"
description: "Independent romance press publishing dark MM romance, monster romance, why-choose romantasy, and dark fantasy romance."
permalink: /
body_class: press-home midnight-home
---

{% assign shelf_titles = "Monster on the Rim|Terms of Ownership|Revel of Monsters|The Key and the Claim" | split: "|" %}
{% assign shelf_glows = "#533842|#462d46|#594029|#37304e" | split: "|" %}
{% assign shelf_genres = "MM monster romance|Dark MM BDSM|Why-choose monster romantasy|MF monster romance" | split: "|" %}

<section class="midnight-hero">
  <div class="container">
    <p class="midnight-eyebrow">The WriteOps Bookshelf</p>
    <h1>Good luck <em>putting it down.</em></h1>
    <p class="midnight-lead">Dark romance, dark fantasy, and love that bites back.</p>
    <div class="midnight-actions">
      <a class="midnight-button" href="{{ '/books/' | relative_url }}">Browse all books</a>
      <a class="midnight-quiet" href="#audiobooks">Explore audiobooks</a>
    </div>
  </div>
</section>

<section id="books" class="container midnight-shelf-section" aria-labelledby="midnight-shelf-title">
  <h2 id="midnight-shelf-title">On the shelf</h2>
  <div class="midnight-shelf">
    {% for pen in site.pen_names %}
    {% assign pen_books_key = 'books_' | append: pen.data_key %}
    {% assign selected_title = shelf_titles[forloop.index0] %}
    {% assign book = site.data[pen_books_key] | where: "title", selected_title | first %}
    {% if book %}
    {% assign book_slug = book.title | slugify %}
    <article class="midnight-book" style="--midnight-glow: {{ shelf_glows[forloop.index0] }};">
      <a href="{{ '/books/' | append: pen.id | append: '/' | append: book_slug | append: '/' | relative_url }}">
        <div class="midnight-frame">
          <img src="{{ book.cover | relative_url }}" alt="" width="320" height="480" decoding="async">
        </div>
        <h3>{{ book.title | escape }}</h3>
        <p>{{ pen.name | escape }}</p>
      </a>
    </article>
    {% endif %}
    {% endfor %}
  </div>
</section>

<section id="authors" class="container midnight-band" aria-labelledby="midnight-author-title">
  <p class="midnight-eyebrow">Browse by author</p>
  <h2 id="midnight-author-title">Choose your corner of the shelf</h2>
  <div class="midnight-authors">
    {% for pen in site.pen_names %}
    <a class="midnight-author" href="{{ '/authors/' | append: pen.id | append: '/' | relative_url }}" style="--midnight-pen: {{ pen.accent }};">
      <span>{{ shelf_genres[forloop.index0] }}</span>
      <strong>{{ pen.name | escape }}</strong>
    </a>
    {% endfor %}
  </div>
</section>

<section id="audiobooks" class="container midnight-band midnight-audio" aria-labelledby="midnight-audio-title" data-book-title="Claimed by the Chieftain" data-author="Rook Brennan" data-edition="audiobook" data-link-placement="homepage_audio_feature">
  {% assign featured_audio = site.data.audiobooks | where: "title", "Claimed by the Chieftain" | first %}
  <a class="midnight-audio-cover" href="{{ '/books/rook-brennan/claimed-by-the-chieftain/' | relative_url }}" aria-label="About Claimed by the Chieftain">
    <img src="{{ '/assets/covers/rook/claimed-by-the-chieftain.jpg' | relative_url }}" alt="" width="320" height="480" loading="lazy" decoding="async">
  </a>
  <div>
    <p class="midnight-eyebrow">Audiobooks</p>
    <h2 id="midnight-audio-title">Take the story with you.</h2>
    <p class="midnight-lead">Try <cite>Claimed by the Chieftain</cite> by Rook Brennan.</p>
    <div class="midnight-actions">
      <a class="midnight-button" href="https://www.kobo.com/us/en/audiobook/claimed-by-the-chieftain-2" data-store-region="us">Kobo US</a>
      {% if featured_audio.stores.kobo %}
      <a class="midnight-button midnight-outline" href="{{ featured_audio.stores.kobo | escape }}" data-store-region="ca">Kobo Canada</a>
      {% endif %}
      <a class="midnight-quiet" href="{{ '/audiobooks/' | relative_url }}">All audiobooks</a>
    </div>
  </div>
</section>
