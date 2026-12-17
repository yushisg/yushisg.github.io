<h2 id="publications" style="margin: 2px 0px -15px;">Recent Publications</h2>

<div class="publications">
<ol class="bibliography timeline">
{% for link in site.data.publications.main %}
<li>
  <span class="tl-date">{{ link.year }}</span>
  <div class="tl-body">
    <div class="title">{% if link.page %}<a href="{{ link.page }}">{{ link.title }}</a>{% else %}{{ link.title }}{% endif %}</div>
    <div class="author">{{ link.authors }}</div>
    <div class="periodical"><em>{{ link.conference }}</em>{% if link.notes %} <strong><i style="color:#3ce7b7">{{ link.notes }}</i></strong>{% endif %}</div>
    <div class="links">
      {% if link.pdf %}<a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">PDF</a>{% endif %}
      {% if link.code %}<a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Code</a>{% endif %}
      {% if link.page %}<a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Page</a>{% endif %}
      {% for ds in link.datasets %}<a href="{{ ds.url }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">{{ ds.label }}</a>{% endfor %}
      {% if link.bibtex %}<a href="{{ link.bibtex }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">BibTex</a>{% endif %}
      {% if link.others %}{{ link.others }}{% endif %}
    </div>
  </div>
</li>
{% endfor %}
</ol>
</div>

<p class="timeline-more">→ All publications: <a href="{{ site.google_scholar }}">Google Scholar</a> · <a href="{{ site.cv_link | relative_url }}">CV</a></p>
