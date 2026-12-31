---
layout: page
title: Teaching
---

<p>
Teaching materials for two law and economics courses: two books with lecture
slides, problem sets, and practice exams. The courses teach law and business
students broad economic reasoning skills. They use a small set of economic
theory, mostly cost-benefit analysis and incentive analysis, and are
case-based, focused on solving business-relevant problems. Neither course
requires any previous exposure to economics.
</p>

<p>
The books are meant to be used with AI. Students can work with the book
through their AI assistant, and the materials include prompts for getting AI
feedback on their economic reasoning and for generating practice exam
questions. The books were written with heavy help from AI, starting from my
pre-AI lecture slides and transcripts of my lectures. Linters and Claude skills
keep terminology and models consistent across chapters.
</p>

<p>
The material is not perfect and keeps evolving. Both courses are released
under <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>:
feel free to fork the repositories and adapt them to your own course.
</p>

{% for b in site.data.teaching %}
<h2>{{ b.title }}</h2>

<p>{{ b.blurb }}</p>

<p>
<a href="{{ b.book }}">Read the book and slides</a> ·
<a href="{{ b.repo }}">Source on GitHub</a> ·
<a href="{{ b.repo }}/blob/main/ADAPTING.md">Adapt to your course</a>{% if b.doi != "" %} ·
Cite: <a href="https://doi.org/{{ b.doi }}">doi:{{ b.doi }}</a>{% endif %}
</p>
{% endfor %}
