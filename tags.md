---
layout: page
title: Tags
---

<p class="tag-filter">
  {% assign sorted_tags = site.tags | sort %}
  {% for tag in sorted_tags %}
    <button class="tag-chip" type="button" data-target="#{{ tag[0] | slugify }}">#{{ tag[0] }}</button>
  {% endfor %}
</p>

<div id="tag-groups">
  {% assign sorted_tags = site.tags | sort %}
  {% for tag in sorted_tags %}
    <section class="tag-group" id="{{ tag[0] | slugify }}" data-tag="{{ tag[0] | slugify }}">
      <h3>{{ tag[0] }}</h3>
      <ul>
        {% for post in tag[1] %}
          <li>
            <time>{{ post.date | date: "%d %b %Y" }}</time> -
            <a href="{{ post.url | prepend: site.baseurl | replace: '//', '/' }}">{{ post.title }}</a>
          </li>
        {% endfor %}
      </ul>
    </section>
  {% endfor %}
</div>

<script>
  (function () {
    var groups = document.querySelectorAll('.tag-group');
    var chips = document.querySelectorAll('.tag-chip');

    function showOnly(slug) {
      groups.forEach(function (g) {
        g.classList.toggle('hidden-tag', g.getAttribute('data-tag') !== slug);
      });
      chips.forEach(function (c) {
        c.classList.toggle('active', c.getAttribute('data-target') === '#' + slug);
      });
    }

    function showAll() {
      groups.forEach(function (g) { g.classList.remove('hidden-tag'); });
      chips.forEach(function (c) { c.classList.remove('active'); });
    }

    chips.forEach(function (c) {
      c.addEventListener('click', function () {
        var slug = c.getAttribute('data-target').slice(1);
        if (c.classList.contains('active')) {
          showAll();
          if (history.replaceState) history.replaceState(null, '', '/tags');
          return;
        }
        showOnly(slug);
        if (history.replaceState) history.replaceState(null, '', '/tags#' + slug);
      });
    });

    if (location.hash && location.hash.length > 1) {
      var slug = decodeURIComponent(location.hash.slice(1));
      if (document.getElementById(slug)) showOnly(slug);
    }
  })();
</script>
