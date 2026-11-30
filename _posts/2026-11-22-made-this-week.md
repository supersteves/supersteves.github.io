---
layout: post
title: "Made this week, 16-22 November 2026"
heading: "Made this week"
dates: "16-22 November 2026"
date: 2026-11-22 12:00:00 +0000
lead: "Our knowledge assistant can now call in a cleverer AI for a consultation"
week: 2026-11-16
also:
  - "Building Freddie's document search into Omniscope, pictures included"
  - "Opening Wax to everyone at Visokio"
thumbnail: "/assets/2026-11-16/hero.jpg"
excerpt: "Our in-house knowledge assistant (we call him Freddie) answers the team's questions in Slack from our own tickets, documents and history. He runs on open models on GPUs we rent and run ourselves, so none of that material goes to an outside AI company. But those models know less of the wider world than the big hosted ones."
description: "Each week I build things I want, things my work needs, and fixes for things that annoy me, often in the evenings and at weekends. This is what came out of this one."
---

![A little robot waits at a border post while I check its papers, some lines blacked out, before the barrier lifts for a giant robot]({{ "/assets/2026-11-16/hero.jpg" | relative_url }})

## Our knowledge assistant can now call in a cleverer AI for a consultation

Our in-house knowledge assistant (we call him **Freddie**) answers the team's questions in Slack from our own tickets, documents and history. He runs on open models on GPUs we rent and run ourselves, so none of that material goes to an outside AI company. But those models know less of the wider world than the big hosted ones.

So I gave Freddie a way to consult one of them, the way a doctor might ask a specialist for a second opinion. He writes up the question as a short brief, with customers' names taken out, and posts it in the Slack thread. Nothing goes out until someone in the thread has read it and said yes.

The first time it ran, the expert's answer ended with six questions for Freddie to look into, all worth asking. He can now go and find the answers himself and offer them as the next thing to send, which needs its own yes.

## Building Freddie's document search into Omniscope, pictures included

For months Freddie has been finding things in our own documents: he searches them, reads the right pages and answers from what they say. Last month someone suggested Omniscope, our analytics software, could do the same with a company's own documents, an intranet say, or policies with the figures buried in the text. This week I started building it in.

It starts from Freddie's own search tools, rebuilt inside Omniscope, so that a workflow can hold a company's documents and Omniscope's AI can search and read them when you ask it something. The first thing built was a test that runs Freddie's tools and the new ones on the same searches, and it accepts no difference at all in what comes back.

I wanted pictures as well as text. An AI request in a workflow can now send images to a model, so you can ask it about every picture in a collection, and a photo gallery shows the pictures in a report.

So far I've built two demos, one on the UK law on stamp taxes and one on a museum's photo collection, and it answers questions on both. None of this is in a release yet.

## Opening Wax to everyone at Visokio

**Wax**, which I wrote about last week, lets colleagues who don't write code change Omniscope by chatting with an agent. On Monday I opened it to everyone at [Visokio](https://visokio.com/). Before telling the team, I had an agent that played no part in building it review the security of the whole thing, app and server together, and our agents now do that for any system whose security has been reworked more than once.

How Wax came about is on the company blog: [The feature request that arrives as a working prototype](https://visokio.com/2026/11/21/the-feature-request-that-arrives-as-a-working-prototype/).
