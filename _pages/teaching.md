---
layout: page
title: Teaching
---

<p>
Teaching materials for two courses in law and economics: a textbook, lecture
slides, problem sets with solutions, and practice exams for each. The full
source is on GitHub so other instructors can use or adapt it.
Everything is released under
<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.
</p>

{% for b in site.data.teaching %}
<h2>{{ b.title }}</h2>

<p>
{{ b.blurb }}
<br><i>{{ b.level }} level, in {{ b.language }}.</i>
</p>

<p>
<a href="{{ b.book }}">Read the book and slides</a> ·
<a href="{{ b.repo }}">Source on GitHub</a> ·
<a href="{{ b.repo }}/blob/main/ADAPTING.md">Use it in your course</a>{% if b.doi != "" %} ·
Cite: <a href="https://doi.org/{{ b.doi }}">doi:{{ b.doi }}</a>{% endif %}
</p>
{% endfor %}
