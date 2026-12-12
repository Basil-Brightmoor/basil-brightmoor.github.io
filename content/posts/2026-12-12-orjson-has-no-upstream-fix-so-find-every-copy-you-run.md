---
title: "orjson has no upstream fix, so find every copy you run"
date: 2026-12-12
category: Ops Brief
excerpt: "Trail of Bits disclosed critical bugs in orjson, a fast Python JSON library, and the maintainer has not shipped a fix. Home Assistant replaced it overnight. Here is how to find it in your own dependency tree and what to swap it for."
tags: [python, orjson, supply-chain, home-assistant, dependencies, json, vulnerability-management]
---

![](/images/orjson-has-no-upstream-fix-so-find-every-copy-you-run-hero.png)

On 10 December, Trail of Bits disclosed critical vulnerabilities in [orjson](https://github.com/ijl/orjson), a fast JSON library for Python, and stated plainly that "There is no patched upstream release of orjson." The bugs can let an attacker change what your application reads when it parses untrusted JSON, and can allow code execution when serializing untrusted data. If any Python service you run accepts JSON from outside, find out today whether orjson is in its dependency tree, including as a dependency of a dependency, and plan to swap it out rather than wait for an update.

Home Assistant, the open-source home automation platform, did exactly that the next day. Its [2026.12.2 release](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) replaces orjson with a fork, and Nabu Casa, the company behind its remote-access service, switched off remote access for every instance still on 2026.12.1 or older. That second move is the interesting one, and I will come back to it.

## What the bugs do

The [Trail of Bits write-up](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/), by Alexis Challande and William Tan of Trail of Bits and Predrag Gruevski of OpenAI, covers several issues. The one that should worry most web teams lives in a key-caching optimization orjson uses while parsing. It relies on a weak hash, and the authors show it can be used to "forge or rewrite JSON payloads," both within one parse and across separate parses in the same worker process.

Their two demonstrations make the stakes concrete. In the first, an attacker who controls part of a key name in a signed token gets a valid token that orjson reads as `"admin": True` while Python's standard `json` module reads the same bytes as `False`. In the second, one request poisons the worker's cache so that a later, unrelated request has a key read as `admin`.

Think of it as a cloakroom that tags coats by the first letter of the owner's surname. Hand in a coat with the right letter, and the next person to collect gets yours. The ticket looks fine; the lookup underneath it was never built to resist someone choosing their name.

## Which versions, and why downgrading will not help

Trail of Bits lists the latest release, 3.13.0, the whole 3.12.x and 3.11.x series, and releases back to at least 3.10.6 from July 2024 as affected. Their advice is explicit: "do not downgrade as a workaround," because older versions may be affected too.

Five CVE IDs have been assigned: CVE-2026-111182, CVE-2026-111186 and CVE-2026-111189 by OpenAI's CVE numbering authority, and CVE-2026-120505 and CVE-2026-120506 by [CERT/CC](https://kb.cert.org/vuls/id/691395). The post does not map each ID to a specific bug, so a scanner may flag them as a group.

The reach is wide. Trail of Bits counts about 3,000 packages that depend on orjson directly and 17,000 that depend on it indirectly, at about eight million downloads a day.

## Why there is no patch

The disclosure timeline in the appendix is the part every dependency owner should read. Trail of Bits found the issue on 25 July and emailed the maintainer on 6 August. orjson 3.12.0 shipped on 14 August without a fix. OpenAI found the same problems independently on 19 August and went to Seth Larson at the Python Software Foundation, who contacted the maintainer that day.

The maintainer replied once, on 26 August; the reply, per the post, "neither confirms the vulnerabilities nor shares a threat model." Larson set a 17 November advisory deadline. orjson 3.13.0 shipped on 7 October, again without fixes. CERT/CC opened its own case on 26 October and could not reach the maintainer either. The deadline passed, and the researchers published.

Nobody needed to act in bad faith for this to happen. One person controls the release of a library sitting under tens of thousands of packages, and the disclosure process has no lever to pull when that person stops answering. Your SBOM, the software bill of materials many teams now generate, will happily list orjson with a version number. It cannot tell you whether anyone is still shipping fixes for it.

## The options Trail of Bits gives you

Three, in their order of preference:

1. **Move to the standard library `json` module.** Often slower, but maintained with Python itself. If you adopted orjson for speed on a service that handles a few hundred requests a second, measure before assuming you still need it.
2. **Move to [jiter](https://pypi.org/project/jiter/),** a separate JSON parser on PyPI. The post's 11 December update switched this recommendation from pydantic_core to jiter itself.
3. **Use [meteorjson](https://github.com/trailofbits/meteorjson)** if you cannot rewrite call sites yet. It is a Trail of Bits fork that keeps the orjson 3.13 API and limits its changes to the security fixes. Swapping is `uv add meteorjson` and `uv remove orjson`, or `meteorjson>=3.12,<4` in a requirements file.

Meteorjson is for teams who need a fix this week. It is a poor long-term home: Trail of Bits commits to fixing confirmed security issues only until 31 May 2027 and says a handoff to another organisation is not guaranteed. Treat it as a bridge with a posted closing date, and put the migration to options 1 or 2 on a ticket now.

There is also an import-hook shim, installed as `meteorjson[orjson]`, which makes `import orjson` load the fork. The post warns it "can fail" in several cases. I would use it only to buy a day while you change the imports properly.

## Finding the copies you did not install

Direct dependencies are easy. The hard ones are the libraries that pull in orjson because they wanted fast serialization. Trail of Bits gives two commands:

```
uv tree --frozen --invert --package orjson
python3 -m pip show orjson | grep "Required-by: "
```

The first prints every path from your project down to orjson. The second lists the packages that require it in an installed environment. Run them against each service's lockfile or container image, since a development virtualenv may differ from what you deploy.

If you use conda, a reply on the [Python discussion thread](https://discuss.python.org/t/critical-unpatched-vulnerabilities-in-orjson/110563) notes that conda-forge now ships the meteorjson code under the orjson package name, so updating the environment picks up the fix. That is helpful, and it also means two machines both reporting "orjson" can be running different code. Record which channel each environment came from.

## What Home Assistant got right, and the copies it could not reach

Home Assistant shipped the fork in Core 2026.12.2 and the matching Supervisor release, and the same change went into Music Assistant and ESPHome. It says there is no evidence of exploitation in any instance.

The step worth copying is the server-side one. Nabu Casa disabled remote access through Home Assistant Link for unpatched versions and emailed users. An owner away from home can [re-enable it from their account page](https://account.nabucasa.com/) to start the update. A vendor that operates the path into your system closed that path for vulnerable versions, rather than publishing an advisory and hoping. If you run a hosted gateway, tunnel or relay in front of customer software, you have the same lever, and it is worth deciding in advance when you would pull it.

The release post gives update steps for Home Assistant OS and the container image. [LWN reports](https://lwn.net/Articles/1113166/) that no update appeared to be available for sites using the deprecated "core" or "supervised" install methods. Those owners are back to the commands above: find orjson in their own environment and swap it themselves.

## Who should act, and how fast

**Today:** anyone running a Python API, webhook receiver or worker that parses JSON from users, partners or the internet. William Woodruff, who posted the alert to the discussion thread, says systems that accept arbitrary JSON "are almost certainly vulnerable to them in some form."

**This week:** internal tools that only parse JSON your own services produce. The risk is lower, but the cache-poisoning example means one hostile request into a shared worker is enough, so check what else that worker handles.

**Plan, do not panic:** batch jobs reading files you generate yourself. Swap the library on the next maintenance pass and move on.

Run `uv tree --frozen --invert --package orjson` against each deployed service today, and write down every path it prints.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of a full New Yorker cover by Christoph Niemann or a rich Tom Gauld panel, photographic-painterly framing, not photorealistic. A long light-oak workbench runs diagonally across the frame from lower left to upper right. In the foreground, a sleek brushed-aluminum robot with a matte-black body and a single round sage-green LED eye is mid-motion, lifting one small slate-gray cartridge out of a tall rack of identical cartridges with one hand while its other hand reaches for a fresh sage-green replacement cartridge waiting on the bench. Several cartridges in the rack carry faint oxblood tags; three already-replaced ones glow softly sage green further along the rack in soft focus. In the midground, an unrolled paper chart shows a branching tree diagram drawn in pencil, with a few branches circled; a magnifying glass rests on it. Beside it, a cloakroom-style ticket board with numbered matte-black hooks, one hook holding the wrong coat. A coffee mug catches warm lamp light, a small potted plant, a clipboard half-visible at the bench edge. Background: shelves of labelled boxes and a corkboard in soft focus, cool 5600K daylight from a window on the upper right, warm 3200K desk-lamp glow from the upper left. Palette warm white, light oak, slate gray, sage green and oxblood accents. Mood sharp, deliberate, quiet, watchful. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
orjson, a fast JSON library under about 20,000 Python packages directly or indirectly, has critical bugs and no upstream fix. Home Assistant swapped it out in a day. Run one command and find out where yours is hiding.

Full piece linked in bio.

#python #supplychainsecurity #opensource #appsec #homeassistant #devops
-->
