---
layout: page
title: Past Events
permalink: /past_events/
---

<style>
  /* ---------- Past Events photo galleries ---------- */
  .past-gallery {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;      /* a short last row sits in the middle */
    gap: 12px;
    margin: 1.25rem 0 3rem;
    padding: 0;
  }
  .past-gallery a {
    flex: 0 0 calc((100% - 24px) / 3);   /* 3 per row on desktop */
    aspect-ratio: 3 / 2;                  /* every tile the same shape */
    overflow: hidden;
    border-radius: 6px;
    background: #eee;
    box-shadow: 0 1px 4px rgba(0, 0, 0, 0.15);
    border-bottom: none;
    cursor: zoom-in;
  }
  .past-gallery img {
    display: block;
    width: 100%;
    height: 100%;
    max-width: none;
    margin: 0;
    object-fit: cover;
    transition: transform 0.25s ease;
  }
  .past-gallery a:hover img,
  .past-gallery a:focus img { transform: scale(1.05); }
  @media (max-width: 800px) { .past-gallery a { flex-basis: calc((100% - 12px) / 2); } }  /* 2 per row */
  @media (max-width: 480px) { .past-gallery a { flex-basis: 100%; } }                     /* 1 per row */

  /* ---------- full-size viewer ---------- */
  .pe-lightbox {
    position: fixed; inset: 0; z-index: 9999;
    display: none; align-items: center; justify-content: center;
    background: rgba(0, 0, 0, 0.9);
  }
  .pe-lightbox.open { display: flex; }
  .pe-lightbox img {
    max-width: 92vw; max-height: 84vh;
    border-radius: 4px; box-shadow: 0 4px 24px rgba(0, 0, 0, 0.5);
  }
  .pe-lightbox .pe-caption {
    position: absolute; bottom: 18px; left: 0; right: 0;
    text-align: center; color: #ddd; font-size: 0.9rem;
  }
  .pe-lightbox button {
    position: absolute; background: none; border: none; color: #fff;
    font-size: 2.6rem; line-height: 1; padding: 0.4rem 0.9rem;
    cursor: pointer; opacity: 0.8;
  }
  .pe-lightbox button:hover { opacity: 1; }
  .pe-lightbox .pe-close { top: 10px; right: 12px; }
  .pe-lightbox .pe-prev  { left: 8px;  top: 50%; transform: translateY(-50%); }
  .pe-lightbox .pe-next  { right: 8px; top: 50%; transform: translateY(-50%); }
</style>

{% comment %}
  Photos are read automatically from assets/website_photos/<year>/ and shown in file-name order.
  To add or remove a photo, just add or delete the file in that folder - nothing to edit here.
  Tall (portrait) photos are cropped in the grid; the lines marked "focus" below choose which
  part of those stays visible. The full photo always shows when clicked.
{% endcomment %}

{% assign events = "2026|Singapore (2026);2025|Cambridge, UK (2025);2024|Hong Kong (2024);2023|Cambridge, UK (2023)" | split: ";" %}

{% for ev in events %}
{% assign parts = ev | split: "|" %}
{% assign year = parts[0] %}
{% assign folder = "/assets/website_photos/" | append: year | append: "/" %}
{% assign photos = site.static_files | where_exp: "f", "f.path contains folder" | sort: "path" %}

## {{ parts[1] }}

{% if photos.size > 0 %}
<div class="past-gallery">
{% for p in photos %}{% case p.name %}{% when "2023_04.jpg" %}{% assign focus = "center bottom" %}{% when "2025_01.jpg" %}{% assign focus = "center 75%" %}{% when "2025_04.jpg" %}{% assign focus = "center 60%" %}{% else %}{% assign focus = "center center" %}{% endcase %}<a href="{{ p.path | relative_url }}" data-caption="{{ parts[1] }}"><img src="{{ p.path | relative_url }}" style="object-position: {{ focus }};" loading="lazy" alt="2D TMDs {{ year }} conference photo {{ forloop.index }}"></a>{% endfor %}
</div>
{% else %}
Photos coming soon.
{% endif %}
{% endfor %}

<div class="pe-lightbox" role="dialog" aria-modal="true" aria-label="Photo viewer">
  <button class="pe-close" aria-label="Close">&times;</button>
  <button class="pe-prev" aria-label="Previous photo">&#8249;</button>
  <img alt="">
  <button class="pe-next" aria-label="Next photo">&#8250;</button>
  <div class="pe-caption"></div>
</div>

<script>
(function () {
  var box = document.querySelector('.pe-lightbox');
  if (!box) return;
  var big = box.querySelector('img'), cap = box.querySelector('.pe-caption');
  var set = [], i = 0;
  function show() {
    var a = set[i];
    big.src = a.href;
    big.alt = a.querySelector('img').alt;
    cap.textContent = a.dataset.caption + '  ·  ' + (i + 1) + ' / ' + set.length;
  }
  function step(d) { i = (i + d + set.length) % set.length; show(); }
  function close() { box.classList.remove('open'); big.removeAttribute('src'); }
  document.querySelectorAll('.past-gallery a').forEach(function (a) {
    a.addEventListener('click', function (e) {
      e.preventDefault();
      set = Array.prototype.slice.call(a.parentNode.querySelectorAll('a'));
      i = set.indexOf(a);
      show();
      box.classList.add('open');
    });
  });
  box.querySelector('.pe-close').addEventListener('click', close);
  box.querySelector('.pe-prev').addEventListener('click', function (e) { e.stopPropagation(); step(-1); });
  box.querySelector('.pe-next').addEventListener('click', function (e) { e.stopPropagation(); step(1); });
  box.addEventListener('click', function (e) { if (e.target === box) close(); });
  document.addEventListener('keydown', function (e) {
    if (!box.classList.contains('open')) return;
    if (e.key === 'Escape') close();
    if (e.key === 'ArrowLeft') step(-1);
    if (e.key === 'ArrowRight') step(1);
  });
})();
</script>
