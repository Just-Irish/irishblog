---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ .Date | time.Format "2006-01-02" }}
lastmod: {{ .Date | time.Format "2006-01-02" }}
slug: "{{ .File.ContentBaseName | urlize }}"
draft: true
featured: false
tags: []
topics: []
summary: ""
# cover:
#   image: "/images/example.webp"
#   thumb: "/images/example-thumb.webp"
---