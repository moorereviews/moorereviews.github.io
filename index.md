---
layout: null
---
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{{ site.title }}</title>
<style>
  html, body { background:#000; color:#fff; }
  body { font:18px/1.6 sans-serif; text-align:center; margin:0; min-height:100vh; }
  main { max-width:700px; margin:0 auto; padding:24px 16px; }
  img { max-width:100%; height:auto; }
  a { color:#fff; }
  article { border-top:1px solid #444; margin-top:40px; padding-top:16px; }
</style>
</head>
<body>
<main>
<h1>{{ site.title }}</h1>
<p>{{ site.description }}</p>
{% assign img = 'src="' | append: site.baseurl | append: '/images/' %}
{% for post in site.posts %}
<article>
  <h2>{{ post.title }}</h2>
  <p><small>{{ post.date | date: "%B %-d, %Y" }}</small></p>
  {{ post.content | replace: 'src="/images/', img }}
</article>
{% endfor %}
</main>
</body>
</html>
