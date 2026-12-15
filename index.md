---
layout: default
title: Home
---

## About Me

Hi! I'm Torra Sowmya, an Outreachy intern with the Linux Kernel community for the December 2026 cohort.

I'm passionate about operating systems, Linux kernel development, and open-source software.

Through this blog, I'll be documenting my Outreachy journey, technical learnings, challenges, and contributions to the Linux kernel.

## My Outreachy Project

**Project:** Remove most known unused tracepoints from the Linux kernel

**Community:** Linux Kernel

**Mentors & Guidance:** Julian Braha, Julia Lawall, and Steven Rostedt

**Internship:** December 2026 – March 2027

## Blog Posts

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%B %d, %Y" }}
{% endfor %}

## Connect with Me

- [GitHub](https://github.com/Sowmyatorra)
- [RSS Feed]({{ "/feed.xml" | relative_url }})
