---
layout: post
title: "Made this week, 14-20 December 2026"
heading: "Made this week"
dates: "14-20 December 2026"
date: 2026-12-20 12:00:00 +0000
lead: "My Mac can put a conversation down and pick it up again"
week: 2026-12-14
also:
  - "Claude Opus went through everything our agents read about Omniscope"
  - "What a workflow shows you while it's still running"
  - "I said \"hi\", it worked, and I went to bed"
  - "Behind two things I've already published"
thumbnail: "/assets/2026-12-14/hero.jpg"
excerpt: "Qwen4 is an open AI model, and I run it on my own MacBook Pro, with no cloud involved. My coding agents share it. One does the work, it sends smaller jobs to others, and another looks in to check it's on track, so there are often two or three long conversations going, all wanting the same model."
description: "I love building, fixing and improving things, at work and at home, and I can't get enough of it. This is what I made this week."
linkedin: "https://www.linkedin.com/feed/update/urn:li:share:7541520239403020289/"
---

![A theatre cloakroom with its shelves packed to the ceiling with speech bubbles tied up in string. I stand behind the counter, taking a big bundle from a little silver robot on tiptoe. Two more robots queue with theirs, and one walks off with its bundle back]({{ "/assets/2026-12-14/hero.jpg" | relative_url }})

## My Mac can put a conversation down and pick it up again

Qwen4 is an open AI model, and I run it on my own MacBook Pro, with no cloud involved. My coding agents share it. One does the work, it sends smaller jobs to others, and another looks in to check it's on track, so there are often two or three long conversations going, all wanting the same model.

A model has to read the whole conversation before it can add to it. As it reads, it builds up a kind of working memory, and as long as that's kept, carrying on is quick. But there isn't much room, so when a new conversation didn't fit, an old one was thrown out, and the next time its agent spoke, the model read it all again from the first word. For one of 115,000 tokens, about as long as a novel, that took 259 seconds. In its first few days of real use the Mac worked for 14.5 hours, and it spent 2.4 of them re-reading what it had just thrown away.

The first thing we tried was simply fitting more in. If you store that working memory less precisely, about half as much again fits, and in my agent's tests it wrote just as fast and still found what it was asked for. But a big job with a few helpers could still overflow it.

The obvious place to put the rest is the disk. By chance, the people behind [llama.cpp](https://github.com/ggml-org/llama.cpp), the software that runs the model, had added a way to do that automatically the day before. It didn't suit my Mac, because it keeps a copy in ordinary memory first and writes that to disk. One long conversation is about 3 GB, and I haven't got that to spare. So my agents built our own, which writes it straight to disk and reads it straight back.

![Bar chart, to scale. Coming back to a 115,000-token conversation on my Mac, after others have pushed it out of memory. Before, read again from the start: 259 seconds. Now, loaded back from disk: 2 to 4 seconds]({{ "/assets/2026-12-14/conversation-from-disk.png" | relative_url }})

That novel-length conversation now loads in under a second, and its whole turn takes two to four. Running two conversations at once, without one ever picking up the other's memory, took four rounds of review by fresh agents. On Saturday, its first long job brought conversations back 91 times without an error, typically in about a second.

We have a rule that the GPU machines we rent never write a conversation to disk, and my agent had assumed my Mac should follow it. I said that was _"fundamentally wrong"_: only the rented machines need it. The exception is Freddie, the knowledge assistant we use at [Visokio](https://visokio.com/), whose conversations are never saved. My agent had also capped it at 20 GB, and I asked: _"Why have a 20gb limit if the disk has 500gb free (it doesn't, btw)?"_ Now it uses what's there, leaves 10 GB free for everything else, and deletes anything not touched for six hours.

## Claude Opus went through everything our agents read about Omniscope

[Workflow Ninja](https://help.visokio.com/support/solutions/articles/42000118675-workflow-ninja) is the AI assistant that builds workflows in [Omniscope](https://visokio.com/), our analytics software. It works from short descriptions of each block (a step in the workflow) and of every option in it, and so does any outside agent you connect. There are nearly 3,700 of them, and on Thursday Claude Opus went through the lot, with our manual beside it for the blocks that have a page.

A smaller model had written most of them, and it hadn't been given the manual. When a few turned out not to match it, my agent's plan was to have the small model try again and Opus judge the result. I asked: _"Why wouldn't we just have Opus decide everything, since it's got to look at it anyway?"_

Opus was told to keep what was there unless it had something better, and it left 84% alone. The most useful changes were to about 20 options, where the text had it backwards about what you get if you leave the option unset. It also found a tooltip in Omniscope with the wrong default, which we've fixed.

I used to be reluctant to pay for something like this when I could do it on my Claude subscription. Now it's the other way round, because the subscription comes with [\$200 a month of API credit](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans), which I can't spend on normal use of Claude Code, so I spend it on jobs like this and save the subscription. It goes a long way on text: Opus going through the lot took about \$10 of it.

But Opus got things wrong too. In two places it told agents to use a value that the option doesn't accept, which we caught by checking each one against the list Omniscope really takes. The new descriptions are built, and will come in a later canary (our test build).

There's one correction to [last week's post]({{ '/2026/12/13/made-this-week/' | relative_url }}), where I said an agent that doesn't name an input now gets the first one: blocks with no obvious first choice, like a join, now make it choose.

## What a workflow shows you while it's still running

We've been making it possible to keep building a workflow while part of it runs, so you can add the next step under a slow one that's still going. Leaving the run alone was only half of it. We also had to decide what the blocks show in the meantime.

You could leave yesterday's results on screen until today's arrive, but then you're looking at two different days and nothing says so. So once a run starts, the blocks in it and below it never go back to old data. Each shows its own new rows as they come in, and the ones below show a preview, marked as one. A report is one exception: it keeps its last full results until the new ones are ready.

An agent may be working on the same project as you. If you change something the run depends on, Omniscope asks, because you might mean it. An agent is refused, and has to wait or work on something else. It's in our [canary build](https://visokio.com/omniscope/?b=2026-2-Staging/Canary2026-11-27) to try. On Wednesday I called it finished, subject to people reviewing it. (In that build, saving the schedule still stops a run. That's fixed for the next one.)

## I said "hi", it worked, and I went to bed

Some of our code is never shown to a cloud AI. When Claude is merging big pieces of work and they clash in that code, it asks OpenCode, another coding agent, which uses Qwen4 on my Mac. It's a good job for the night, or it should be. On Sunday morning I wrote to my agent:

> "Then I asked claude to orchestrate and went to bed. It failed. Nothing happened."

![Sunrise at a workshop door. I stand there in striped pyjama bottoms and slippers with a mug of tea, staring at five little silver robots sitting in a row on a bench with their hands in their laps, beside a tall stack of untouched crates and a machine that's switched off]({{ "/assets/2026-12-14/night-shift.jpg" | relative_url }})

I'd even said "hi" to the model first, and it had answered. But Claude hadn't said which model it wanted, so the job went to OpenCode's usual one, on a rented machine that was switched off for the night. It kept trying for 25 minutes, and then left me a note.

By breakfast, more or less, Claude could see which models are up before it hands anything over, and pick one. Later that Sunday it sent over eight merging jobs in 12 hours, and each was picked up within 90 seconds.

## Behind two things I've already published

**[Back to the Future]({{ '/2026/12/17/back-to-the-future/' | relative_url }})** compares when I built my tools with when Anthropic released theirs, so the dates have to be right, and my memory wasn't much help. I'd guessed that I started our sandboxes in the spring. The first commit we found was from 2 March, and then an older repository put it at 30 January. My agents had one company's launch in June, but its own page said January.

**[The Christmas game](https://visokio.com/2026/12/18/ai-agents-game-as-data-omniscope/)** has a video, narrated by a clone of my voice. In an early cut it read the title very slowly: _"Like I'm not sure what I'm saying."_ I could also hear the faint noise of a room behind each line, and then nothing at all between them, so it sounded like a set of cuts. My agents took the room noise from the pauses in the voice itself and ran it under the gaps, and now there's a check that measures it for every video.

## Also on the go

- **Custom Apps** are becoming just Apps, in the version we're working on. If two people open the same App, the first to change something gets to edit, and the other can see who has it.
- **Feedback in Omniscope** is moving out of the main toolbar, to a single "Feedback..." item in the three-dots menu and an icon in the Ninjas' chats. That's not switched on yet.
- **wallflower**, my app for talking to my coding agents: on Sunday we built a way for Claude to decide, if I carry on talking while its reply is waiting to play, whether that reply still stands.
- **Our GPU rigs** have [a public page](https://visokio.github.io/rigs-site/), on how we run open models on rented machines and on a Mac.
