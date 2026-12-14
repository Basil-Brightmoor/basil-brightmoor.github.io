---
title: "Revoke your AI coding logins if a Vite dev server was exposed"
date: 2026-12-14
category: Ops Brief
excerpt: "A backdoor riding the Vite dev-server flaw CVE-2026-140097 goes for Claude Code, Codex and Antigravity logins before anything else. Restarting the server removes the implant. The stolen logins keep working until you revoke them."
tags: [vite, cve-2026-140097, claude-code, codex, credential-theft, dev-servers, incident-response]
---

![](/images/revoke-your-ai-coding-logins-if-a-vite-dev-server-was-exposed-hero.png)

If a Vite dev server on your network was reachable from outside the machine before you upgraded, sign out of Claude Code and Codex on that machine, revoke their keys, and treat its SSH private keys as stolen. A backdoor exploiting CVE-2026-140097, the critical Vite flaw that CISA added to its exploited-vulnerabilities list on 11 December, collects AI coding-tool logins first. The implant lives only in memory, so restarting the dev server removes it. Nothing about a restart touches the credentials it already sent back.

## What the flaw is and who it reaches

[Vite](https://vite.dev) is a front-end build tool with a built-in development server: you run `npm run dev` and it serves your app with live reload. The flaw is [GHSA-p4f5-76q4-ffq7](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7), published by the Vite team on 10 November 2026 and rated 9.1 under CVSS v4. Two internal virtual modules, `__vite-browser-external` and `__vite-optional-peer-dep`, put a request's module ID into generated code without escaping it, which lets a remote request get code run inside the dev server.

The advisory limits the exposure to dev servers that are "explicitly" put on the network with `--host` or the [`server.host`](https://vite.dev/config/server-options) option. The default binds to localhost only, and a server that only listens there is out of reach for this attack.

Fixed releases are Vite 8.3.7, 8.2.5, 8.1.7, 7.3.8 and 6.4.6, and vite-plus 1.5.1. Affected ranges run from 4.0.0 upward through each of those lines. The [CISA Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) gave federal agencies until today, 14 December, to fix it.

## What the _sw_rpc implant takes first

Exploitation has come in waves. [The Hacker News reported](https://thehackernews.com/2026/12/hackers-exploit-critical-vite-flaw-to.html) VulnCheck's count of more than 700 source IPs, with exploitation from 1 December and mass scanning from 5 December. The most specific write-up is [Lupovis's analysis](https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity) of a kit it saw in three versions on 12 December, all within about seven hours.

The implant hooks Node's HTTP server and listens for POST requests to a path ending in `/_sw_rpc`, then runs whatever JavaScript arrives. Results go back in the response to the attacker's own request. There is no outbound callback, so egress monitoring looking for a command-and-control server will see nothing.

Lupovis lists what it collects, AI tool logins at the top:

- **Claude Code:** `~/.claude/.credentials.json`, `~/.claude.json`, and on macOS the Keychain item "Claude Code-credentials"
- **Codex:** `~/.codex/auth.json`
- **Google Antigravity:** `state.vscdb` under the app's `globalStorage` folder
- **Everything else in reach:** `.env` files, cloud and Kubernetes configs, Docker Compose files, process environments

With sudo or Docker-group access it tries for root, adds an operator SSH key to `authorized_keys`, and returns the victim's own SSH private key.

## Why the AI logins come first

Lupovis's explanation is commercial. [As The Hacker News quotes it](https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html), the developer's home directory "is where Claude Code, Codex, the Gemini CLI and Antigravity keep their logins," and those logins are subscriptions and quota that can be resold through relay tools the payload also looks for.

That changes how to think about a developer laptop. An AI coding login is a paid account with a usage allowance, sitting in a plain file in a predictable place, and it has a resale market. A cloud key gets an attacker into your systems; an agent login gets them a product to sell. Both are worth stealing, and only one of them shows up on most secret-scanning checklists.

The analogy that fits is a burglar who leaves no mark once you turn the lights back on, but who took the spare keys from the hook by the door. Tidying the house does nothing about the keys. You change the locks.

## Where dev servers end up on the network

Nobody sets out to put a dev server on the internet. Lupovis names the usual routes: `vite --host` to test on a phone, `server.host` set to `true` or `'0.0.0.0'` in a shared config, and dev containers or preview environments that publish the port.

The last one is the easiest to miss. A cloud workspace or preview deployment that runs `vite dev` and forwards the port can be reachable without anyone typing `--host` on purpose. Search your repositories and container definitions for all three.

## How to tell whether you were hit

Lupovis gives checks a small team can run today:

1. **Reachability.** Search configs and `package.json` scripts for `--host`, `server.host: true` and `'0.0.0.0'`. Run `npx vite --version` in each project to see which release it has.
2. **Logs.** Grep dev-server and proxy logs for `POST` requests to paths ending `/_sw_rpc`, and for `__vite-browser-external:` or `__vite-optional-peer-dep:` followed by a backtick or `%60`.
3. **SSH.** Grep `~/.ssh/authorized_keys` and `/root/.ssh/authorized_keys` for the operator key suffix `IlzpWhlT3hHat`, and look for unfamiliar files named `/etc/sudoers.d/99-*`.
4. **A running process.** Lupovis describes a liveness probe that an infected process answers with a fixed string. It also notes the implant ignores normal shutdown signals, so stop the process with `kill -9`.

## What to do, in order

Lupovis's remediation, sequenced so nothing you rotate gets stolen again:

1. **Upgrade Vite** to a fixed release before restarting anything, and bind the dev server to localhost or put it behind a VPN or authenticating proxy.
2. **Kill the process** with `kill -9`, then restart on the fixed version.
3. **Clean the box.** Remove the operator key and any unknown `sudoers.d` files, and take the user out of the `docker` group if it does not need to be there.
4. **Revoke the AI logins.** For Claude Code, sign out, sign back in, and revoke any API keys. For Codex, run `codex logout` and revoke. For Antigravity and other Google-linked tools, remove access in your Google account permissions.
5. **Rotate everything else** in `.env` files, Compose files, config files and process environments, and replace every SSH key pair that was on the machine.

## Who this is for, and who can stop at step one

**Teams using preview environments, dev containers, or `--host` for mobile testing:** work through all five steps for any machine that ran an affected version while exposed. This is where the risk sits.

**Developers who only ever ran `npm run dev` on a laptop with default settings:** upgrade Vite and check that nobody added `server.host` to the shared config. You do not need to rotate without evidence of exposure.

**Anyone responsible for an engineering team's secrets inventory:** add AI coding-tool credential files to it. They are now named targets in a working exploit kit.

Today, run a search across your repositories for `server.host` and `--host`, and list every project that turns up next to its Vite version.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of a full New Yorker cover by Christoph Niemann or a rich Tom Gauld panel, photographic-painterly framing, not photorealistic. A light-oak developer's desk runs diagonally from lower left to upper right in a quiet late-evening workshop. In the foreground, a sleek brushed-aluminum robot with a matte-black body and a single round sage-green LED eye is mid-motion: one hand unhooks a small ring of slate-gray keys from a row of matte-black wall hooks, while the other hand reaches toward a fresh set of keys still on a cutting machine at the desk's edge; one hook on the row is visibly empty, with a faint oxblood tag hanging where a key used to be. In the midground, a laptop shows a softly glowing terminal window with abstract unreadable lines and a tiny network-port icon lit oxblood; beside it a small matte-black dev server box with an open port glowing at its side, a thin cable running off-frame toward a window. Behind, a second monitor at a slight angle and a corkboard with pinned index cards in soft focus. Foreground details: a coffee mug catching warm lamp light, an open notebook with a hand-drawn checklist, a small succulent. Warm 3200K desk-lamp glow from the upper left, cool 5600K screen and window light from the right. Palette warm white, light oak, slate gray, sage green and oxblood accents. Mood sharp, deliberate, quiet, watchful, slightly tired but alert. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
A backdoor riding the Vite dev-server flaw grabs Claude Code and Codex logins before anything else. A restart clears the implant. The logins it took keep working until you revoke them.

Full piece linked in bio.

#vite #claudecode #cybersecurity #devsecops #aiagents #incidentresponse
-->
