---
layout: page
title: Research
permalink: /research/
nav: true
nav_order: 2
---

<div class="publications" aria-label="Journal articles and arXiv preprints">

{% bibliography --query @article %}

{% bibliography --query @misc[arxiv] %}

</div>
