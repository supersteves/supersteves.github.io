---
layout: post
standalone: true
title: "Back to the Future"
heading: "Back to the Future"
dates: "17 December 2026"
date: 2026-12-17 12:00:00 +0000
lead: "Back to the Future"
standfirst: "I build the tools I need for working with AI agents, and use them every day. A few weeks or months later, Anthropic often releases its own."
description: "Want to know what's next in Claude Code? Check my shed. I build the tools I need for working with AI agents, and use them every day. A few weeks or months later, Anthropic often releases its own."
subtitle: "Want to know what's next in Claude Code? Check my shed."
thumbnail: "/assets/2026-12-17-back-to-the-future/hero.jpg"
excerpt: "I build the tools I need for working with AI agents, and use them every day. A few weeks or months later, Anthropic often releases its own."
linkedin: "https://www.linkedin.com/feed/update/urn:li:share:7539367943135191040/"
---

![A mid-century travel-poster cartoon split down the middle by a wiggly line. Under a banner saying "Today", in a lamplit garden workshop, I am building a pair of eccentric headphones, with a helicopter rotor on top, laser beams shooting from the ear cups and tools dangling off them, while a little silver robot holds the lamp. Under a banner saying "In three months", a big blue factory bearing Claude's starburst sends rows of identical plain headphones along a conveyor into boxes.]({{ "/assets/2026-12-17-back-to-the-future/hero.jpg" | relative_url }})

First thing on Tuesday 15 December, I read that Anthropic had released [voice conversations in Claude Code](https://claude.com/changelog/voice-conversations-in-claude-code), so you can talk to its coding agent out loud and it talks back. I'd been doing that for a month with **wallflower**, a tool I built so I can [call up one of my Claude Code sessions]({{ '/2026/11/15/made-this-week/' | relative_url }}) (each is the agent at work on one job) and talk to it.

So later that day, on a call with a colleague, I said: _"I'll develop something and I'll be using it, and then three months later, Claude will release it."_ Not because Anthropic is watching what I'm doing. As I said on the same call, they're _"doing the same thing as me, essentially."_

It isn't the first time. This year I've built the tools I feel I need for my work with Claude, the ones Anthropic and the others aren't giving me, or my own take on theirs where the experience is missing something. Some of them are how my agents and I work on Omniscope, the analytics software I built at [Visokio](https://visokio.com). Several times, Anthropic has released something close soon after.

## What the dates say

<picture><source media="(max-width: 700px)" srcset="{{ '/assets/2026-12-17-back-to-the-future/timeline-phone.png' | relative_url }}"><img src="{{ '/assets/2026-12-17-back-to-the-future/timeline-wide.png' | relative_url }}" alt="A dumbbell chart, one row for each thing I built and the closest thing Claude released, an orange dot for when mine first worked and a navy dot for when Claude released the closest thing, joined by a line. An AI that joins my video calls: 24 April, and 12 November. Coding sessions passing each other work: 17 June, and 7 August. An AI that listens to my meetings: mine on 11 November, Claude's on 12 November. Talking to Claude Code out loud: 14 November, and 15 December." width="700" height="314"></picture>

My dates are the day something first worked for me. Theirs are release dates, and presumably they started long before. So "three months" was a guess on the call: the gaps run from a day to six and a half months.

- **An AI that joins my video calls.** In April I had an agent join Zoom calls as a bot, which proved the idea. Wallflower does it now. When I join a call it starts by itself, and Claude hears the meeting. I set how much Claude joins in: only listening, answering when someone talks to it, chipping in, or as a full member. The others on the call can talk to Claude too. Claude Meetings, released in November, joins a Google Meet call as a participant of its own. Wallflower goes through my own microphone and speakers instead, like another person at my computer, so it works with Zoom, Meet, Teams or anything else.
- **Coding sessions passing each other work.** I run several Claude Code sessions at once, and in June mine started leaving jobs for each other in a shared folder, a mailbox of sorts. In August Claude Code's sessions could [message each other](https://code.claude.com/docs/en/whats-new/2026-w32), seven weeks later. Mine now also pass work to and from Codex and OpenCode, two other coding agents, and between my Macs.
- **An AI that listens to my meetings.** On 10 November I asked my agent to teach wallflower to keep one of my Claude Code sessions up to date with who said what in my meetings. Anthropic announced Claude Meetings that day. Wallflower [sat in its first meeting]({{ '/2026/11/15/made-this-week/' | relative_url }}) the next day, and Claude Meetings came out [in beta](https://claude.com/changelog/claude-meetings-beta) the day after. (I say at the start that an AI is listening.)
- **Talking to Claude Code out loud.** Mine, through wallflower, worked on 14 November, and Claude Code's voice conversations came four and a half weeks later. It's a tricky problem, because Claude Code wasn't built for talking in real time, and it took a lot of work to make it answer quickly and well. For example, if I interrupt it mid-sentence, it has to know I didn't hear the rest. Otherwise it assumes I heard everything.

Two more of mine have only cousins at Anthropic. In March I built **Freddie**, our assistant for the company's knowledge, and in June Anthropic released Claude Tag, which puts Claude in Slack. They're for different things. And in September I tried a job board where my agents picked up work, and decided that a person should approve the agents' changes by area of the code rather than one by one. I parked it. In November Anthropic released Claude Approvals, to approve pull requests against a policy the team writes in the repository.

## Sandboxes arrived everywhere at once

I was a bit late to the game, and only started using Claude Code in January. One of the first things I hit was how often it stopped to ask me to approve something, and it slowed me down a lot. I wanted my agents to work uninterrupted, never asking. Claude Code's auto mode, where a model approves actions instead of me, has got better since, but it still stops. To work without asking, an agent has to be properly isolated, so on 30 January I started building sandboxes we call jails. An agent in one can do what it likes in its workspace, and the worst it can damage is that workspace, which version control protects.

[Docker's sandboxes](https://www.docker.com/blog/docker-sandboxes-run-claude-code-and-other-coding-agents-unsupervised-but-safely/), which run Claude Code and other coding agents without anyone approving each step, launched the same day as the first commit on my jails (after a preview the November before). [Vercel's sandbox](https://vercel.com/blog/vercel-sandbox-is-now-generally-available) became generally available that day too, and NVIDIA showed its own, OpenShell, in March. I didn't know about Docker's when I built mine, and it wouldn't have handled the code of ours that no cloud AI may see anyway.

Mine have grown a lot on top of that isolation, from living in them every day:

- The heart of Omniscope, which we call sealed, is [never sent to a cloud AI model](https://visokio.com/2026/11/21/the-feature-request-that-arrives-as-a-working-prototype/), but agents can still work on the whole product, with models we run ourselves handling that part.
- Our team's shared skills (written instructions for agents, for jobs they do again and again) are pulled in as each session starts, and what it learnt is offered back as it ends.
- The agent's instructions file (CLAUDE.md for Claude Code, AGENTS.md for the others) is put together at launch, for that tool and that project.
- Each project has its own settings for which folders the agent can see and which tools it gets.
- They're cut off from the internet except for sites we've approved, and a web research tool still works through that.
- Passwords and API keys never enter the jail at all.
- One jail works for Claude, Codex and OpenCode.

## Why I keep building my own

Nobody's building software now that isn't working with AI, and the tools for working with it are what Anthropic and I both build. But I don't think theirs are there yet. To get these tools right you need the passion and the time, and a human using them, trying again and again. I'm not saying what I build is an amazing product, but:

> "There's no substitute for the degree of attention that I am giving."

Wallflower is the clearest case. I wanted an audio interface, nothing but talking and listening, which I call AX, a bit like UX. I had the film _Her_ in mind, where Joaquin Phoenix walks around talking to his AI. Not the girlfriend part; just how fluid it is to talk. It started with wanting to pause and rewind a podcast by voice while I work. Then it became a line to a Claude Code session with the same kind of control. Every wallflower setting is a tool Claude can change when I ask, down to "put me through to another session". Away from the desk, I [call my agent]({{ '/2026/11/08/made-this-week/' | relative_url }}) on it like a phone call, and hang up when we're done.

When I talk to Claude about wallflower at the weekend, I'm using wallflower intensively and giving feedback in a really rapid cycle. I use it walking around the house and doing DIY, and it has settings only someone in those places would think of. I tell it whether it's quiet, noisy or there are people around me, and it listens accordingly. It stops talking when I speak, but background noise doesn't cut it off. When I'm reading a big document I can dictate at length, but if I hit something and think "what the hell is this?", I want to know straight away. _"I don't want to have to do a whole big dictation, then come back to the answer 15 minutes later."_ So there's a dictation mode I turn on and off.

It has a different voice for each project, so I know who's talking. It turns my speech into text with Grok's speech model, or with Parakeet, a free one. Antonio, a colleague, wanted to speed the voices up. I don't want that myself, but each person wants their own thing, and when you build it yourself you can have it. I suggested he use a USB twiddly knob.

Building it myself also means I'm not tied to one model. One weekend I ran out of my Claude subscription, and used the last of it to connect Claude Code to Qwen4, an open model. For models we run ourselves OpenCode is the better coding agent, with the way we've set it up and our own extensions to it. But I wanted to talk to my agent, and I haven't built the bridge from wallflower to OpenCode yet. It was amazing how much of my setup just dropped in and worked. It was slow on my local rig, my MacBook Pro, so I connected Claude Code to the same model running on our cloud rigs, the rented GPU machines we run open models on.

In November I added a feedback button to Wax, our app for changing Omniscope by chatting to it. As soon as I had it, I found myself using it on both sides: as a user sending feedback, and as the developer acting on it. One afternoon I sent Wax 39 items, and the agent looking after it worked through them the same day. I wrote a skill describing how it works, so any agent can add it to an app. Its key principle is frictionless feedback, for the people sending it and for the agents and developers picking it up. Eleven days after I added it, it was our standard for every app and tool we build, and Omniscope is [getting one]({{ '/2026/12/13/made-this-week/' | relative_url }}) too.

## What's next

Next, I want wallflower to talk to other agents than Claude Code: OpenCode on models we run ourselves, and Codex. And I'm thinking of turning the mailbox my sessions use across my Macs into a channel for the whole team.

Maybe you'll see both in Claude Code in three months' time.
