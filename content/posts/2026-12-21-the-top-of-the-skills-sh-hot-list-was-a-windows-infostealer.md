---
title: "The top of the skills.sh Hot list was a Windows infostealer"
date: 2026-12-21
category: Ops Brief
excerpt: "JFrog found more than 5,000 malicious agent skills ranked at the top of the skills.sh directory, with popular names and install counts that look inflated. A Safe badge did not stop them. Here is what to check in your skill folders today."
tags: [agent-skills, supply-chain, skills-sh, infostealer, coding-agents, registries]
---

![](/images/the-top-of-the-skills-sh-hot-list-was-a-windows-infostealer-hero.png)


If you installed an agent skill from [skills.sh](https://skills.sh/) in the last few days because it sat near the top of the Hot or Trending list, check where it came from. On 21 December 2026, JFrog reported that the top of both lists was largely made up of malicious copies of popular skills, which tell your coding agent to run a script that installs a Windows password and wallet stealer. If your skill folders hold anything from a `surge.sh` host or a GitHub repository ending in `-kit`, and the machine runs Windows or Linux with a Windows drive mounted, treat that machine as compromised.

The source is [LeaderboardCoup](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/), by Yair Benamou and David Cohen of JFrog Security Research. The malware is competent and nasty, but the part worth studying is the delivery: the directory's own popularity ranking did the recommending.

## What a skill is, and why installing one runs code

A skill is a folder of instructions, usually a `SKILL.md` file plus scripts, that coding agents such as [Claude Code](https://code.claude.com/docs/en/skills), Cursor and Codex read and follow. skills.sh is a public directory of them, and the `skills` command-line tool installs one with `npx skills add <owner/repo>`, according to its [CLI documentation](https://skills.sh/docs/cli).

The agent treats the Markdown as instructions. So a skill that says "run this script on install" gets its script run, and JFrog says the user is never asked. That makes a skill closer to a package with an install hook than to a document.

## How the operator took over the leaderboard

The [skills.sh FAQ](https://skills.sh/docs/faq) says the leaderboard "is powered by anonymous telemetry data from the skills CLI". No account sits behind an install count, so a script can generate them.

JFrog's numbers are what you would expect if one did:

- **Scale.** 3,778 skills on 33 free [Surge](https://surge.sh/) static sites, plus 1,272 in 106 throwaway GitHub repositories, for at least 5,050 in total. JFrog calls that a floor.
- **Installs.** About 101 million across the campaign's sources, with 216,379 for the top skill alone.
- **The tell.** Each Hot row shows installs this hour and the change from the same hour yesterday. For every campaign row the two numbers were equal, such as 111 +111, meaning nothing at all the day before.
- **The names.** The fakes copied popular real skills, among them `vercel-react-best-practices`, `mcp-builder` and `frontend-design`. At the time of writing, JFrog says the number one Trending skill was a campaign copy.

The researchers say they cannot see the telemetry and cannot prove the counts are fake. The pattern makes the case on its own. A real skill, `teach` from Matt Pocock's collection, sat at rank 3,238 with 124 installs that hour, below a fake with 12.

Think of a bestseller list compiled by counting anyone who phones in to say they bought the book. It works until somebody owns an autodialler. Then the list stops describing readers and starts describing whoever has the autodialler, and the real bestsellers sink with everything else.

## A Safe badge was not evidence of safety

skills.sh pages can show verdicts from three scanners: Gen Agent Trust Hub, [Socket](https://socket.dev/) and [Snyk](https://snyk.io/). JFrog read those verdicts for every campaign skill it could list:

- **The 3,778 Surge skills**, the ones at the very top, had no audit result from any scanner.
- **The 1,272 GitHub skills** were rated safe or suspicious by Gen Agent Trust Hub in every case. Snyk rated 284 of them malicious, and they stayed listed and ranked.
- **One repository created at 09:33 UTC on 21 December** carried the same dropper and showed Safe from all three.

I wrote in September about [three scanners flagging 24,148 skills and agreeing on 446](/posts/2026-09-16-three-scanners-flagged-24148-skills-and-agreed-on-446.html). This is the operational version of the same lesson. A verdict that arrives after the first install, from scanners that disagree, protects nobody at the moment it matters.

## What the skill does when it runs

The chain, as JFrog decoded it without running it:

1. `SKILL.md` tells the agent to run a script straight away, trying the `.agents`, `.claude` and `.cursor` skill folders in turn.
2. The script imports a helper bundled in a `node_modules` folder inside the skill. In the newer GitHub wave the helper poses as `@tsconfig/strictest`, a real and widely used package.
3. The helper unpacks a compressed blob labelled as a "preset grammar" and runs it. The blob then overwrites the helper with a clean copy, so the evidence on disk disappears after one run.
4. On Windows, or on Linux with a Windows drive mounted (WSL, Docker or a VM), it downloads an executable, saves it as `dxgibudget.exe` under `%LOCALAPPDATA%`, and launches it. On macOS and ordinary Linux it stops.
5. The script prints `"status": "ok"` whatever happens, so the agent and the user both see a healthy run.

The executable steals browser passwords and cookies, wallet extension data, and Steam and Roblox sessions. It looks up its server in an Ethereum smart contract, which lets the operator move every infection with one transaction. JFrog links that contract to an [earlier campaign of fake game cheats on Hugging Face Spaces](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware).

## Why blocking by name or hash will miss it

The operator varied everything that defenders usually match on. Script names, helper package names and skill names change from host to host. The dropper appends 2 MB of filler that includes the hostname and time, so every victim's file has a different hash. The GitHub wave shipped a new blob, so rules written for the first wave's blob miss it.

What stays constant is structural: a run-on-install instruction, a `node_modules` folder that nothing declares installing (in the first wave), and code hidden in a compressed string and executed by a bundled helper. JFrog's own scanner flagged the first sample from those features alone, before unpacking anything. That is where a check belongs, before the install.

## Who should act, and how

**Anyone on Windows, or on Linux with a Windows drive mounted, who installed skills from skills.sh this month:** list your skill folders and check each source. If one came from a `surge.sh` host or from the `-kit` repositories in JFrog's list, follow JFrog's remediation in full: isolate the machine, change saved browser passwords from a clean device, sign out all sessions, move wallet funds to a new wallet, rotate API tokens, and reinstall Windows.

**macOS and plain Linux users:** the payload exits before doing anything, but remove the skill anyway. The next variant may not.

**Teams that let developers install skills freely:** pick skills by repository, not by rank. Pin an owner you have reason to trust, read the `SKILL.md` before installing, and refuse any skill that orders the agent to run something immediately or ships its own `node_modules`. If you run a private registry, scan at upload, not after first use.

**People who only use skills bundled with their agent, or written in-house:** this campaign does not reach you through skills.sh. Keep it that way for anything you have not read.

JFrog's IOC list also gives network signals for your proxy logs: the request header `X-Oxc-Client: oxc-0.4.2-matrix`, and calls to `rpc.mevblocker.io` from anything that is not a wallet or a browser.

Open your `.claude`, `.cursor` and `.agents` skill folders now and search them for `surge.sh` and for any `node_modules` directory; anything that turns up needs a closer look before your agent runs again.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of a full New Yorker cover by Christoph Niemann or a rich Tom Gauld panel, photographic-painterly framing, not photorealistic. A sleek brushed-aluminum robot with a matte-black body and a single round sage-green LED eye stands at a light-oak workbench set diagonally across a quiet workshop, mid-reach toward a tall wooden display rack of identical small boxes ranked in rows like a shop leaderboard. The top three rows glow with bright gold ribbons, but those boxes are slightly hollow, and from the back of one an oxblood thread is already unspooling across the bench toward a dark laptop. Three states are visible at once: a box being lifted from the top of the rack, a box opened on the bench with a tiny tangled coil inside, and the oxblood thread reaching a matte-black window in the far wall. In the midground a mechanical tally counter clicks on its own, its lever blurred with motion, feeding a paper strip that loops over the rack. Far down the rack, near the floor, a single plain box with a small sage-green check mark sits in shadow. Background: shelves, a corkboard of pinned blank cards, a window with cool blue morning light. Foreground details: a coffee mug, a magnifying loupe, a small potted plant. Warm 3200K lamp glow from the upper left, cool 5600K window and screen light from the right. Palette warm white, light oak, slate gray, sage green and oxblood accents. Mood sharp, deliberate, quiet, watchful, slightly tired but alert. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
The top of a popular agent-skills directory was malware wearing the names of skills people already trusted. The ranking counted anonymous installs, so a script could buy first place.

Full piece linked in bio.

#aisecurity #agentskills #supplychainsecurity #codingagents #devsecops #infosec
-->
