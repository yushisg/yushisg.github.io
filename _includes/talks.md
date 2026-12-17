{% assign talks_shown = 6 %}
<h2 id="presentations" style="margin: 2px 0px -15px;">Recent Presentations</h2>

<ul class="timeline">
{% assign talks = site.data.presentations | sort: "date" | reverse %}
{% for item in talks limit: talks_shown %}
  <li>
    <span class="tl-date">{{ item.date | date: "%b %Y" }}</span>
    <div class="tl-body">
      <div class="title">{% if item.page %}<a href="{{ item.page }}">{{ item.title }}</a>{% else %}{{ item.title }}{% endif %}</div>
      {% if item.authors %}<div>{{ item.authors }}</div>{% endif %}
      <div><em>{{ item.venue }}</em>{% if item.tag %} <strong><i style="color:#3ce7b7">{{ item.tag }}</i></strong>{% endif %}</div>
    </div>
  </li>
{% endfor %}
</ul>

<p class="timeline-more">→ <a href="{{ site.cv_link | relative_url }}">Full list of presentations in my CV</a></p>
