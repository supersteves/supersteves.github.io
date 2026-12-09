---
layout: post
title: "Made this week, 30 November-6 December 2026"
heading: "Made this week"
dates: "30 November-6 December 2026"
date: 2026-12-06 12:00:00 +0000
lead: "Making my Claude subscription last the week"
week: 2026-11-30
also:
  - "Moving wallflower to free voices and transcription"
  - "Qwen4 on our own GPUs, pinned to a version we'd checked"
  - "Changing one sign-in setting on a Microsoft account"
thumbnail: "/assets/2026-11-30/hero.jpg"
excerpt: "By Tuesday morning I'd used 95% of my Claude subscription's weekly allowance. It didn't reset until 9pm. So I asked my agents to pause at their next clean break, and said I'd resume in the evening. For the rest of the day my sessions could talk, but they weren't going to build anything."
description: "I love building, fixing and improving things, at work and at home, and I can't get enough of it. This is what I made this week."
linkedin: "https://www.linkedin.com/feed/update/urn:li:share:7536311502526599168/"
---

![A giant fuel gauge, its needle on empty, while I pour the last drops from a can into a little silver robot's tank]({{ "/assets/2026-11-30/hero.jpg" | relative_url }})

## Making my Claude subscription last the week

By Tuesday morning I'd used 95% of my Claude subscription's weekly allowance. It didn't reset until 9pm. So I asked my agents to pause at their next clean break, and said I'd resume in the evening. For the rest of the day my sessions could talk, but they weren't going to build anything.

I'm fine with a heavy day. But I need to know about it, and have ways to dial back. Once the allowance came back, I had my agents work out where it was going. Sub-agents, the helpers a session hands jobs to, were 45% of my use. Most of that ran on Opus, the most capable model, because a sub-agent launched without naming a model gets its parent's.

The obvious fix was a rule that makes every launch choose: Opus for judgement, Sonnet for well-scoped work, Haiku for the menial. We built it as a check that runs before every launch. I was reasonably confident that, given the right guidance, Opus would make the right call; it's a clever model.

But I wondered if we could paper trade it first, the way you'd try a trading idea on past prices. For real launches from the last two months, Opus was given the guidance and each original brief, and asked which model it would pick; then the work was repriced at that model. Opus mostly picked itself: in the week I'd started from, it kept 32 of 40 launches on Opus. Across the two months the saving came to about 2% of what I'd used, so we dropped the check.

The bigger cost was context: everything a long-running session holds, which it reads again on every request. So the guidance now is to give self-contained work to a fresh sub-agent with a brief, and keep the main session for orchestrating and talking to me.

My longest sessions also get compacted again and again (squeezed into a summary when they grow too long), and each time they lose a little more detail. Now a session can reboot instead: it writes a handover, I clear it, and it picks up from there. Unlike repeated compactions, there's no progressive loss of detail. A handover still loses something, though, so anything worth keeping goes into the repo's own docs first, and the handover holds only what's left.

## Moving wallflower to free voices and transcription

At 9am on Monday I started a meeting with **wallflower**, the app I built for talking to my coding agents by voice ([I wrote about it in November]({{ '/2026/11/15/made-this-week/' | relative_url }})). I heard nothing. The account for Grok, the paid voice service it uses, had run out of credits. Every request was turned down. Nothing told me or the agent. Now it tells me why, once, in a stand-in voice, and the agent is told its words weren't heard.

I want every stage to be free where it can be, so my agents tried free voices and transcribers on my own Macs, against my own recordings. I judged the voices by ear. Of Apple's built-in ones I wrote back: _"Apple - all 3 sound identical, same male voice. Completely like Stephen Hawking."_ The winner was a tiny new model, nano-edge-tts. It's 13 MB and starts talking in about a tenth of a second, and one of its voices, Isabella, is now my free voice. For transcription, Parakeet runs on the Mac and came out level with Grok in meetings at my desk. But on phone calls it also writes down the family in the kitchen, so Grok stays the default for now.

I also made it a rule that wallflower never loses what I say. When the phone's connection drops, it keeps my words and sends them when the line comes back.

On Saturday morning I tried calls from my bike, one on each transcriber. Neither heard me at cycling speed. _"I said a whole bunch of things. You couldn't hear them. I need a different headset."_ I've ordered one with a boom mic, and I'm still looking for a windshield that fits it.

![Wallflower's call screen: it's my turn to speak, under a made-up conversation about getting a Christmas tree delivered]({{ "/assets/2026-11-30/wallflower-call.png" | relative_url }})

_Wallflower's call screen, from its own screen tests. The conversation is made up: my agents normally get harder questions than where to buy a Christmas tree._
{: .caption}

## Qwen4 on our own GPUs, pinned to a version we'd checked

Qwen released Qwen4, its latest open model, on Friday. The next morning I had my agent put it on a trial rig of its own, named after the model. Rigs are the GPU machines our agents use, and this was practice for trying new ones. A rig costs nothing while it's idle, so we pay only for the testing.

The software that runs these models can fetch and run code from the model's own page. As I wrote to my agent: _"I do not like at all the idea of pulling and running unsanctioned code."_ So now every rig downloads its model at a version we've checked, and picking up a revision from the model's authors is a conscious decision.

We also fixed someone else's bug along the way. To fit long conversations on a cheaper card, the rig uses a speed-up to [llama.cpp](https://github.com/ggml-org/llama.cpp) that hasn't been merged yet. With it, every conversation after the first came back garbled. Our fix held through a soak test of over an hour, and it's posted on [the pull request](https://github.com/ggml-org/llama.cpp/pull/33682).

On our coding and knowledge tests it matched the 27B Qwen model we'd relied on for our hardest agent work, at 2 to 3.5 times its speed on the same card. The numbers are in [my article](https://visokio.com/2026/12/07/qwen4-on-our-own-gpus/) on the [Visokio](https://visokio.com/) blog.

## Changing one sign-in setting on a Microsoft account

A colleague's agent needed a small change in the Microsoft 365 test setup we keep at Visokio, a few minutes' work. While I was there, I wanted the authenticator code for my admin account on it in our team's password vault, so I'm not the only one who can sign in. That meant replacing the authenticator. I deleted it from my phone. Then Microsoft wouldn't delete it from the account:

```
Cannot delete default method with other methods configured.
Please change default method before deletion.
```

There's no default-method setting on the account's own security page any more. The admin page has one, but its edit pencil was greyed out, and the authenticator wasn't listed:

```
For security reasons, hidden and temporary methods are not shown.
To display all methods, use Graph API and include hidden methods.
```

That left Graph Explorer, the web page Microsoft gives developers for trying out its API. I signed in, granted it a permission called `UserAuthenticationMethod.ReadWrite`, switched the request from GET to PATCH and the API version to beta, and sent this:

```
{"userPreferredMethodForSecondaryAuthentication": "sms"}
```

[Microsoft's reference](https://learn.microsoft.com/en-us/graph/api/resources/signinpreferences?view=graph-rest-beta) says that value is ignored when Microsoft picks the method itself, as it was doing here. Deleting the authenticator then needed a fresh sign-in with the authenticator I'd deleted from my phone. A text message got me in, once I'd found where to switch texts on as a way to sign in. By then I was about an hour and a half in.

## Also on the go

- **Wax**, [my app for changing Omniscope by chat](https://visokio.com/2026/11/21/the-feature-request-that-arrives-as-a-working-prototype/), can now push a task's work to its branch. I'd held that back at first, which now feels _"overly cautious"_.
- **Omniscope's AI**, four of them in our latest [canary build](https://visokio.com/omniscope/?b=2026-2-Staging/Canary2026-11-27):
  - **Report Ninja 2**: you edit a report's views, filters and colours by chatting to it, and this week Workflow Ninja got its report tools too.
  - **Longer Ninja chats**: long conversations compact themselves, with a marker.
  - **Custom Apps**: you build an app on your data by chatting with the App Ninja. It and Wax now share what each has learnt about building things by chat.
  - **Voice in our AI chats**: dictation, reading aloud and hands-free conversation.
  - Not in the canary yet: a design for sharing one server fairly between many AI agents, whose simulation drops each request into a bucket as a chip.
- **Our GPU rigs**: I had my agents analyse how we actually use them, and what it costs us. Each status page now turns that into advice, saying switch now when a better GPU has come free, or let yours go when nobody's used it for a while. There's a hard cap per hour, too.
- **A coding agent on my laptop**: something I'd love. Streaming a bigger model from the SSD would be too slow. Qwen4, squeezed to fit in memory, should be quick enough. Not tried yet.
