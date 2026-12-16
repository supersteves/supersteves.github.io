---
layout: post
title: "Made this week, 7-13 December 2026"
heading: "Made this week"
dates: "7-13 December 2026"
date: 2026-12-13 12:00:00 +0000
lead: "Workflow Ninja reported a block as connected when it wasn't"
week: 2026-12-07
also:
  - "An admin now chooses which outside sites a Custom App can load from"
  - "A video series where Omniscope replays an AI session without calling the model"
  - "Claude Code on my laptop, with Qwen4 in place of Claude"
thumbnail: "/assets/2026-12-07/hero.jpg"
excerpt: "Workflow Ninja is the AI assistant in Omniscope that builds a data workflow from what you ask for. It picks the blocks, sets their options and wires them together. Building a demo, an agent using its tools had wired a filter into the wrong input of an AI block. I'd seen on the canvas that the block wasn't connected, but nothing had said so."
description: "I love building, fixing and improving things, at work and at home, and I can't get enough of it. This is what I made this week."
linkedin: "https://www.linkedin.com/feed/update/urn:li:share:7538942101779025920/"
---

![A big propeller airliner crossing a navy night sky above moonlit clouds, every window dark but one, where I sit with a little silver robot on the tray table in front of me]({{ "/assets/2026-12-07/hero.jpg" | relative_url }})

## Workflow Ninja reported a block as connected when it wasn't

[Workflow Ninja](https://help.visokio.com/support/solutions/articles/42000118675-workflow-ninja) is the AI assistant in [Omniscope](https://visokio.com/) that builds a data workflow from what you ask for. It picks the blocks, sets their options and wires them together. Building a demo, an agent using its tools had wired a filter into the wrong input of an AI block. I'd seen on the canvas that the block wasn't connected, but nothing had said so.

When my agents dug in, a wiring that couldn't be made wasn't treated as a fault, and the call could still come back as a success. I asked whether any other tool calls reported success when they shouldn't. One answered "Applied" for options it hadn't stored. If the agent asks for an input to be connected, it either happens or it doesn't: _"There is no grey area."_ A call that fails should leave nothing half done.

Now each Workflow Ninja tool call succeeds, or changes nothing and says why (two rare cases are still on the list). In a batch, each call is all-or-nothing, and the batch stops at the first one that fails. The agent also had its own idea of a block's "default input", which the screen never shows you. It's now the first input, the one a person would pick.

The Ninjas also gave up too soon. A chat was running on one of our rigs, the GPU machines our agents use for open models, when the software serving the model ran out of memory and restarted. The chat failed within seconds. A rig can take up to 15 minutes to come back (a restart, or a new GPU). Omniscope gave up after three tries, which I thought _"a bit ridiculous"_. I didn't want a special case for our rigs, since a custom AI provider could be anything. Now it keeps retrying up to the conversation's own time limit, which an admin already sets. And the chat says it's retrying, rather than just looking slow.

## An admin now chooses which outside sites a Custom App can load from

Until this week, a Custom App could load nothing from outside Omniscope. Custom Apps are in our [canary build](https://visokio.com/omniscope/?b=2026-2-Staging/Canary2026-11-27): you describe an app to the App Ninja, and it builds a web page on your data, which you can publish like a report. Loading nothing is safe. But most web pages get their fonts, maps and charting libraries from elsewhere.

The obvious answer was the big public CDNs, the sites most web pages load libraries from, but they serve any package anyone has published. Allow one, and an App can run anyone's code. Instead an admin keeps a plain list of allowed sites. It starts empty, with nothing built in that can't be removed. Google Fonts and map tiles are suggested beside it.

For scripts, I'd rather the App kept its own copy. It's safer for the author to fetch a pinned copy than for the App to load whatever a CDN serves that day. Fetching one means our server going to an address a model chose, so the safeguards were designed before any of it was written.

Published Apps are meant for people who can only view them, so there's now an automated test that opens one as a real viewer-only user.

![The App Ninja's chat with a scripted test request to make an App's headline use the Google font Lobster from fonts.googleapis.com, and below it the App's headline, "Bond records", now in Lobster above the number 892]({{ "/assets/2026-12-07/app-ninja-font-inset.png" | relative_url }})

_An automated test of a development build asks the App Ninja for a Google font from an allowed site. Below is the App's headline afterwards. The App Ninja's own check of the page found no blocked requests._
{: .caption}

## A video series where Omniscope replays an AI session without calling the model

I've been turning one of our calls at [Visokio](https://visokio.com/) into a short video series, **Fireside at Visokio**, with synthetic voices (mine's a clone, made with my recorded consent) saying lines from the call. Two episodes are finished. They aren't out yet, so this is about how it's made.

The screen is the real Omniscope, doing what the AI did on the call. But it doesn't call the model again. My agents built a small stand-in that plays the model's part: Omniscope talks to it like any AI provider, and it answers each request with the recorded reply, at the recorded pace (even the timeout on the call, and the retry). Omniscope runs the real steps and shows the real thinking, and nothing's billed. Every request matched, and the app the model wrote came out byte for byte the same.

Making a demo video of our canary build, my agents and I had spent a full day on rules for speech over a screen. They follow how people perceive it. The eye takes a second or two to find something on a new screen, so the camera lands before the voice names it. And a click comes a couple of words into the sentence describing it, once the verb has landed. A tool checks each video against the rules, in numbers, before anyone watches it.

The episodes' first cut ignored all of it, because the rules were filed under feature demos. On Friday I wrote to my agent: _"Skills is how we learn."_ Now they cover any video my agents make. Then I saw jerky scrolling nine seconds into the first episode. The app had been scrolled one notch a frame, and nearly half the frames stalled or half-stepped. Each frame of a scroll now has to move about as far as its neighbours, and the check fails a scroll with two hitches a second.

## Claude Code on my laptop, with Qwen4 in place of Claude

[Last week I wrote]({{ '/2026/12/06/made-this-week/' | relative_url }}) that Qwen4, an open model squeezed to fit, might give me a coding agent on my MacBook Pro with no internet. By Thursday I _"really, really"_ wanted to try it. It ran on Saturday. Cut down to 3 bits a weight, it takes about 17 GB of the laptop's 32 and writes 53 to 57 tokens a second, even 64,000 tokens into a conversation.

By Saturday lunchtime I'd also used 97% of my Claude subscription for the week. Early on Sunday I found Qwen4 could stand in for Claude inside Claude Code, the tool my coding agents work in. At first some requests failed. Claude Code hands the model a few tools and lets it search for the rest, and each search comes back as a pointer Qwen4 can't read. With tool search off, it ran.

Then I gave it a real job: several unfinished pieces of work to merge into our test build, _"a bit of a mess, and complex"_. The Qwen4 session proposed an order. Claude turned it into a step-by-step guide, and OpenCode (the open-source coding agent I run on our own models) followed it, on Qwen4 too. By the next Monday it was still going, about two days in, and it had needed steering from me and Claude to get it right. So we can't do everything on our own models yet. With tool search off, every tool's description also goes into every request. Through Claude Code, a one-line reply took about 36 seconds: far too long to talk to it by voice.

## Also on the go

- **The rules every Ninja follows**: on a call from my phone I set down the principles for all our product's agents, and had them written up. The first is that an agent sees the product the way you do, in the words on the screen. Another is that a result tells the truth (the wiring story above).
- **Sharing one server fairly between AI agents** was a design and a simulation [last time]({{ '/2026/12/06/made-this-week/' | relative_url }}). Now it's built into a development version of Omniscope, ported from the simulation, and has had its first test on a real server.
- **Feedback from inside Omniscope**: a Feedback button in the toolbars, and a tool for its AI agents to send feedback too, as people already can in **Wax** ([my app for changing Omniscope by chat](https://visokio.com/2026/11/21/the-feature-request-that-arrives-as-a-working-prototype/)). Before my sessions read an entry, a model with no tools rewrites it, so nothing a sender writes can instruct an agent. Built, but not switched on yet.
- **Our GPU rigs**: the Qwen4 trial rig is now the default. I called it Deft, since next to Nimble, Steady and Large it's _"both nimble and steady, and it's fast and clever, but not as big as Large"_. When the software serving a rig's model crashes, the rig now holds the requests and tells callers when to try again.
- **Keys stay on my Mac**: my coding agents run in sandboxes. One that needs Google's Gemini (the voices above) reaches it through a gate on the Mac, which adds the key on the way out, so no sandbox ever holds it.
- **Freddie**, our internal knowledge assistant: his tools should bend over backwards for what an agent naturally reaches for, but reject what makes no sense rather than ignore it. An argument a tool doesn't take is now refused. When a sync of his sources fails, he tells the team.
- **wallflower**, my app for talking to my coding agents by voice, now rides out a slow connection, and stops when I say "Claude" over it.
