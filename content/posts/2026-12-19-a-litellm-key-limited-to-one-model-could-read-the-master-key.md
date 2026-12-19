---
title: "A LiteLLM key limited to one model could read the master key"
date: 2026-12-19
category: Ops Brief
excerpt: "Five LiteLLM proxy advisories landed on 18 December. The worst lets any virtual key, even one scoped to a single model, read the proxy's master key and provider credentials. Upgrade, then check for admin accounts you did not create."
tags: [litellm, ai-gateway, api-keys, credential-theft, incident-response, mcp]
---

![](/images/a-litellm-key-limited-to-one-model-could-read-the-master-key-hero.png)

If you run a LiteLLM proxy, upgrade it today to 1.108.33, 1.112.9, 1.113.7 or 1.114.1, whichever matches your release line. Then open its audit log and look for admin users, keys, callbacks or guardrails nobody on your team created, because the upgrade closes the holes and leaves anything an attacker built through them in place. BerriAI, the company behind LiteLLM, published five advisories on 18 December 2026. The worst of them, rated 9.9, lets the holder of any virtual key read the proxy's master key, its database URL and its cloud credentials, including a key that was only ever allowed to call one model.

## What LiteLLM is and why this one matters

[LiteLLM](https://github.com/BerriAI/litellm) is an open-source gateway that sits between your applications and model providers such as OpenAI and Anthropic. Teams use its proxy server to hand out "virtual keys" with their own budgets and model limits, while the real provider API keys stay inside the proxy. That arrangement is the point of the product: many small keys outside, a few valuable ones inside.

An AI gateway is the place where a company keeps every provider credential it has, which makes the proxy a high-value target and the virtual key the front door to it. I wrote in June that [the gateway is both the wall and the chokepoint](/posts/2026-06-30-the-gateway-is-the-wall-and-the-chokepoint.html). This week's advisories are the chokepoint half of that sentence.

None of the five has a CVE ID yet. Each advisory page says "No known CVE," and none says whether the flaws have been exploited in the wild.

## The five advisories, by what an attacker needs

Sorted by what the attacker has to hold before starting:

**No key at all**

- [GHSA-pr9m-xfj5-j534](https://github.com/BerriAI/litellm/security/advisories/GHSA-pr9m-xfj5-j534), 9.8: a request that *fails* authentication can still reach a spend-log query injection and create a `proxy_admin` user. The advisory describes it as the unauthenticated route to the same bug as GHSA-w3rf below.
- [GHSA-9wxp-g93x-vmcv](https://github.com/BerriAI/litellm/security/advisories/GHSA-9wxp-g93x-vmcv), 8.2: a failed-auth request can carry a guardrail cost that the proxy records as spend. With `max_budget` set, forged spend can push the proxy over budget so it rejects every key, the master key included, until the budget resets. Proxies without a database are not affected.
- [GHSA-p8hg-wgxh-3m7x](https://github.com/BerriAI/litellm/security/advisories/GHSA-p8hg-wgxh-3m7x), 7.5: the proxy trusted token and registration URLs from an OAuth MCP server's discovery document. If that MCP server is run or compromised by an attacker, any caller who can reach the proxy can make it call internal hosts and the cloud metadata service, which can return the instance role's credentials.

**Any valid virtual key**

- [GHSA-6g5v-v6mm-qqfv](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv), 9.9: the content-type trick described in the next section.
- [GHSA-w3rf-r5cc-8jcg](https://github.com/BerriAI/litellm/security/advisories/GHSA-w3rf-r5cc-8jcg), 8.8: unchecked fields written to the spend logs let a crafted value change a database query, creating a `proxy_admin` user and a key for it. From there, a `custom_code` guardrail escapes its sandbox and runs commands as the proxy process.

## How a one-model key became the master key

The 9.9 bug is a small parsing disagreement with a large blast radius. The proxy reads the request body twice: once when checking the key, once in the route handler. Send a form request with the content type written in mixed case, such as `Multipart/Form-data`, and the authentication check sees an empty body while the handler goes on to parse JSON.

Picture a customs desk that only opens parcels labelled in lower case. A parcel marked "Fragile" in title case gets waved through as empty, and the warehouse behind the desk unpacks it anyway. Every field the proxy bans for ordinary keys arrives in the warehouse untouched.

[Vero Security's write-up](https://www.vero.security/blog/litellm-api-key-to-rce-on-every-coding-agent) by Dor Benjamin names the banned fields as `api_base` and `user_config` and uses the `/rerank` endpoint in its demonstration. Setting `api_base` tells the proxy to send a provider request, with that model's real provider API key attached, to an address the attacker controls. The advisory adds that the same route can read the proxy's environment variables, and it states the consequence plainly: "With the master key the caller has full admin access to the proxy."

So the scoping that made a virtual key feel safe to hand to an intern's side project, a contractor or a CI job carried no weight here. For this bug, every virtual key you issued was worth the master key.

## What the upgrade leaves behind

The fixed releases are 1.108.33, 1.112.9, 1.113.7 and 1.114.1. Three details trip people up:

- **1.114.0 is not fixed.** The 1.114 line needs 1.114.1.
- **1.108.21 and 1.111.1 are half fixes.** They close only the no-key route of GHSA-pr9m. The other four advisories still apply to them.
- **Enterprise images shipped first.** BerriAI says `v1.108.23-lts-enterprise.1`, `v1.112.1-enterprise.1` and later private-registry images already carry the fix.

The bigger gap is what no release can reach. An attacker who used GHSA-pr9m or GHSA-w3rf created a `proxy_admin` user and a key for it, and that account lives in your database, not in the code you just replaced. [The Hacker News](https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html) notes that the advisories do not address whether upgrading removes access already gained this way. A master key or provider key read through GHSA-6g5v keeps working until you rotate it.

None of the advisories or the Vero post says whether provider keys stored in the proxy database are encrypted, so I would not assume they are protected from someone holding the database URL.

## Workarounds if you cannot upgrade today

From the advisories, one per bug:

- **GHSA-6g5v:** at your load balancer or reverse proxy, reject requests whose `Content-Type` media type is not all lower case. Leave `general_settings.parse_request_body_like_route` at its default; the advisory warns that setting it to `false` brings the bug back.
- **GHSA-w3rf and GHSA-pr9m:** set `disable_spend_logs: true` and `disable_error_logs: true` under `general_settings`, and do not enable the `custom_code` guardrail.
- **GHSA-9wxp:** set `disable_error_logs: true`.
- **GHSA-p8hg:** set the authorization, token and registration URLs explicitly on each OAuth MCP server, remove OAuth MCP servers you do not operate or trust, and list private MCP hosts in `user_url_allowed_hosts`.

These buy time. They do not clean up anything that already happened.

## Checking whether it already happened

Vero's detection advice, in the order I would run it:

1. **Edge logs.** Search for form requests whose `Content-Type` is not lower case.
2. **Spend logs.** Look for `api_base` values you do not recognise and unusual `call_type` entries.
3. **Audit log.** Look for admin changes, new callbacks and new guardrails nobody on your team made.
4. **Rotate on any sign.** If anything turns up, Vero advises rotating the LiteLLM master key, every provider API key and any other secret in the proxy's environment.

## Who this is for

**Teams running a self-hosted LiteLLM proxy with a database and virtual keys handed to many people or systems:** do all of it, upgrade, check, and rotate on any finding. Your exposure grows with every key outstanding, whatever its permissions.

**Teams running LiteLLM only as a Python library inside one application, with no proxy server:** these advisories are about the proxy. Upgrade on your normal schedule.

**Anyone whose proxy is reachable from the internet:** three of the five need no virtual key at all, so treat this as urgent even if you trust every key holder.

Today, check the LiteLLM version on every proxy you operate (the container image tag, or `pip show litellm`), and for any that is not on 1.108.33, 1.112.9, 1.113.7 or 1.114.1 or later in its line, pull the list of `proxy_admin` users and confirm each one by name.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of a full New Yorker cover by Christoph Niemann or a rich Tom Gauld panel, photographic-painterly framing, not photorealistic. A light-oak customs-style inspection counter runs diagonally from lower left to upper right across a quiet late-afternoon workshop. In the foreground a sleek brushed-aluminum robot with a matte-black body and a single round sage-green LED eye is mid-motion, stamping one parcel as cleared while its other hand reaches for the next parcel on a short conveyor; the parcel it just cleared slides past it toward a back room, and through a half-open doorway a second matte-black robot is already unpacking that parcel, lifting out a heavy slate-gray master key on an oxblood tag. Three states visible at once: parcels waiting on the conveyor, one being stamped, one being opened behind the door. In the midground, a wall rack of many small numbered key tags in sage green, one hook empty, and a tall matte-black server cabinet with a faint oxblood status light. Background: a window with cool daylight and a corkboard of pinned index cards in soft focus. Foreground details: a coffee mug catching lamp light, an open ledger, a rubber stamp and ink pad, a small potted plant. Warm 3200K desk-lamp glow from the upper left, cool 5600K window and screen light from the right. Palette warm white, light oak, slate gray, sage green and oxblood accents. Mood sharp, deliberate, quiet, watchful, slightly tired but alert. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
A LiteLLM virtual key scoped to one model could read the proxy's master key. Upgrading closes the bug. Any admin account an attacker made through it stays until you find it.

Full piece linked in bio.

#litellm #aisecurity #apikeys #devsecops #llmops #incidentresponse
-->
