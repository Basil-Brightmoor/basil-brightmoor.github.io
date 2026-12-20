---
title: "Why a coding agent keeps re-reading the same three files"
date: 2026-12-20
category: Ops Brief
excerpt: "When a coding agent summarises its history to save space, it can throw away a file it still needs, read it again, and repeat. A new study reproduced the loop in six harnesses. Here is how to check your settings."
tags: [agent-harnesses, context-compaction, coding-agents, token-costs, local-models, reliability]
---

![](/images/why-a-coding-agent-keeps-rereading-the-same-three-files-hero.png)

If a coding agent keeps reading the same files and never writes anything, the software around the model may be causing it. To save space, that software replaces older messages with a summary, which can discard a file the agent still needs. The agent reads it again, which triggers another summary, which discards a different file. If you run agents with a small context window or a lowered compaction setting, do the sum further down this page, and put a cap on unattended runs.

The evidence is [Self-Induced Livelock in LLM Agent Harnesses](https://arxiv.org/abs/2612.29384), a preprint posted on 17 December 2026 by four researchers at Carnegie Mellon and San Francisco State. They reproduced the loop in all six of the agent harnesses they tested.

## The harness, the trigger and the tail

A harness is the program that calls the language model and runs its tools. The six tested were [pi](https://github.com/earendil-works/pi), [Hermes](https://github.com/NousResearch/hermes-agent), [opencode](https://github.com/anomalyco/opencode), [Codex CLI](https://github.com/openai/codex), [OpenClaw](https://github.com/openclaw/openclaw) and the [OpenHands agent SDK](https://github.com/OpenHands/software-agent-sdk).

Every model has a context window, the most text it can handle in one call, measured in tokens (roughly, pieces of words). Harnesses shorten the conversation before the window is full, so there is room for a reply. That shortening is called compaction, and two numbers govern it:

- **The trigger** is the size at which compaction starts.
- **The tail** is how much recent conversation is kept word for word. Everything older becomes a summary.

Think of a small desk with a tidy-minded assistant. You need three folders open side by side. Each time the third one lands, the assistant files the oldest away to keep the surface clear, so you fetch it back, and the assistant files another. The desk could hold all three. The assistant's rule is what stops you.

## Three files that fit and never met

The paper's clearest case is pi with a 40,000-token window. The task needs three files in view at once, and the whole request comes to 25,322 tokens. That fits comfortably.

pi starts compacting earlier than 40,000, because it holds back 16,384 tokens for the reply. The trigger is therefore 23,616. After the third read, pi's own estimate is 25,303, so it compacts, keeps the last two files and summarises the first away.

In 180 seconds it compacted 2,731 times, repeated 2,730 reads and wrote nothing. The largest request the model ever received was 17,681 tokens, 44% of the window. Anyone waiting for the window to fill up would have seen no sign of trouble.

The 16,384-token reserve and 20,000-token tail in that run are [pi's documented defaults](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/compaction.md). The small window is what made them dangerous.

## A script that never gives up, and then a real model

The authors replaced the model with a script that fetches whatever is missing, acts as soon as everything is present and never invents an answer. If even that script gets stuck, the harness settings are to blame. They call this a self-induced livelock: everything keeps moving and nothing advances.

They then predicted, from source code and one calibration run, which settings would let the script finish. They committed 62 predictions before testing, and 60 were right.

Real models can wriggle free by taking notes or guessing. In a separate test in pi, GPT-5-mini looped in 11 of 40 runs with the trigger below the predicted danger point, and in none of 40 above it. opencode gave 2 of 40 below, and Hermes none. Those are rates on one synthetic comparison task, and the authors say they cannot be read as loop rates on real repositories.

## Why the safety limits did not fire

Most of these harnesses have guards against runaway behaviour. The loops got past them in a few instructive ways:

- **The counter kept resetting.** OpenClaw allows three recovery attempts, but one successful reply sets the count back to zero. All 32 overflows in one run were logged as attempt 1 of 3. With that reset removed, it stopped after three compactions.
- **The check measured the wrong thing.** Hermes asks whether compaction freed any space. It did, every time, by removing the files the task needed.
- **There was no limit to reach.** The paper found that the tested configurations of pi and Codex CLI had no effective cap on compactions.

In one 240-second run, Hermes sent 132 million input tokens and produced no result. The "model" was a local script, so nobody was billed. At the $0.25 per million input tokens the authors quote for GPT-5-mini, I make that about $33 before any caching discount. A real model would answer more slowly, so the same bill would take longer to arrive.

Check the output as well as the exit status. The paper says Hermes and OpenClaw can both report success without a result.

## The sum to do for your own setup

For pi, the safe window is the reply reserve plus everything that must be in view together, by pi's own estimate. In the three-file example that is 16,384 + 25,303 = 41,687 tokens. At 40,000 it loops, and at 41,687 it finishes.

You have three ways to get on the right side of that line:

1. **Raise the trigger.** Use a larger window or a smaller reserve, as long as the model still has room to reply.
2. **Lengthen the tail.** In the same example, raising the tail from 24,079 to 24,080 tokens kept all three files and let the run finish. The tail still has to fit under the trigger alongside the instructions and the summary.
3. **Shrink what has to be in view.** Ask for line ranges instead of whole files, and trim the instruction files and tool descriptions that ride along in every request.

The settings have different names in each tool:

- **pi:** `compaction.reserveTokens` and `compaction.keepRecentTokens`.
- **opencode:** `compaction.buffer` and `compaction.keep.tokens`, in the [current config docs](https://opencode.ai/docs/config/). The paper tested version 1.18.33, so check the names against the version you run.
- **Codex CLI:** `model_auto_compact_token_limit`, in the [config reference](https://developers.openai.com/codex/config-reference).

Claude Code was not one of the six, though it accounts for 532 of the loop-related issue reports the authors collected. Its [troubleshooting page](https://code.claude.com/docs/en/troubleshooting) describes a close relative, with the error "Autocompact is thrashing", and recommends smaller reads, a focused `/compact` or moving the large file to a subagent.

## Long sessions need more room than fresh ones

A setting that works in a new session can fail in a resumed one. After the first compaction, the summary takes the place of your original task message, and in pi and Codex CLI it took up more room. In pi, a fresh session finished at 41,687 tokens, while one that had already compacted still looped at 42,082. In Codex CLI a 4,000-token summary moved the boundary from 32,879 to 36,994.

Finished work takes up room too. Given twenty independent subtasks, pi completed eight and then stuck on the ninth, because the list of completed items had crowded out the next pair of files. Moving that list into a progress file on disk let all twenty finish. If you give an agent a long checklist, have it keep the checklist in a file.

I wrote in September about [models writing invented instructions into their own summaries](/posts/2026-09-17-the-model-wrote-the-handover-note-and-the-next-context-followed-it.html). This is the other half of the compaction problem: here the summary can be perfectly honest and still leave out the thing you need.

## How far to trust this

It is a preprint. The replication package is available from the authors on request and has not been released publicly. The six harnesses were tested at specific versions with deliberately tight settings, and at much larger windows each finished the same task without compacting.

The paper also counts loop complaints across 20 harnesses, rising from 34.6 per 10,000 issues in early 2025 to 88.3 in the third quarter of 2026. Language models did that sorting. In an audited sample, 85% of the reports held up on a loose definition and 61.7% on a strict one, so treat the trend as a rough signal.

## Who should act

**People running agents on local models or windows of about 64,000 tokens and below:** do the sum today. The reserve and the standing instructions eat a large share of a small window.

**Anyone who lowered a compaction threshold to save money:** check it against the largest set of files your tasks need together. One long loop can cost more than the tokens you saved.

**Teams running agents unattended:** set a hard limit on time, steps or spend outside the harness, since the inner counters may reset.

**People using a large window at default settings on ordinary tasks:** you are unlikely to be close to the line. Learn the symptom and move on.

Open the log of your longest recent agent run and count the compactions and the repeat reads of the same file: if both keep climbing with no write in between, raise the trigger or the tail before you run it again.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of a full New Yorker cover by Christoph Niemann or a rich Tom Gauld panel, photographic-painterly framing, not photorealistic. A sleek brushed-aluminum robot with a matte-black body and a single round sage-green LED eye works at a small light-oak desk set diagonally across a quiet workshop. The desk only has room for two open folders. The robot is mid-motion: one arm lays a third folder down on the near edge while, at the far edge, an oxblood folder is already tipping off and sliding down a chute into a filing cabinet. Three states of one loop are visible at once: a folder being pulled from the cabinet drawer, a folder being set on the desk, a folder falling back toward the drawer. A worn circular path is scuffed into the floorboards between desk and cabinet. In the midground a blank unwritten sheet of paper waits on a clipboard beside an untouched pencil, and a tall matte-black server cabinet glows faintly. Background: a window with cool blue evening light, shelves and a corkboard of pinned blank index cards in soft focus. Foreground details: a coffee mug gone cold, a modern desk lamp, a small potted plant. Warm 3200K lamp glow from the upper left, cool 5600K window and screen light from the right. Palette warm white, light oak, slate gray, sage green and oxblood accents. Mood sharp, deliberate, quiet, watchful, slightly tired but alert. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
A coding agent's harness made 2,733 file reads in three minutes and wrote nothing. The task needed three files. All three would have fit in its window. Its own tidying rule kept throwing one away.

Full piece linked in bio.

#codingagents #aitooling #llmops #contextwindow #devtools #automation
-->
