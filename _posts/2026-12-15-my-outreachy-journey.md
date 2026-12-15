---
layout: default
title: "Beyond the Source Code: My Outreachy Journey Begins"
date: 2026-12-15
categories: outreachy
---

# Beyond the Source Code: My Outreachy Journey Begins

Hello, everyone! :)

I'm Sowmya from India, and I'm really excited to be joining the Linux Kernel community as an Outreachy intern for the December 2026 cohort!

This is my first-ever blog post. I thought starting a blog would be a nice way to document everything I learn during Outreachy, share my experiences, and hopefully help someone who is interested in getting started with kernel development.

## What brought me here?

I've always been curious about how things work internally. I'm particularly passionate about operating systems, systems programming, and understanding how hardware and software interact.

Whenever I learned about concepts like process scheduling, memory management, or synchronization, I found myself wanting to know more. How are these mechanisms actually implemented? How does the kernel handle so many things at once?

I wanted to explore these concepts beyond textbooks, and that's what drew me to the Linux kernel. The possibility of contributing to the very code I was trying to understand made it even more exciting.

## Why Outreachy?

[Outreachy](https://www.outreachy.org/) provides paid internships in open source to people who are underrepresented in technology and face systemic barriers to participation.

As a woman interested in systems programming and kernel development, this is one of the reasons I really appreciate Outreachy. There are so many people who are passionate about technology but may not have equal access to opportunities, resources, or mentorship. Outreachy gives them a chance to explore their interests and contribute to projects they care about.

For me, the most exciting part was the opportunity to work on real problems while learning directly from experienced developers.

When I came across the Linux kernel projects, I knew I wanted to apply. I was curious to experience how kernel development actually happens and wanted to challenge myself by contributing to a project of this scale.

## From reading code to submitting patches

The contribution period was quite an experience, although my sleep schedule might disagree!

One thing I quickly discovered about reading kernel code is that you rarely end up reading just one file. An unfamiliar macro leads you to a header file, which leads you to another function, and before you know it, you've spent hours exploring something you weren't even looking for in the first place!

There were times when I had to go through the same piece of code repeatedly before it finally made sense. I enjoyed those little moments of figuring things out, and they were a big part of what kept me going throughout the contribution period.

Apart from exploring kernel internals, I was also getting familiar with a completely different development workflow: preparing patches, writing commit messages, working with mailing lists, and understanding feedback from maintainers.

Here are a few contributions I worked on during this period:

- [Greybus: Fix loopback Kconfig help text](https://lore.kernel.org/all/20261018172711.8013-1-sowmyatorra@gmail.com/)
- [Greybus: Use GFP_KERNEL for audio manager allocation](https://lore.kernel.org/all/20261023134046.9678-1-sowmyatorra@gmail.com/)
- [SCSI: Remove unused zone append tracepoints](https://lore.kernel.org/all/20261108064626.5539-1-sowmyatorra@gmail.com/)
- [DRM/Xe: Remove unused tracepoints](https://lore.kernel.org/all/20261108075335.13248-1-sowmyatorra@gmail.com/)

Receiving emails about some of my patches being accepted into maintainers' trees was definitely one of the highlights of my contribution period!

Something that surprised me was how much investigation could go into a patch that changes only a few lines of code. Sometimes, understanding the reason behind a change takes considerably longer than making the change itself.

## Getting to know the Linux kernel community

One of my favourite things about contributing to the Linux kernel is that there's so much to learn outside the source code itself.

I can go through old commits to understand why something was introduced, follow mailing list discussions, and see how a patch evolves through different revisions based on feedback.

Sometimes, I come across a discussion while investigating one issue and end up learning about something entirely unrelated.

I also love how developers from different parts of the world, many of whom may never have met in person, work together on the same project.

Being a contributor has given me a different perspective on open source. I really enjoy being part of a community where people openly share what they know, and where even a small contribution has its place.

## So, what am I working on?

My Outreachy project is **"Remove most known unused tracepoints from the Linux kernel,"** under the mentorship of Julian Braha.

For those who haven't come across tracepoints before, they allow developers to observe what's happening inside the kernel and are particularly useful for debugging and performance analysis.

As the kernel evolves, some tracepoints lose their callers and become unused. My work involves identifying these tracepoints, investigating why they are unused, and deciding how to address them.

An interesting thing I've already discovered during my first week is that an unused tracepoint doesn't necessarily need to be removed. It might be unused under one kernel configuration but still be needed under another.

I've been exploring different approaches to finding such tracepoints, and there's already quite a bit I'd like to write about. But I'll save that for another post!

## What's next?

Over the next three months, I want to become more comfortable navigating the kernel, improve my understanding of its internals, and get better at investigating problems independently.

I'm also looking forward to getting to know my fellow Outreachy interns, hearing about their experiences, and exploring the different projects they're working on.

A huge thank you to Julian Braha, Julia Lawall, and Steven Rostedt for their guidance, patience, valuable feedback, and for taking the time to answer my questions. I'm really grateful to have the opportunity to learn from them.

And, of course, a big thank you to the Outreachy team for making all of this possible and to the Linux kernel community for welcoming new contributors.

While Outreachy lasts three months, I hope my journey with the Linux kernel lasts much longer.

For now, I have plenty of kernel code to explore and a growing list of questions to answer!

Thanks for reading my first blog. See you in the next one! :)
