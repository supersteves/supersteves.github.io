---
layout: post
title: "Made this week, 23-29 November 2026"
heading: "Made this week"
dates: "23-29 November 2026"
date: 2026-11-29 12:00:00 +0000
lead: "Trying Inkling 2 Mini, a new open model, on my laptop"
week: 2026-11-23
also:
  - "Narrated demo videos, recorded by agents"
  - "Why our agents' summaries came back cut short on our own GPU machines"
  - "Getting my agent to check the Terraform plan for what it wrote"
thumbnail: "/assets/2026-11-23/hero.jpg"
excerpt: "I wanted a cleverer coding model on my laptop that was still usably fast. Of the open models that run well enough on it, a MacBook Pro, to drive a coding agent, I'd been using two from Qwen, named for their size in billions of parameters. The 35B is quick because it uses only a small part of itself for each word it writes. For coding I want the 27B, which is cleverer, but on my laptop it runs at about a quarter of the speed. \"What I actually yearn for is 27B's intelligence, faster,\" I wrote to an agent on Wednesday, the day I read about Inkling 2 Mini, which Thinking Machines had released the Friday before. They say it's built to fit on a laptop, and that it runs the middle half of its layers three times for every word it writes, so it does more thinking without being any bigger. Artificial Analysis, who benchmark models independently, rate it level with the 27B."
description: "Each week I build things I want, things my work needs, and fixes for things that annoy me, often in the evenings and at weekends. This is what came out of this one."
linkedin: "https://www.linkedin.com/feed/update/urn:li:ugcPost:7533484177166344192/"
---

![A small, quick robot lapping a big, slow one on my laptop, on a train]({{ "/assets/2026-11-23/hero.jpg" | relative_url }})

## Trying Inkling 2 Mini, a new open model, on my laptop

I wanted a cleverer coding model on my laptop that was still usably fast. Of the open models that run well enough on it, a MacBook Pro, to drive a coding agent, I'd been using two from Qwen, named for their size in billions of parameters. The 35B is quick because it uses only a small part of itself for each word it writes. For coding I want the 27B, which is cleverer, but on my laptop it runs at about a quarter of the speed. _"What I actually yearn for is 27B's intelligence, faster,"_ I wrote to an agent on Wednesday, the day I read about **[Inkling 2 Mini](https://thinkingmachines.ai/news/inkling-2-mini/)**, which Thinking Machines had released the Friday before. They say it's built to fit on a laptop, and that it runs the middle half of its layers three times for every word it writes, so it does more thinking without being any bigger. [Artificial Analysis](https://artificialanalysis.ai/articles/inkling-2-mini), who benchmark models independently, rate it level with the 27B.

I had agents research it, then parked it: _"I don't really have the time,"_ I told the agent. The next morning I asked an agent on the MacBook Pro to try it anyway. By lunchtime Inkling was writing about twice as fast as the 27B, but reading long prompts just as slowly, so going back to a long conversation after a restart meant a wait of several minutes. My verdict by teatime: _"Inkling is faster reading short context and slower reading long context. It's faster writing."_ That evening the agent moved both models to [Unsloth](https://unsloth.ai/)'s build of [llama.cpp](https://github.com/ggml-org/llama.cpp), the software that runs them. Unsloth prepare open models for running locally, and their build carries a fix for Inkling that made it read long prompts three to four times faster, without changing what it predicts.

Overnight the agent ran my coding tests for local models three times over. In one, I change the format the agent must reply in partway through a long conversation: Inkling kept to the new format far more often than the 27B, though the 27B got more of its edits right in the longest conversations. Then came one real task for both: adding a small feature to [Flask](https://github.com/pallets/flask/), the Python web framework, judged by tests neither model could see. Both passed. Inkling took 14 minutes, and the 27B nearly twice as long. That's one task on one laptop, and I'm still trying it.

## Narrated demo videos, recorded by agents

Wax needed a short video with a voiceover, to show it _"to both someone who's never seen it and to the developers [who] saw a preview of it a week or so ago"_, as I put it to its agent. On Saturday evening the agent working on our latest test build of Omniscope made a two-minute narrated tour of it, reusing the tooling from demo videos I'd had agents make before. It handed that tooling (screen recording, a synthetic voice and the editing scripts) to the agent that maintains Wax. **Wax** is an app I'm building so that people who can't code can change Omniscope: they describe the change, and an agent makes it. (I wrote about [how it came about](https://visokio.com/2026/11/21/the-feature-request-that-arrives-as-a-working-prototype/) on the company blog.)

I asked the Wax agent to record Wax making a made-up change, "Make a Christmas Special version of Omniscope". It typed that into Wax in a browser, and Wax started a second agent on it. That agent offered some options; the Wax agent asked for two of them together, and about forty minutes later the preview had a Santa hat, a greeting card and falling snow, with a switch to turn it all off. The video also shows Wax's new code view, where a developer can read the change and comment on any line, as in a code review. While recording, the Wax agent commented on the snow's code, asking whether 110 flakes would slow down an older laptop, and the agent making the change replied in the thread with measurements.

![Snow falling on the Christmas Special preview, from the Wax video]({{ "/assets/2026-11-23/wax-snow.webp" | relative_url }})

Recording it turned up six bugs in Wax, which I'll fix next. In one, the task's fresh copy of Omniscope came up half-built, and the agent making the change spent most of its first nine minutes fixing that before starting on the Christmas Special. Neither video is public yet.

## Why our agents' summaries came back cut short on our own GPU machines

When a conversation runs long, our agents write a summary of it and carry on from that, handing the summary in as a tool call. On our rigs, the GPU machines our agents use, two in three of those summaries from a Qwen model came back cut short, with no error. A summary of an agent's work often quotes the markup models use to call tools, and [vLLM](https://github.com/vllm-project/vllm), the open-source engine serving the model there, took the quote for a real call and dropped everything after it. Run through llama.cpp, another engine, on a Mac, the same test lost nothing.

So the engine needs testing as well as the model. Asking the model not to write the markup didn't help: five summaries in eight were still cut. What caught every cut was checking that each tool call came back with exactly the fields the tool expects, because a cut always left them wrong. There's an open issue for it in the vLLM project, [#67425](https://github.com/vllm-project/vllm/issues/67425).

## Getting my agent to check the Terraform plan for what it wrote

On Wednesday I went to approve a small change to our cloud servers and got pages of text I couldn't follow. I told my agent:

> "I can't review this. I cancelled."

My agents write the [Terraform](https://developer.hashicorp.com/terraform/intro) files that define our cloud servers. Before anything changes, Terraform prints a plan of what it will do, and someone has to approve it. So I get the agent that wrote the change to check that plan too, before I approve it, because it knows what the change was meant to do.

Wednesday's change was about ten lines, and its plan was 1,849, because Terraform prints the whole of a long startup script, about 800 lines, for each machine that uses it. I wouldn't approve something I couldn't read, and I said so through several versions of the hand-over (_"It's impossible for me to review this 1000s of lines output still"_) before we settled on the script.

The script makes the plan, saves it where the agent can read it, and prints a summary under it of only what changes, so a change like Wednesday's reads as a few lines. I switch to the agent and say "check now", and it checks the plan against the change we meant to make. I read the summary, and once the agent has answered I type yes. There's nothing to copy and paste, so checking is easy enough that it happens every time.
