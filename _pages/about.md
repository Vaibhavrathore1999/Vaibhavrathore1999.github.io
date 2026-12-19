---
layout: portfolio
title: "Vaibhav Rathore"
permalink: /
home: true
description: "AI researcher at IIT Bombay and Motilal Oswal. Exploring generalization, open-world learning, and AI for real-world systems."
redirect_from: [/about/, /about.html]
---

<section class="academic-intro" aria-labelledby="intro-title">
  <div>
    <h1 id="intro-title">Vaibhav Rathore</h1>
    <p class="intro-role">Ph.D. Scholar, IIT Bombay · Senior AI Data Scientist, MOFSL</p>
    <p>I am a Ph.D. scholar at <a href="https://vimage.iitb.ac.in" target="_blank" rel="noopener">VImage Lab</a>, <a href="https://www.iitb.ac.in" target="_blank" rel="noopener">IIT Bombay</a> (advised by <a href="https://biplab-banerjee.github.io" target="_blank" rel="noopener">Prof. Biplab Banerjee</a>) and a Senior AI Data Scientist at <a href="https://www.motilaloswal.com" target="_blank" rel="noopener">Motilal Oswal Financial Services</a>. I completed my M.S. by Research in AI and Data Science at <a href="https://www.minds.iitb.ac.in" target="_blank" rel="noopener">C-MInDS</a>, <a href="https://www.iitb.ac.in" target="_blank" rel="noopener">IIT Bombay</a>, after studying Mechanical Engineering at <a href="https://www.mnnit.ac.in" target="_blank" rel="noopener">MNNIT Allahabad</a>.</p>
    <p>My research focuses on learning systems that generalize across domains and discover new categories. I also work on multilingual models, multimodal learning, and financial AI.</p>
    <div class="text-links intro-links">
      <a href="{{ site.resume_url | relative_url }}" download><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="8" y1="13" x2="16" y2="13"/><line x1="8" y1="17" x2="13" y2="17"/></svg>CV (PDF)</a>
      <a href="mailto:{{ site.data.cv.basics.email }}"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2" y="4" width="20" height="16" rx="2"/><polyline points="22,6 12,13 2,6"/></svg>Email</a>
      <a href="{{ site.author.googlescholar }}" target="_blank" rel="noopener"><svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M12 3 1 9l4 2.18v6L12 21l7-3.82v-6l2-1.09V17h2V9L12 3zm6.82 6L12 12.72 5.18 9 12 5.28 18.82 9zM17 15.99l-5 2.73-5-2.73v-3.72L12 15l5-2.73v3.72z"/></svg>Google Scholar</a>
      <a href="https://github.com/Vaibhavrathore1999" target="_blank" rel="noopener"><svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M12 .5C5.65.5.5 5.65.5 12a11.5 11.5 0 0 0 7.86 10.92c.58.1.79-.25.79-.56v-2c-3.2.7-3.87-1.36-3.87-1.36-.52-1.33-1.28-1.68-1.28-1.68-1.04-.71.08-.7.08-.7 1.15.08 1.76 1.18 1.76 1.18 1.03 1.76 2.7 1.25 3.35.96.1-.74.4-1.25.73-1.54-2.55-.29-5.24-1.28-5.24-5.68 0-1.26.45-2.28 1.18-3.09-.12-.29-.51-1.46.11-3.04 0 0 .97-.31 3.16 1.18a10.9 10.9 0 0 1 5.76 0c2.2-1.49 3.16-1.18 3.16-1.18.62 1.58.23 2.75.11 3.04.74.81 1.18 1.83 1.18 3.09 0 4.41-2.69 5.39-5.25 5.67.41.35.78 1.05.78 2.12v3.14c0 .31.21.67.8.56A11.5 11.5 0 0 0 23.5 12C23.5 5.65 18.35.5 12 .5z"/></svg>GitHub</a>
      <a href="{{ site.author.linkedin }}" target="_blank" rel="noopener"><svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z"/></svg>LinkedIn</a>
    </div>
  </div>
  <figure class="portrait"><img src="{{ '/images/profile.png' | relative_url }}" alt="Vaibhav Rathore" width="210" height="252" fetchpriority="high"></figure>
</section>

<section id="news" class="home-section" aria-labelledby="news-title">
  <h2 id="news-title">News</h2>
  <ul class="news-list">
    {% assign recent = site.data.timeline | where: 'recent', true %}{% for item in recent reversed %}<li><span class="meta">{{ item.year }}</span><span>{% if item.link %}<a href="{{ item.link | relative_url }}">{{ item.title }}</a>{% else %}{{ item.title }}{% endif %}.</span></li>{% endfor %}
  </ul>
</section>

<section id="publications" class="home-section" aria-labelledby="publications-title">
  <h2 id="publications-title">Publications</h2>
  <p class="section-intro">Published and accepted work. See also <a href="{{ site.author.googlescholar }}">Google Scholar</a>.</p>
  <ol class="simple-publications">
    {% for work in site.data.research.published %}
    <li id="{{ work.id }}" class="pub-row">
      <a class="pub-thumb{% unless work.image %} pub-thumb-text{% endunless %}" href="{% if work.links.size > 0 %}{{ work.links.first.url }}{% else %}{{ '/publications/' | relative_url }}#{{ work.id }}{% endif %}"{% if work.links.size > 0 %} target="_blank" rel="noopener"{% endif %}>{% if work.image %}<img src="{{ work.image | relative_url }}" alt="{{ work.title | escape }} teaser figure" loading="lazy">{% else %}<span>{{ work.venue | escape }}</span><small>{{ work.status }}</small>{% endif %}</a>
      <div class="pub-body">
        <h3>{% if work.links.size > 0 %}<a href="{{ work.links.first.url }}" target="_blank" rel="noopener">{{ work.title | escape }}</a>{% else %}{{ work.title | escape }}{% endif %}</h3>
        <p class="authors">{{ work.authors | escape | replace: 'Vaibhav Rathore', '<strong>Vaibhav Rathore</strong>' }}</p>
        <p class="publication-venue">{{ work.venue | escape }} · {{ work.status }}{% if work.note %} · {{ work.note }}{% endif %}</p>
        {% if work.links.size > 0 %}<div class="text-links">{% for link in work.links %}<a href="{{ link.url }}" target="_blank" rel="noopener">{{ link.label }}</a>{% endfor %}</div>{% endif %}
      </div>
    </li>
    {% endfor %}
  </ol>
  <p class="section-intro"><a href="{{ '/projects/' | relative_url }}">Research themes &amp; ongoing projects →</a></p>
</section>

<section id="blog" class="home-section" aria-labelledby="blog-title">
  <h2 id="blog-title">Blog</h2>
  <ul class="simple-blog">{% assign native_posts = site.posts | where: 'native_article', true %}{% for post in native_posts limit:3 %}<li><a href="{{ post.url | relative_url }}">{{ post.title }}</a><p>{{ post.excerpt }}</p></li>{% endfor %}{% for article in site.data.writing limit:4 %}<li><a href="{{ article.url }}">{{ article.title }}</a><p>{{ article.summary | capitalize }}</p></li>{% endfor %}</ul>
  <a href="{{ '/medium/' | relative_url }}">All writing →</a>
</section>

<section id="experience" class="home-section" aria-labelledby="experience-title">
  <h2 id="experience-title">Experience</h2>
  <ul class="simple-experience">{% for job in site.data.cv.work %}<li><p class="meta">{{ job.startDate | append: '-01' | date: '%b %Y' }} – {% if job.endDate == 'Present' %}Present{% else %}{{ job.endDate | append: '-01' | date: '%b %Y' }}{% endif %}</p><div class="org-entry">{% if job.logo %}{% if job.url %}<a href="{{ job.url }}" title="{{ job.company }}" target="_blank" rel="noopener"><img class="org-logo" src="{{ job.logo | relative_url }}" alt="{{ job.company }} logo" width="26" height="26" loading="lazy"></a>{% else %}<img class="org-logo" src="{{ job.logo | relative_url }}" alt="{{ job.company }} logo" width="26" height="26" loading="lazy">{% endif %}{% endif %}<div><h3>{{ job.position }}</h3><p>{% if job.url %}<a href="{{ job.url }}" target="_blank" rel="noopener">{{ job.company }}</a>{% else %}{{ job.company }}{% endif %}</p></div></div></li>{% endfor %}</ul>
</section>

<section id="education" class="home-section" aria-labelledby="education-title">
  <h2 id="education-title">Education</h2>
  <ul class="simple-experience">{% for item in site.data.cv.education limit:3 %}<li><p class="meta">{{ item.startDate }} – {{ item.endDate }}</p><div class="org-entry">{% if item.logo or item.labLogo %}<div class="org-logos">{% if item.logo %}{% if item.url %}<a href="{{ item.url }}" title="{{ item.institution }}" target="_blank" rel="noopener"><img class="org-logo" src="{{ item.logo | relative_url }}" alt="{{ item.institution }} logo" width="26" height="26" loading="lazy"></a>{% else %}<img class="org-logo" src="{{ item.logo | relative_url }}" alt="{{ item.institution }} logo" width="26" height="26" loading="lazy">{% endif %}{% endif %}{% if item.labLogo %}<a href="{{ item.labUrl }}" title="{{ item.lab }}" target="_blank" rel="noopener"><img class="org-logo" src="{{ item.labLogo | relative_url }}" alt="{{ item.lab }} logo" width="26" height="26" loading="lazy"></a>{% endif %}</div>{% endif %}<div><h3>{{ item.studyType }} · {% if item.url %}<a href="{{ item.url }}" target="_blank" rel="noopener">{{ item.institution }}</a>{% else %}{{ item.institution }}{% endif %}</h3><p>{{ item.area }}{% if item.lab %} · <a href="{{ item.labUrl }}" target="_blank" rel="noopener">{{ item.lab }}</a>{% endif %}{% if item.advisor %} · Advisor: <a href="{{ item.advisorUrl }}" target="_blank" rel="noopener">{{ item.advisor }}</a>{% endif %}</p></div></div></li>{% endfor %}</ul>
</section>

<section id="awards" class="home-section" aria-labelledby="awards-title">
  <h2 id="awards-title">Awards</h2>
  {% for award in site.data.cv.awards %}<p>{{ award.date | date: '%Y' }} · <strong>{{ award.title }}</strong>, {{ award.awarder }}.</p>{% endfor %}
  <p><a href="{{ '/cv/' | relative_url }}">Full academic CV</a> · <a href="{{ site.resume_url | relative_url }}" download>Download resume (PDF)</a></p>
</section>

<section id="contact" class="home-section" aria-labelledby="contact-title">
  <h2 id="contact-title">Contact</h2>
  <p>Feel free to reach out for research collaborations, discussions, or opportunities.</p>
  <p><a href="mailto:{{ site.data.cv.basics.email }}">{{ site.data.cv.basics.email }}</a> · <a href="mailto:vaibhav.rathore@iitb.ac.in">vaibhav.rathore@iitb.ac.in</a></p>
</section>
