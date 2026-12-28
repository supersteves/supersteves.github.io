---
layout: post
title: "Made this week, 21-27 December 2026"
heading: "Made this week"
dates: "21-27 December 2026"
date: 2026-12-27 12:00:00 +0000
lead: "Four times the Claude, and virtually none of my attention"
week: 2026-12-21
also:
  - "160 more reports to check a small drop in marks"
  - "Two features that work, but not together"
  - "My assistant was stuck in a queue behind my coding agents"
thumbnail: "/assets/2026-12-21/hero.jpg"
excerpt: "Normally it's Claude that runs out before I do. Over Christmas it was the other way round."
description: "I love building, fixing and improving things, at work and at home, and I can't get enough of it. This is what I made this week."
linkedin: "https://www.linkedin.com/feed/update/urn:li:share:7543323367995527168/"
---

![A giant red funnel on a snowy hill, heaped far too high with Christmas presents that little silver robots keep carrying up ladders. Unopened ones pile up under its tiny spout. I kneel with my back to it all, putting a red mohican on a snowman to match mine, and haven't noticed the robot holding out a present]({{ "/assets/2026-12-21/hero.jpg" | relative_url }})

## Four times the Claude, and virtually none of my attention

Normally it's Claude that runs out before I do. Over Christmas it was the other way round.

Anthropic had [doubled the usage on its paid plans](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion) until 3 January. There was also a free reset, which puts your week's usage back to zero, but I had to use it by early Christmas Day. And I'm on Claude's Ultra plan, which is a very generous allowance to begin with. So on the Tuesday morning I asked Claude how to get the most out of both. (Yes, I was asking Claude how best to milk Claude.)

> "In the last few weeks I've been short on subscription, and longer on time and attention, and have started things then paused them and left them sitting there. Now I'm off work on the holidays, and the stark opposite exists."

Claude told me not to press reset yet. My week ended that night, and a reset doesn't change when the week ends, so I'd only have had until then to use it. Instead, it gave me three deadlines, each with an allowance to use up by then:

1. **By 9pm on Tuesday 22nd** (13 hours): what was left of my week, about 60% of a normal one.
2. **By early Christmas Day** (2½ days): a new week, doubled, so worth 2 normal ones. Then press reset.
3. **By 9pm on Tuesday 29th** (4½ days): the same week all over again, for another 2.

![A chart of how much Claude I used from Tuesday 22 to Sunday 27 December, in normal weeks' worth. The first stretch reaches 0.6x on Tuesday. The second climbs from nothing to 2x by Thursday morning, when I press reset. The third climbs more slowly, to about 1.6x by Sunday night]({{ "/assets/2026-12-21/usage-chart.png" | relative_url }})

How it went, numbered to match the deadlines. I'd used up the second lot a day early, so I pressed reset on Thursday morning.

Anything I hadn't used by each deadline was lost for good. But this was Christmas, and I wanted to spend it with my family. I could only spare a few minutes at a time for Claude. So I put the Claude I'd been asking in charge of all my other agents: _"I'll pick it up and drop it, and pick it up and drop it as the next couple of days go on. You can be the guy that organises everything."_

It wrote a plan for them to follow and kept an eye on how much of the allowance was left, and they went to it when they ran out of work. Over the whole week I spent a small fraction of my usual hours at my Macs.

All of my projects got a share: the big features in Omniscope (the analytics software we make at Visokio), [wallflower]({{ '/2026/11/15/made-this-week/' | relative_url }}) (my app for talking to my agents), our setup for coding with open models, and the GPU servers we run them on. And so did jobs there isn't usually the allowance for, like having agents check every one of our help articles against the code and documentation.

My Mac couldn't keep up. By Tuesday lunchtime there were so many agents building and testing on it that I gave up on using wallflower: it runs on the same Mac, and my calls kept breaking up and dropping. So now there's one queue for builds and tests, and while an agent waits its turn, it does the reading, designing and reviewing.

I couldn't keep up, either. Dealing with what Ultra turns out is a lot of work even in a normal week. Four times that was a tsunami, and it was all heading for me. By Wednesday lunchtime I was worried:

> "I'm going to end up with a whole bunch of branches and tons of work for me, and also for me not to really understand what's been done and what's where."

So each project now keeps a page for me, with what's been built, what the agent assumed and what it needs from me. I tick a box when I've read a section, or type a comment under it, and the agent picks that up.

I'd also changed what they were allowed to do without me. If they could guess my answer, and it could be undone, they went ahead and wrote it down as an assumed yes. But nothing could go into the main version of our software until I'd actually said yes.

By Sunday night I had eleven projects going, with an agent running each and helpers of its own. Between them they'd made about 3,500 commits in 23 repos, and seven big features in Omniscope had moved forward at once.

I still sent messages every day, Christmas Day included, and talked to my agents by phone (using wallflower, once the Mac had calmed down). A lot of what's finished is now waiting for my yes. And by Boxing Day I was rationing Claude again, to make the last of it stretch to Tuesday.

## 160 more reports to check a small drop in marks

**Report Ninja** is the AI assistant that builds reports in [Omniscope](https://visokio.com/), the analytics software we make at [Visokio](https://visokio.com/). There's an early preview of a new one in our canary (our test build). It works through a set of tools, and outside agents like Claude can use the same ones. We'd just renamed them all to follow one pattern. Inside a report, the tool that reads it is `get`; from the project it's `report_get`; from a folder of projects it's `project_report_get`. An agent that knows one can guess the others.

It's tidier, but are the reports any worse for it? My agent had Claude build 40 with the old names and 40 with the new, from the sort of request a customer might send, and other agents marked them without knowing which was which. The new names scored slightly lower, 7.6 out of 10 against 7.9. My agent told me it was just noise. So on Christmas Day I challenged it:

> "Are you sure it's just noise? If it is just noise, can you prove it?"

It said no, it couldn't. The old names had swung by twice that much between two rounds, with nothing changed, so it looked like noise. But more of the reports with the new names needed a fix. That was harder to explain. So before making any more, it wrote down how big a drop would be too much: 0.4 of a mark. Then it had another 160 made.

Counting the first 80 as well, the old names averaged 7.67 and the new ones 7.63. That's nowhere near a 0.4 drop, and the new names needed no more fixing than the old ones, so they stay. The test can't rule out a very small loss.

It's easy to be hand-wavy about a bad number. "It's probably noise" sounds like an answer, but all it means is that it hasn't been checked. Agents do this a lot, more than people do, and about anything. Opus is no exception.

Nobody would have asked a person to make and mark 160 reports to settle an argument about names. With agents, it's cheap enough to just ask: can you prove it? A lot of things we used to decide on a hunch, we can now test.

![The top of a report page, with two bar charts comparing January to November 2026 with the same months of 2025: revenue by region, and the change in each region. West is up 13.4%, and North is the only one down, by 3.5%]({{ "/assets/2026-12-21/report-regions-top.png" | relative_url }})

The top of a report from an earlier test, on made-up data.

The new Report Ninja isn't finished, and it's normal for some things to get worse while you're developing something new. We put it against the one it replaces, with 24 reports each, both using the same small, cheap model, and marked blind again. It scored 7.9 against 7.3, which is good evidence that it's no worse but only just enough to say it's better. But it took 20 seconds on average, where the old one took under five. It also seemed weaker at the very first dashboard (there were only six of those each, so that may be chance), so we've been working on that.

## Two features that work, but not together

With four times my usual Claude over Christmas, we had several big features in Omniscope on the go at once, each on its own branch, and four or five of them overlap. One is changing how we present tools to agents right across the app. We've also been adding budgetary controls over what AI costs. And another is building Apps, which has tools of its own, so it has to fit in with both.

Each one works by itself. But put two together and there can be something missing, even though it all merges, compiles and runs. Say one branch translates the whole app into French, and another adds a new page. Merge them, and the new page is still in English. You get told when two branches have changed the same line. Nothing tells you about this.

The missing piece doesn't belong in either branch, because it only makes sense once you have both. So we make another branch just for the pair, with whatever it takes to make them get on. My agents keep it up to date as the two features change, and whichever goes into the main version second brings it along.

That's fine for two features. With four or five, if A needs work to fit with B, and B with C, and A with C, it's not obvious which pair to do first. You have to come up with a sequence that makes sense, and that's where we are now.

You only have this problem when you develop things in parallel. If you finish one thing before you start the next, it goes away, but you get less done in total. So you have to strike a balance between the two.

## My assistant was stuck in a queue behind my coding agents

**Clematis** is the assistant inside wallflower, my app for talking to my agents. I can phone her when I don't need Claude. One version of her runs on the local AI model (Qwen4, 35B) on my own MacBook Pro. On Boxing Day I asked to be put through to her, walking round the house. She said nothing at all.

The Wi-Fi kept dropping, which didn't help, but she couldn't have answered anyway. The model can handle two requests at once, and coding agents using the same model had taken both places. So wallflower waited five seconds, gave up and tried again. Each time, that put her at the back of the queue.

That was fixed the same afternoon. She keeps her place now, and when she has to wait, she says so. I rang her on Sunday when the Mac was busy: _"I'm still in the queue, and I've got what you said."_ It's a lot better than silence. But I'd still waited over a minute when I gave up.

People are meant to go ahead of background work, but my agents hadn't marked theirs as background. On Sunday evening we changed that: an agent working unattended now marks its own work.

I'd already said no to keeping one place free for me all the time, because that's about half the Mac held back just in case I ring. After Sunday's call I had a better idea. Once I've started talking to her, a place would be held for five minutes: _"Once you get hold of the conch, you then can talk and you can pause and you can talk and you can pause."_ We haven't built that yet.

## Also on the go

- **wallflower** now stops when I talk over it in the car, where I'd been shouting at it.
- **OpenCode**, the coding agent we use with open models, has a new version 2, and our own custom harness now works with it. With the harness, an open model like Qwen4 gets through very long, complex problems that the same model in OpenCode off the shelf doesn't come close to. I haven't used it on version 2 for real work yet.
- **[Living with agents, earlier this year]({{ '/2026/12/24/living-with-agents-earlier-this-year/' | relative_url }})** went up on Christmas Eve.
