---
title: "OpenRouter's zero-retention setting allows some retention by default"
date: 2026-12-22
category: Ops Brief
excerpt: "OpenRouter's new Verified ZDR tier adds real checks on who keeps your prompts. On self-serve accounts, though, a zero-retention request can still reach providers that may store them. Two settings close the gap."
tags: [openrouter, zero-data-retention, ai-privacy, inference, vendor-risk, llm-routing]
---

![](/images/openrouters-zero-retention-setting-allows-some-retention-by-default-hero.png)

If you send prompts through [OpenRouter](https://openrouter.ai/) with zero data retention switched on, check a second setting today. On self-serve accounts that never chose otherwise, a zero-retention request can still go to a provider that may store your prompt for abuse monitoring. That includes every OpenAI endpoint on OpenRouter's public zero-retention list. To exclude those providers, set Safety Retention to "ZDR only" in your [privacy settings](https://openrouter.ai/settings/privacy).

OpenRouter is a router: one API and one bill in front of 105 companies that run AI models. Zero data retention, or ZDR, is a provider's commitment not to store your prompt or the reply once the request is finished. On 21 December 2026 OpenRouter launched a stricter tier, [Verified ZDR](https://openrouter.ai/blog/announcements/verified-zdr/). It is a real improvement, and it works best if you know what each label covers.

## Why a promise stopped being enough

In November, the security firm Dragos published the results of [sending nearly two million prompts to AI providers](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens), each carrying a unique link or a fake credential. Nobody should ever have touched the bait. Plenty of people did:

- **Three hosting providers had been breached**, and none knew until Dragos told them. In two of those breaches, some of the stolen requests were marked ZDR.
- **One Chinese AI lab's systems** fetched the secret links from roughly two-thirds of the requests marked "no data collection" or ZDR.
- **Prompts sent to several US hosts** of that lab's models set off the same scraper.

Dragos's [follow-up](https://www.dragos.com/blog/ai-supply-chain-breach-disclosures) quotes OpenRouter saying it removed three providers and took 125 endpoints off its ZDR list. OpenRouter also said it would adapt the researchers' method and run it continuously. This week's launch is that promise arriving.

## What OpenRouter now checks

Every endpoint, ZDR or not, now gets two kinds of [scheduled test](https://openrouter.ai/blog/announcements/provider-canary-testing/):

- **Canaries.** Prompts carrying single-use links and powerless credentials. If one is used after the response ends, the prompt was kept.
- **Fingerprinting.** Probes that look for swapped models and for providers quietly forwarding requests to somebody else.

A canary only sings if someone reads the prompt and acts on it. A copy sitting unread in a log stays silent. OpenRouter [says so itself](https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/): canaries "can't prove the prompts were actually deleted." That is the gap Verified ZDR is meant to fill.

## Two routes to one badge

A provider can earn Verified ZDR in two ways.

**The audit route.** An approved security firm traces the whole request path, mainly by reading source code, and checks logs, caches, crash reports, backups and live cloud settings. OpenRouter receives the full report, customers get a public summary, and the audit repeats every quarter. [Modal](https://openrouter.ai/provider/modal), a cloud computing company, is the first provider through, and at launch it is the only one named.

**The Stripe route.** Large clouds and AI labs can qualify by passing Stripe's vendor security assessment. OpenRouter names Google Vertex, Amazon Bedrock and OpenAI. It explains that these companies generally do not open their serving code to outside audits.

Think of two restaurants with the same certificate in the window. At one, an inspector opened every fridge. At the other, a demanding corporate client vetted the business and was satisfied. Both facts are useful, and only one tells you what is in the fridge.

The announcement does not say what Stripe's assessment examines about prompt retention. Its summary table also describes Verified ZDR as standard ZDR "plus a quarterly independent audit," with no mention of the second route. Each endpoint is supposed to show how it qualified, so read that line as well as the badge.

## The setting that lets retention back in

OpenRouter has a separate category called Safety Retention. Its [documentation](https://openrouter.ai/docs/guides/features/zdr) defines it plainly: prompts and responses may be kept "from any request, whether flagged or not," but only to detect, investigate and prevent abuse. They are never used for training.

Whether your ZDR requests may use those providers depends on your account:

- **Enterprise accounts** default to ZDR only.
- **Self-serve accounts** default to allowing Safety Retention.

Adding `"zdr": true` to a single request follows that same account choice. A developer can type those words into the code, reasonably believe the matter is closed, and still have the prompt stored by the provider.

I counted the [public ZDR endpoint list](https://openrouter.ai/api/v1/endpoints/zdr) on 22 December. Of 1,187 entries, 160 carry the Safety Retention flag:

- **OpenAI:** 97 of 97.
- **Google:** 58 of 72. For Google's own models on Vertex, the documentation says prompts are not kept by default, but flagged ones may be held for up to 90 days.
- **Azure:** 5 of 68.

## Verified does not switch it off

You might expect the stricter tier to exclude these endpoints. The announcement says the two settings are independent, and the [guardrails API reference](https://openrouter.ai/docs/api/api-reference/guardrails/create-a-guardrail) agrees: with `enforce_verified_zdr` on, Safety Retention endpoints still follow your separate choice.

So "Verified ZDR only" answers the question "has somebody checked this provider?" The Safety Retention setting answers "may this provider keep my prompt for abuse monitoring?" If you need a yes to the first and a no to the second, you have to set both.

For a team, put it in a guardrail, OpenRouter's name for a policy attached to API keys or members:

```json
{
  "enforce_verified_zdr": true,
  "allow_safety_retention_google": false,
  "allow_safety_retention_openai": false,
  "allow_safety_retention_other": false
}
```

I found no per-request option for Verified ZDR in the [routing documentation](https://openrouter.ai/docs/guides/routing/provider-selection), so account settings and guardrails are the places to look.

The cost is choice. OpenRouter says most Google models become unavailable under ZDR only, and on the current list every OpenAI endpoint would drop out too. Verified ZDR covered 127 models on day one.

## What still sits outside the label

- **OpenRouter's own screening.** Since an [October announcement](https://openrouter.ai/blog/announcements/csam-screening/), its policy is to screen all requests, ZDR included, for child sexual abuse material. Flagged content may be kept for human review and legal reporting.
- **Web search and other tools.** The ZDR setting covers the model provider. Plugins and tools you enable may have their own retention rules.
- **An attacker already inside.** A provider that stores nothing still has to read your prompt to answer it. Dragos found stolen requests that had been copied at a provider's front door.

For that last problem, OpenRouter now offers [encrypted endpoints](https://openrouter.ai/blog/announcements/tee-encrypted-inference/) on 16 models. Add `:tee` to the model name and the request runs inside sealed hardware that the provider's staff cannot read. If no such endpoint is available, the request fails instead of falling back to an ordinary one. OpenRouter itself still sees the prompt before sealing it, and says it does not store the content.

## Who should change what

**Anyone who told a client or a regulator "zero retention":** set Safety Retention to ZDR only, then test every model you use. Some will stop working, and that failure tells you which ones the promise never covered.

**Teams choosing a provider for confidential work:** turn on Verified ZDR as well, and favour endpoints that qualified by audit. Read the public summary and its date.

**Teams with source code or customer records they would not normally send out:** look at the `:tee` models first.

**People drafting blog posts and summarising public documents:** the defaults are probably fine. Safety Retention still rules out training on your data.

**Enterprise customers:** you start on the stricter default. Confirm that nobody has loosened it.

OpenRouter says the new tiers take effect on 24 December, so labels may shift this week. Open your [privacy settings](https://openrouter.ai/settings/privacy), find the Safety Retention choice for Google and for all other models, and set both to "ZDR only" if you have promised anyone that prompts are not kept.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of a full New Yorker cover by Christoph Niemann or a rich Tom Gauld panel, photographic-painterly framing, not photorealistic. A sleek brushed-aluminum robot with a matte-black body and a single round sage-green LED eye works at a light-oak sorting desk set diagonally across a quiet mail room. The robot is mid-motion, feeding plain sealed envelopes into a slim matte-black shredder whose paper ribbons curl down toward the floor. Behind its shoulder, unnoticed, a small side slot in the desk has caught one envelope and is sliding it down an oxblood chute into a half-open filing drawer already holding a neat row of others. Three states are visible at once: an envelope in the robot's fingers, an envelope half shredded, an envelope dropping quietly into the drawer. In the midground a second, closed cabinet carries a round sage-green wax seal, and a magnifying loupe rests against it. Background: a wall of pigeonhole shelves, a corkboard of blank pinned cards, a tall window with cool blue winter light. Foreground details: a coffee mug, a modern desk lamp, a small potted plant, a coil of string. Warm 3200K lamp glow from the upper left, cool 5600K window light from the right. Palette warm white, light oak, slate gray, sage green and oxblood accents. Mood sharp, deliberate, quiet, watchful, slightly tired but alert. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
You can add "zero data retention" to an AI request and still have the prompt stored. On OpenRouter's self-serve accounts, a second setting decides, and its default says yes.

Full piece linked in bio.

#aiprivacy #aitooling #llm #dataretention #vendorrisk #devtools
-->
