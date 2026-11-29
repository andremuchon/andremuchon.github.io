---
layout: page
title: Notes
permalink: /notes/
---
{% assign groups = site.notes | group_by: "subject" | sort: "name" %}
{% for g in groups %}
### {{ g.name }}
{% for n in g.items %}
- [{{ n.title }}]({{ n.url | relative_url }})
{% endfor %}
{% endfor %}
