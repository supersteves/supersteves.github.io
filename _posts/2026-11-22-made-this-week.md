---
layout: post
title: "Made this week, 16-22 November 2026"
heading: "Made this week"
dates: "16-22 November 2026"
date: 2026-11-22 12:00:00 +0000
lead: "Freddie, our knowledge assistant, can now ask Claude for help"
week: 2026-11-16
also:
  - "Building Freddie's document search into Omniscope"
  - "Opening Wax to everyone at Visokio"
thumbnail: "/assets/2026-11-16/hero.jpg"
excerpt: "We call our in-house knowledge assistant Freddie. He answers the team's questions in Slack from our own tickets, documents and history. He runs on open models, on GPUs we rent and run ourselves, so none of that material goes to an outside AI company. But it's a small model, so he knows less of the wider world than the big hosted AI models do."
description: "I love building, fixing and improving things, at work and at home, and I can't get enough of it. This is what I made this week."
---

![A little robot waits at a border post while I check its papers, some lines blacked out, before the barrier lifts for a giant robot]({{ "/assets/2026-11-16/hero.jpg" | relative_url }})

## Freddie, our knowledge assistant, can now ask Claude for help

We call our in-house knowledge assistant **Freddie**. He answers the team's questions in Slack from our own tickets, documents and history. He runs on open models, on GPUs we rent and run ourselves, so none of that material goes to an outside AI company. But it's a small model, so he knows less of the wider world than the big hosted AI models do.

So I wrote down an idea: a way for Freddie to ask Claude (or some predefined frontier model) for _"a one shot expert consultation"_, providing a person has approved what gets sent. Talking it through later with my agent, I said: _"I definitely don't want to have any unsanctioned sending of stuff from Freddie to Claude."_

I didn't want to rely on a model interpreting what someone wrote to decide whether to send, so the approval has to be explicit. Freddie writes up the question as a short brief, with customers' names taken out, and posts it in the Slack thread, telling you exactly what to reply to send it. Nothing goes out until someone in the thread has read it and literally written the word yes.

What to call it took longer. I don't like "consult" or "second opinion", because the most important thing to imply is that we're asking for a more intelligent opinion. Neither says that. "Ask an expert" isn't bad, except it's three words. In the end it became "escalate".

The first time it ran, the expert's answer ended with six questions for Freddie to look into, all worth asking. He can now go and find the answers himself and offer them as the next thing to send, which needs its own yes.

## Building Freddie's document search into Omniscope

Last month someone suggested that Omniscope, our analytics software, could do for a company's own documents what Freddie does for ours. An intranet, say, or policies with the figures buried in the text. Freddie keeps our documents in dated folders, often with summaries at each level, so he can find his way to the right pages and read them. That turns out to work far better than searching an online service through its API, or searching the files on disk, so this week I started turning it into a product feature.

Freddie is written in TypeScript and Omniscope in Java. We weren't going to run his code inside Omniscope just to avoid porting it, when I'd expect a Claude Code session to do most of a port in a night. So his search tools are rebuilt inside Omniscope, and Freddie himself stays in TypeScript, which is lighter to build and run. That leaves two copies of the tools, and I prefer keeping them in sync. The first thing built was a test that runs his tools and the new ones on the same searches. The results have to match exactly.

Pictures can go in too: once a model has described a picture, it becomes a document like any other. An AI request in a workflow can now send images to a model, so you can ask it about every picture in a collection, and a photo gallery shows them in a report.

So far there are demos on the UK law on stamp taxes and a museum's photo collection, and it answers questions on both. But the demos' sample questions made it too easy: each one named the tool and the filter to use, then listed the steps, which no real user would do. So on another demo, built on our own help desk articles, I asked an ordinary support question: how can I use MCP (the standard way to connect tools to an AI)? It came back with a general knowledge answer about MCP. So I asked how I can use MCP in Omniscope, and it said it couldn't help me with that. It hadn't connected the dots that it was looking at a repository of help desk articles about Omniscope.

What we really want is for the AI to figure out how to solve the problem, and which tools to use, from the kind of question a user would normally ask. None of this is in a release yet.

![Omniscope answering a question about travel guides: Marrakech has the best street food of the places visited, and Hanoi is the one to try next]({{ "/assets/2026-11-16/travel-guides-answer.jpg" | relative_url }})

_Another demo, on travel guides: asked which of the places we'd visited has the best street food, it picks Marrakech, and suggests Hanoi next_
{: .caption}

## Opening Wax to everyone at Visokio

On Monday I opened **Wax** to everyone at [Visokio](https://visokio.com/). Wax, which [I wrote about last week]({{ '/2026/11/15/made-this-week/' | relative_url }}), lets colleagues who don't write code change Omniscope by chatting with an agent. Now it had to work for lots of people, developers and non-developers alike, so everyone has a role: Member, Developer or Admin, and only an Admin can change roles.

At the end of the week I demoed it in stand-up. It's pretty cool, and it went down very well. That felt like a good point to pause development and let the team use it.

On Saturday my article about Wax went out on the company blog: [The feature request that arrives as a working prototype](https://visokio.com/2026/11/21/the-feature-request-that-arrives-as-a-working-prototype/).
