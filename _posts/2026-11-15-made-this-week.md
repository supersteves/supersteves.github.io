---
layout: post
title: "Made this week, 9-15 November 2026"
heading: "Made this week"
dates: "9-15 November 2026"
date: 2026-11-15 12:00:00 +0000
lead: "An agent that sits in on my meetings"
week: 2026-11-09
also:
  - "Wax lets you change Omniscope itself by chatting to it"
  - "I can now talk to Claude from my phone, and it talks back"
  - "Running a coding agent on a plane with no wifi"
thumbnail: "/assets/2026-11-09/hero.jpg"
excerpt: "With a few days of meetings in person ahead, one evening I wrote to my agent: \"Have Claude able to participate in ad-hoc meetings.\" The idea was a Claude Code session that listens to everyone in the room and understands who they are, and I wanted a working version in one shot. I called it wallflower."
description: "I love building, fixing and improving things, at work and at home, and I can't get enough of it. This is what I made this week."
---

![A little robot with a flower in its buttonhole quietly taking notes at the edge of my café-table meeting]({{ "/assets/2026-11-09/hero.jpg" | relative_url }})

## An agent that sits in on my meetings

With a few days of meetings in person ahead, one evening I wrote to my agent: _"Have Claude able to participate in ad-hoc meetings."_ The idea was a Claude Code session that listens to everyone in the room and understands who they are, and I wanted a working version in one shot. I called it **wallflower**.

It runs on my Mac, hears the room through the microphone (or a call on Zoom or a Slack huddle), works out who said what, and feeds a running transcript to a session I pick. Often that's my secretary, my go-to Claude session, with access to my repositories and notes. It keeps track of decisions and actions as they're made. It stays quiet by default, but it can be told to answer when spoken to, or to join in aloud.

Anyone in the meeting can ask it to look something up. But speech can't make it change files, because otherwise anyone in the room or on the call could talk it into editing them. That goes for my voice too, since the transcriber can't always tell which of us is speaking. So a change waits until I approve it at the keyboard. On its first test I told it aloud to build something, and it wouldn't.

In its first real meeting, with a colleague, the audio fell more than a minute behind the conversation, and at one point the session recorded us testing it as if it were a decision we'd made. That afternoon I re-timed the capture and made the session quieter.

The next morning it sat in our daily standup, which turned up a few more things to fix. It gave no feedback, so you had no idea if anything had been sent, or if Claude was going to speak. (It plays subtle pips now.) And I don't think people generally pause when they hand over, as the agent building wallflower had assumed. You get people cutting in all the time.

The standup after that turned up more, and I complained to the agent building it: _"I find it somewhat irritating I can only test this in a meeting with the team, and it never works, doesn't look good."_

## Wax lets you change Omniscope itself by chatting to it

One of the in-person meetings that week was about letting people at [Visokio](https://visokio.com/) who don't write code try out a change to Omniscope, our data analytics software, for themselves. I started building it myself the next morning.

In **Wax**, a product person chats with a coding agent beside a running Omniscope, asks for a change and tries it. When it does what they wanted, they send the developers a link to the code changes. The name is from lost-wax casting, where a sculptor shapes a model in wax and a foundry casts the lasting version in bronze.

![A wax figure of a woman reading, beside the same figure cast in bronze]({{ "/assets/2026-11-09/wax-bronze-inset.jpg" | relative_url }})

_Lost-wax casting: the wax model, and the bronze cast from it_
{: .caption}

Three sessions built it at once: one for the app, one for its server in the cloud, and one for the sandbox my agents run in. Before long I was lost. I didn't know whether one session's changes had been picked up by another, or whether I'd told it to read them. So I wrote in the Wax session: _"I think I should drive here."_ From then on the other two only talked to me via that one.

That evening Wax took its first task from start to finish. It worked, but nothing about the UX made sense. So I asked the agent building Wax to talk me through the buttons along the top of the page: what they mean, what the delay is when you press one, and what happens if you press one in the wrong situation. Its review came with a set of suggestions, and I replied:

> "I wonder how you were able to build something quite so terrible in terms of ux. Really I was expecting more."

Anyhow, now that it had actually thought about it, I was minded to go with all of its suggestions. I also asked whether we could simplify it and have it all happen automatically.

![Wax's start page: a box asking what you'd like to change, a Start button, and a choice of Claude, Codex or OpenCode as the agent]({{ "/assets/2026-11-09/wax-home.png" | relative_url }})

_Wax's start page as it is now: describe the change, pick an agent, press Start_
{: .caption}

The company blog has the fuller story of Wax: [The feature request that arrives as a working prototype](https://visokio.com/2026/11/21/the-feature-request-that-arrives-as-a-working-prototype/).

## I can now talk to Claude from my phone, and it talks back

**Natterjack**, the Android app I built for talking to my coding agents from the car ([I wrote about it last week]({{ '/2026/11/08/made-this-week/' | relative_url }})), only went one way: my words went into a session. I wanted to talk to a session directly and freely, without anything interrupting, just like when I'm recording a message. So on Saturday morning I asked for my phone and headset to become a relay to wallflower, with a session that talks back.

Wallflower could already listen to me and speak for a session, so Natterjack became its phone end, which means a session can come with me when I leave the desk. It works like a phone call: I call Claude, and I hang up. The first try at pairing was broken, but that same day I could hold a conversation through it.

On Sunday I had a big car session. Claude kept answering whenever I paused for thought, and at one point I had two voices playing at the same time. Afterwards I asked the session to make sure it had seen and listened to everything that happened, and to fix the logs, recordings and diagnostics if there weren't enough. What I really wanted to figure out was whether its timeline matched mine. So each call now leaves a timeline, setting what I heard beside what the session, the Mac and the phone each logged.

Later that day, with the timelines to work from, it waited for a real pause before speaking and dropped any reply to something I'd already moved on from. I was also hearing a high pip and a low pip with no idea which was which. It tells me in words now. Saying "okay, let's hang up" also ends the call.

## Running a coding agent on a plane with no wifi

On the flight out to those meetings I hoped to keep working with a coding agent on a model running on the laptop itself. In August the same set-up had left me looking at a blank screen for twenty minutes, and cost me most of a flight's work.

It still hangs on a blank screen for a few minutes at startup, trying to reach something with the wifi turned off. Two settings were missing as well. One makes the local models show up in the agent's list of models, and the other lets the agent, inside its sandbox, reach the model's server on the same laptop. I found both by hand in the air (_"I had to figure this out ... and a script would be better,"_ say my notes from the plane). Both are in my set-up instructions now.

After that the agent did real work on our code for about an hour, until running the model had flattened the laptop's battery.
