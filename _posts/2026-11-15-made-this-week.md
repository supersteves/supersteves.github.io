---
layout: post
title: "Made this week, 9-15 November 2026"
heading: "Made this week"
dates: "9-15 November 2026"
date: 2026-11-15 12:00:00 +0000
lead: "An agent that sits in on my meetings"
week: 2026-11-09
also:
  - "Wax, for changing Omniscope itself by chat"
  - "Natterjack now pairs with wallflower, so calls go both ways"
  - "A coding agent on a plane, with the wifi off"
thumbnail: "/assets/2026-11-09/hero.jpg"
excerpt: "I had a few days of meetings in person ahead, and I wanted a Claude Code session in the room with us, listening as we talked and looking things up when asked. So I built wallflower."
description: "Each week I build things I want, things my work needs, and fixes for things that annoy me, often in the evenings and at weekends. This is what came out of this one."
---

![A little robot with a flower in its buttonhole quietly taking notes at the edge of my café-table meeting]({{ "/assets/2026-11-09/hero.jpg" | relative_url }})

## An agent that sits in on my meetings

I had a few days of meetings in person ahead, and I wanted a Claude Code session in the room with us, listening as we talked and looking things up when asked. So I built **wallflower**.

It runs on my Mac, hears the room through the microphone (or a call on Zoom or a Slack huddle), works out who said what, and feeds a running transcript to an agent session I pick. It keeps track of the decisions and actions as they're made. As the name suggests, it stays quiet by default, though it can be told to answer when spoken to, or to join in aloud.

The session I pick is often the one I call my secretary: my go-to Claude session, with access to my repositories and notes, which I talk things through with.

Anyone in the meeting can ask it to look something up. Spoken requests never get it to change files, though, mine included: a change waits until I approve it at the keyboard. Without that rule, anyone in the room or on the call could talk it into editing files, and since the transcriber can't always tell which of us is speaking, it couldn't safely take spoken instructions from me alone either.

In its first real meeting, with a colleague, the audio fell more than a minute behind the conversation, and at one point the session recorded us testing it as if it were a decision we'd made. That afternoon I re-timed the capture and made the session quieter, and the next morning it sat in our daily standup, which turned up a few more things to fix.

## Wax, for changing Omniscope itself by chat

That first meeting was about letting people at [Visokio](https://visokio.com/) who don't write code try out a change to Omniscope, our data analytics software, for themselves. I started building it the next morning.

In **Wax**, a product person chats with a coding agent beside a running Omniscope, asks for a change and tries it. When it does what they wanted, they send the developers a link to the code changes. The name is from lost-wax casting, where a sculptor shapes a model in wax and a foundry casts it in bronze: the product person shapes the change, and the developers make the lasting version.

![A wax figure of a woman reading, beside the same figure cast in bronze]({{ "/assets/2026-11-09/wax-bronze-inset.jpg" | relative_url }})

Three sessions built it at once: one for the app, one for its server in the cloud, and one for the sandbox my agents run in. By lunchtime I couldn't tell which of their messages I still needed to read, so I made a rule that I talk only to the Wax session and the other two reach me through it. That evening Wax took its first task from start to finish.

I wrote about [how Wax came about](https://visokio.com/2026/11/21/the-feature-request-that-arrives-as-a-working-prototype/) on the company blog.

## Natterjack now pairs with wallflower, so calls go both ways

Last week I wrote about **Natterjack**, the Android app I built for talking to my coding agents from the car. My words went into a session, and that was as far as it went. This week I wanted a proper conversation on my phone and headset, with a session that talks back.

Since wallflower could already listen to me and speak for a session, I made Natterjack pair with it as the phone end, carrying my voice to the Mac and the session's voice back. That means I can take a session with me when I leave the desk, and by Saturday I could hold a conversation through it.

Each call now leaves a timeline, setting what I heard beside what the session, the Mac and the phone each logged. I asked for it on Sunday after a drive where Claude kept answering whenever I paused for thought, and at one point played two replies at once. I wanted the session to see everything that had happened, and to add logging wherever it couldn't tell.

With the timelines to work from, by the evening it waited for a real pause before speaking and dropped any reply to something I'd already moved on from. Saying "okay, let's hang up" also ends the call now.

## A coding agent on a plane, with the wifi off

On the flight out to those meetings I wanted to keep working with a coding agent on a model running on the laptop itself. In August the same set-up had left me looking at a blank screen for twenty minutes, and cost me most of a flight's work.

This time two settings were missing. One makes the local models show up in the agent's list of models. The other lets the agent, inside its sandbox, reach the model's server on the same laptop. I found both by hand in the air and added them to my notes for setting it up.

With them in place, the agent did real work on our code for about an hour, until running the model had flattened the laptop's battery. What I'd like next is one command that does it all before a flight.
