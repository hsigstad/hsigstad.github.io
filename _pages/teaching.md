---
layout: page
title: Teaching
---

<p>
I write my courses as open textbooks. Each book comes with lecture slides,
problem sets with solutions, and practice exams, and the full source is on
GitHub so other instructors can use or adapt it for their own teaching.
Everything is released under
<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.
</p>

{% for b in site.data.teaching %}
<h2>{{ b.title }}</h2>

<p>
{{ b.blurb }}
<br><i>{{ b.level }} level, in {{ b.language }}. Developed for {{ b.taught }}.</i>
</p>

<p>
<a href="{{ b.book }}">Read the book and slides</a> ·
<a href="{{ b.repo }}">Source on GitHub</a> ·
<a href="{{ b.repo }}/blob/main/ADAPTING.md">Use it in your course</a>{% if b.doi != "" %} ·
Cite: <a href="https://doi.org/{{ b.doi }}">doi:{{ b.doi }}</a>{% endif %}
</p>
{% endfor %}
