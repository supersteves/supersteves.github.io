---
layout: post
title: "Made this week, 23-29 November 2026"
heading: "Made this week"
dates: "23-29 November 2026"
date: 2026-11-29 12:00:00 +0000
lead: "Trying Inkling 2 Mini, a new open model, on my laptop"
week: 2026-11-23
also:
  - "My agents now record narrated demo videos"
  - "Agent summaries were getting cut short on our GPU machines"
  - "Getting my agent to check its own Terraform plan"
thumbnail: "/assets/2026-11-23/hero.jpg"
excerpt: "I'd like a capable AI running on my own laptop. Nothing I give it leaves the machine, and it costs nothing however much I use it. But on a laptop the models clever enough for real coding work run slowly, and the quick ones aren't as clever. This week I tried a new open model that's meant to narrow that gap."
description: "I love building, fixing and improving things, at work and at home, and I can't get enough of it. This is what I made this week."
linkedin: "https://www.linkedin.com/feed/update/urn:li:ugcPost:7533484177166344192/"
---

![A small, quick robot lapping a big, slow one on my laptop, on a train]({{ "/assets/2026-11-23/hero.jpg" | relative_url }})

## Trying Inkling 2 Mini, a new open model, on my laptop

I'd like a capable AI running on my own laptop. Nothing I give it leaves the machine, and it costs nothing however much I use it. But on a laptop the models clever enough for real coding work run slowly, and the quick ones aren't as clever. This week I tried a new open model that's meant to narrow that gap.

On my MacBook Pro I'd been using two open models from Qwen, named for their size: the 35B and the 27B, for 35 and 27 billion parameters. The bigger one is the quick one, because it uses only a small part of itself for each word it writes, and it's usably fast for driving a coding agent. The 27B is cleverer, and the one I want for coding, but it runs at about a quarter of the speed. On Wednesday I read about [Inkling 2 Mini](https://thinkingmachines.ai/news/inkling-2-mini/), which Thinking Machines had released the Friday before. They say it's built to fit on a laptop, and that it runs the middle half of its layers three times for every word it writes, so it does more thinking without being any bigger. [Artificial Analysis](https://artificialanalysis.ai/articles/inkling-2-mini), who benchmark models independently, rate it level with the 27B. That was what I'd been after, as I wrote to my agent that day: _"What I actually yearn for is 27B's intelligence, faster."_ If the benchmarks are right, Inkling might give me that at something closer to the 35B's speed.

I had agents research it properly, without running anything, and then parked it, as I didn't really have the time. The next morning, on reflection, I asked an agent on the MacBook Pro to try it anyway. It was soon writing about twice as fast as the 27B, but it was slow reading long prompts: going back to a long conversation after a restart meant a wait of several minutes. I wasn't convinced that was really right, and I pushed the agent on whether this was the best Inkling could do on my laptop. My conclusion that day was that Inkling is faster at writing and at reading short prompts, but slower at reading long ones.

But there were still things the agent said it could try and hadn't, so I set it up to work unattended through the evening and night. [Unsloth](https://unsloth.ai/) prepare open models for running locally, and the agent moved both models to their build of [llama.cpp](https://github.com/ggml-org/llama.cpp), the software that runs them (both, because of course we'd want to compare apples with apples). Their build carries a fix for Inkling that made it read long prompts three to four times faster, without changing what it predicts.

Overnight the agent ran my coding tests for local models three times over. In one, I change the format the agent must reply in partway through a long conversation. Inkling kept to the new format far more often than the 27B, though the 27B got more of its edits right in the longest conversations. Then came one real task for both, adding a small feature to [Flask](https://github.com/pallets/flask/), the Python web framework, judged by tests neither model could see. Both passed. Inkling took 14 minutes, and the 27B nearly twice as long. But that's only one task on one laptop, so I'm still trying it on my own work.

## My agents now record narrated demo videos

**Wax** is the app I'm building so that people who can't code can change Omniscope by chatting to an agent (I wrote about it [two weeks ago]({{ '/2026/11/15/made-this-week/' | relative_url }}), and at more length [on the company blog](https://visokio.com/2026/11/21/the-feature-request-that-arrives-as-a-working-prototype/)). On Saturday evening I asked my agent building Wax for a short video with a voiceover, to demonstrate Wax _"to both someone who's never seen it and to the developers [who] saw a preview of it a week or so ago"_. Another of my agents, working on our latest test build of Omniscope, had just made a two-minute narrated tour of that build, drawing upon demo videos I'd had agents make before. So I had the two exchange messages, and my Wax agent took over the tooling: screen recording, a synthetic voice and the editing scripts.

The change to record was made up: "Make a Christmas Special version of Omniscope". My agent typed that into Wax in a browser, as a product person would, and Wax started an agent of its own to make the change. Wax's agent offered some options, and mine asked for two of them together. About forty minutes later the preview had a Santa hat, a greeting card and falling snow, with a switch to turn it all off. The video also shows Wax's new code view, where a developer can read a change and comment on any line, as in a code review. While recording, my agent commented on the snow's code to ask whether 110 flakes would slow down an older laptop, and Wax's agent replied in the thread with measurements.

![Snow falling on the Christmas Special preview, from the Wax video]({{ "/assets/2026-11-23/wax-snow.webp" | relative_url }})

_The Christmas Special preview, in a frame from the Wax video_
{: .caption}

Recording it turned up six bugs in Wax, which I'll fix next. In one, the task's fresh copy of Omniscope came up half-built, and Wax's agent spent most of its first nine minutes fixing that before starting on the Christmas Special.

Neither video is public yet. When I watched the tour of the test build, it was really quite bad, in the way it had been edited and how it flows, and I'm guessing the Wax one is similarly weak. A demo has to allow for how long it takes a person to appreciate what's on screen in front of them, and to look around and see what's being talked about. I'm working that into the instructions the agents follow, so that next time I ask for a video that demonstrates a feature, I get the good version. When they're done, my Wax agent will remake its video from them, without being told it's a test.

## Agent summaries were getting cut short on our GPU machines

When a conversation runs long, our agents write a summary of it and carry on from that, handing the summary in as a tool call. On our rigs, the GPU machines our agents use, two in three of those summaries from a Qwen model came back cut short, with no error.

A summary of an agent's work often quotes the markup that models use to call tools. [vLLM](https://github.com/vllm-project/vllm), the open-source engine serving the model on the rigs, took the quote for a real call and dropped everything after it. To see whether it was only vLLM, we ran the same test through llama.cpp, another engine, on a Mac. It lost nothing. So this is a problem with vLLM wherever it runs (and perhaps with other engines we haven't tried).

Asking the model not to write the markup didn't help: five summaries in eight were still cut. What caught every cut was checking that each tool call came back with exactly the fields the tool expects, because a cut always left them wrong. There's an open issue for it in the vLLM project, [#67425](https://github.com/vllm-project/vllm/issues/67425). Failures that lose something without saying so are the costly ones, as I wrote in January in [an article on the same two engines](https://visokio.com/2026/01/26/engineering-for-determinism-a-tale-of-two-local-llm-inference-engines/) for the company blog.

## Getting my agent to check its own Terraform plan

I ran a small change to our cloud servers midweek and saw tons and tons of text explaining just two things to change.

> "I can't review this. I cancelled."

My agents write the [Terraform](https://developer.hashicorp.com/terraform/intro) files that define our cloud servers. Before anything changes, Terraform prints a plan of what it will do, for someone to approve. That change was about ten lines and its plan was 1,849, because Terraform prints the whole of a long startup script, about 800 lines, for each machine that uses it. So I paused to brainstorm a better way with the agent: one where it sees the plan as well as me, since it wrote the change and knows what the change was meant to do.

It took several versions of the hand-over, as I wouldn't approve something I couldn't read. One version ran the plan twice and showed it to me both times, which made no sense: the whole point of Terraform apply is that it shows you the plan and you can choose not to apply it. We settled on a single script with its own yes prompt.

The script makes the plan, saves it where the agent can read it, and prints the full plan followed by a shorter summary of only what changes. (Most plans aren't 1,849 lines, so the full one is often readable too.) I say "check now" to the agent, and it checks the plan against the change we meant to make. Once we've both eyeballed it, I type yes. The agent already knows where the plan was saved, so there's no big path for me to copy and paste back to it.
