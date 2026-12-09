---
layout: post
title: "Made this week, 2-8 November 2026"
heading: "Made this week"
dates: "2-8 November 2026"
date: 2026-11-08 12:00:00 +0000
lead: "117 Omniscope custom views and blocks in one night, each tested on a real server"
week: 2026-11-02
also:
  - "Calling my coding agents from the car"
  - "Windows test machines my agents make and throw away"
  - "A map of all my open work"
thumbnail: "/assets/2026-11-02/hero.jpg"
excerpt: "Some free cloud credit that came with my Claude subscription was going to expire in the morning. It could only be used in Anthropic's cloud, and at work we can't give a hosted model access to anything private, so the job had to be something an agent could do with just what the web allows. It also had to run all night without me, because I wouldn't be around for any approvals. Omniscope, the analytics software I built at Visokio, has an open-source community library of custom views and blocks (add-on charts and data-processing steps). It's all public, code and documentation, so it fitted."
description: "I love building, fixing and improving things, at work and at home, and I can't get enough of it. This is what I made this week."
---

![Agents at work in the shed overnight]({{ "/assets/2026-11-02/hero.jpg" | relative_url }})

## 117 Omniscope custom views and blocks in one night, each tested on a real server

Some free cloud credit that came with my Claude subscription was going to expire in the morning. It could only be used in Anthropic's cloud, and at work we can't give a hosted model access to anything private, so the job had to be something an agent could do with just what the web allows. It also had to run all night without me, because I wouldn't be around for any approvals. Omniscope, the analytics software I built at [Visokio](https://visokio.com/), has an open-source community library of custom views and blocks (add-on charts and data-processing steps). It's all public, code and documentation, so it fitted.

On Wednesday evening I set two Claude Code sessions going, one on views and one on blocks. The main rule in the brief was that they work on their own all night, never stopping to ask, and get as much done as they could. If a session got stuck, it was to park, commit and move on. They also had to work on one view or block at a time, each to completion before the next. As I put it while we wrote the brief: _"so we don't end up with 15 unfinished things when it expires."_

Finished meant installed and run on a real Omniscope server, so I gave them a temporary sandbox they could use all night. The views needed a browser as well. Omniscope's API lets an agent edit a custom view but not render one. Unless it opens the view in a browser and uses it, it hasn't tested anything.

By the morning there were 43 custom views and 74 Python custom blocks, each with tests and a demo, and the credit was all used up. Both sessions went well.

The rest of the week went on reviews, first by more agents and then by me. Some blocks duplicated ones Omniscope already has. Plenty of the labels made no sense on the workflow canvas, though that was a trivial fix for an agent, so it was done there and then. Some of the icons were not good either. Most of the vendor ones had been redrawn, but less accurately, like a childish attempt to draw them, when all they needed was the colours changing in the originals. So that's what the agent did next, and they're way better now.

The following Monday they went public, with a new gallery site for the views and another for the blocks, where every view and block has its own page and most run live on sample data. Have a browse of the [custom views](https://visokio.github.io/omniscope-custom-views/) and the [custom blocks](https://visokio.github.io/omniscope-custom-blocks/).

![The custom views gallery]({{ "/assets/2026-11-02/gallery.png" | relative_url }})

_The custom views gallery. It shows 69: that night's 43 and the older ones._
{: .caption}

## Calling my coding agents from the car

I wanted to talk to my coding agents while I drive, hands-free. I'm really just calling my agent, the way I'd ring anyone from the car, so I built an Android app that behaves like a phone call. It's called **Natterjack**: press a button on the steering wheel, talk, and when you hang up, the podcast you were listening to carries on.

It's a very narrow channel, just audio and one or two buttons, so it has to feel intuitive, without my having to remember to press certain buttons in certain ways. In the car, though, two things went wrong that never did at my desk. After every hang-up the car sends its own play command, so the call kept reopening itself until the app learnt to ignore it. And some of the wheel's buttons only reach the phone as phone-call events, so the app had to listen for those too.

Then there was the transcriber, which kept hearing "Tell Claude" as "Help Law". Why can't a big hosted model understand what I'm saying, when a local Whisper model running on my lowly little Mac does it perfectly well? I had an agent replay 35 real clips recorded in the car through each speech model, and the best of them, given a short hint about the words I use, caught every "Tell Claude". That works, but hinting the words is just a workaround.

On Saturday I could say "Tell Claude" and what I said next went straight into a Claude Code session on one of my Macs. It's not fluid enough yet. Claude doesn't respond fast enough for a real-time conversation, and I don't want to be waiting a minute for even a little answer. So I ended the week on a different design, where instead of holding a conversation I record a message and send it to a session.

## Windows test machines my agents make and throw away

My coding agents run in a sandbox I built, which has to work on Windows as well as the Mac. A bug that only appeared on Windows (line endings breaking a checkout) meant pestering a colleague with a Windows machine to try each fix. It's impossible to debug remotely like that. Now an agent creates a Windows server in the cloud, sets it up, runs the tests, takes screenshots of the desktop and clicks through its dialogs, and then deletes the machine.

The first try was on Google Cloud, where WSL2 (the Linux layer the sandbox uses on Windows) wouldn't start, because Google's Windows machines don't offer the virtualisation WSL2 depends on. AWS officially supports it, so we went there. The first real session turned up a bunch of surprises (for one, the agent started from a bare Windows image when a base image had already been set up for it). But it was a success, and the sandbox's Windows tests themselves passed first time.

## A map of all my open work

I have a lot of threads and open branches, and ideas were coming in faster than I could track them (in October I [charted the pile of open sessions](https://visokio.com/2026/10/02/drinking-from-the-ai-firehose/) for the company blog). I wanted to talk through how they all interrelate, and what order to do them in. So I had my secretary agent (a Claude session I keep open for anything that has no session of its own) write every piece of open work down in one place, along with what each one depends on.

The document was very good. But it had a huge diagram which needs a big screen to see, and no way to drill into a connection and see the reason for it. I wanted something more interactive, so another agent turned it into an Omniscope report. My verdict on an early version:

> "So, while this is beautiful, the only thing it achieves is showing me how complicated this all is."

Lines overlapped, so you couldn't tell if a line was forking or was two lines. But fundamentally, you couldn't tell the sequence from it, and the sequence was what I was after.

I'd said at the start that I didn't want a fiddly 3D-molecules-style chart, the kind that's impossible to get an overview of. On the Sunday night I was asking for more or less that: a network to drag about, with tooltips explaining each link. A few rounds later it's a report I can zoom around; when I select a big project, everything connected to it is highlighted. It doesn't give me the sequence yet, but I'd come round to thinking that seeing the problem has to come before modelling the sequence.
