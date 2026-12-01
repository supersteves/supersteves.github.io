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
excerpt: "Some free cloud credit that came with my Claude subscription was due to expire the next morning. It could only be used in Anthropic's cloud, and we don't let the big hosted AI models see our own source code, so I needed something worth building from public knowledge and public repositories alone. Omniscope's open-source community library of custom views and blocks (add-on charts and data-processing steps) was a good fit."
description: "Each week I build things I want, things my work needs, and fixes for things that annoy me, often in the evenings and at weekends. This is what came out of this one."
---

![Agents at work in the shed overnight]({{ "/assets/2026-11-02/hero.jpg" | relative_url }})

## 117 Omniscope custom views and blocks in one night, each tested on a real server

Some free cloud credit that came with my Claude subscription was due to expire the next morning. It could only be used in Anthropic's cloud, and we don't let the big hosted AI models see our own source code, so I needed something worth building from public knowledge and public repositories alone. Omniscope's open-source community library of custom views and blocks (add-on charts and data-processing steps) was a good fit.

On Wednesday evening, a little before eight, I set two Claude Code sessions going, one on views and one on blocks, with rules that let them work through the night with nobody watching. The most important rule was that before calling anything finished, they had to install and run it on a real Omniscope server, and open and use every view in a browser. Another was to finish each view or block completely before starting the next, _"so we don't end up with 15 unfinished things when it expires"_, as I put it to the agent helping me write the rules.

By the morning there were 43 custom views and 74 Python custom blocks, each with tests and a demo. _"Both sessions went well,"_ I wrote at twenty to nine, _"and the usage was exhausted."_

The rest of the week went on reviews, first by more agents and then by me. They found some blocks that duplicated ones Omniscope already has, and plenty of labels that made no sense on the workflow canvas. What survived went public the following Monday, along with a new gallery site for the views and another for the blocks, where every view and block has its own page and most run live on sample data. Have a browse of the [custom views](https://visokio.github.io/omniscope-custom-views/) and the [custom blocks](https://visokio.github.io/omniscope-custom-blocks/).

![The custom views gallery]({{ "/assets/2026-11-02/gallery.png" | relative_url }})

_The custom views gallery_
{: .caption}

## Calling my coding agents from the car

I wanted to talk to my coding agents while driving, hands-free, the way I'd call anyone from the car. So I built an Android app for it, called **Natterjack**. Press a button on the steering wheel, talk, and when you hang up it hands back to the podcast.

In the car, two things went wrong that never did at my desk. After every hang-up the car sends its own play command, so the call kept reopening itself until the app learnt to ignore it. And some of the wheel's buttons only reach the phone as phone-call events, so the app had to listen for those too.

The transcriber kept hearing "Tell Claude" as "Help Law", so I had an agent replay 35 real clips recorded in the car through each speech model. The best of them, given a short hint about the words I use, caught every "Tell Claude". By Saturday I could say "Tell Claude..." and my words went straight into a Claude Code session on one of my Macs.

## Windows test machines my agents make and throw away

My coding agents run in a sandbox I built, which has to work on Windows as well as the Mac. A bug that only appeared on Windows (line endings breaking a checkout) meant waiting for someone with a Windows machine to try the fix. Now an agent creates a Windows server in the cloud, sets it up, runs the tests, takes screenshots of the desktop and clicks through its dialogs, and then deletes the machine.

The first try was on Google Cloud, where WSL2 (the Linux layer the sandbox uses on Windows) wouldn't start, because Google's Windows machines don't offer the virtualisation WSL2 depends on. On AWS it worked, and the sandbox's Windows tests passed first time.

## A map of all my open work

Ideas were arriving faster than I could track them, let alone do them. So I had my secretary agent (a Claude session I keep open for anything that has no session of its own) write every piece of open work down in one place: what it is, where it stands, who does it, what it waits on and what it unlocks. Another agent turned that into an interactive Omniscope report. Of an early version, I told my secretary agent:

> "So, while this is beautiful, the only thing it achieves is showing me how complicated this all is."

A few rounds later it's a report I can zoom around; when I select a big project, everything connected to it is highlighted.
