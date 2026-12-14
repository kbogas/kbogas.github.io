---
layout: page
permalink: /publications/
title: Publications
description: Papers and preprints on graph learning, language models and applied machine learning.
scholar:
  sort_by: year, month
  order: descending
---

<label for="filter">Search by title, author, venue or year</label>
<input id="filter" type="search" placeholder="e.g. FastRank" autocomplete="off">
<p id="count" role="status"></p>
<div class="publications">
  {% bibliography %}
</div>
<script>
  const search = document.querySelector('#filter');
  function filterPapers() {
    const terms = search.value.toLowerCase().trim().split(/\s+/);
    let total = 0;
    for (const list of document.querySelectorAll('ol.bibliography')) {
      const year = list.previousElementSibling;
      let matches = 0;
      for (const paper of list.children) {
        const text = (year.textContent + ' ' + paper.textContent).toLowerCase();
        paper.hidden = !terms.every(term => text.includes(term));
        if (!paper.hidden) matches++;
      }
      list.hidden = year.hidden = !matches;
      total += matches;
    }
    document.querySelector('#count').textContent = total === 1 ? '1 publication' : `${total} publications`;
  }
  search.addEventListener('input', filterPapers);
  filterPapers();
</script>
