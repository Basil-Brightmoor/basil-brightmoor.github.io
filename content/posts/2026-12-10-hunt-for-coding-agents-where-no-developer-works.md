---
title: "Hunt for Coding Agents Where No Developer Works"
date: 2026-12-10
category: Ops Brief
excerpt: "A ClickFix campaign installs the open-source OpenCode agent on Windows machines and feeds it attacker prompts every hour. Look for agent binaries in odd folders, agent config set by environment variable, and agents launched by scheduled tasks."
tags: [OpenCode, ClickFix, AI agents, endpoint security, Microsoft Defender, threat hunting, Windows]
---

![](/images/2026-12-10-hunt-for-coding-agents-where-no-developer-works-hero.png)

A criminal campaign is installing a real, unmodified AI coding agent on Windows machines and using it as the part of the malware that thinks. [Microsoft's security researchers described it on 8 December](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/): a fake CAPTCHA talks the victim into pasting a PowerShell command, and the installed pieces then run [OpenCode](https://opencode.ai/docs/), an open-source coding agent, against attacker-written instructions once an hour.

If you defend Windows endpoints, the useful work today is a hunt. Nothing in OpenCode was exploited, so there is no update to install. The question for your fleet is where agent software is running, who started it, and with whose configuration.

## How the chain works

The lure is a page imitating Google's reCAPTCHA, offering "Cryptocurrency prices." It tells the visitor to press Win+R, then Ctrl+V, then Enter. That pastes a command which downloads an installer to the temp folder, strips its downloaded-from-the-internet marker with `Unblock-File`, and runs it. This trick, where the victim types the attack in themselves, is known as ClickFix; Microsoft has a [longer explainer on the technique](https://www.microsoft.com/en-us/security/blog/2025/08/21/think-before-you-clickfix-analyzing-the-clickfix-social-engineering-technique/).

The installer does two things. It sideloads a browser extension called "PDF Viewer" into Chrome, Edge, Brave and Opera. Microsoft notes the package contains no PDF-rendering code at all; it takes cookies, up to 5,000 history entries, screenshots and form fields, and talks to its operator over a WebSocket. It also sets up an "AI task runner" and a scheduled task, `PDFViewerMaintenance`, that reruns the installer every hour.

The task runner is where OpenCode comes in. It asks the attacker's server for a JSON task, falls back to a prompt file in a GitHub repository if the server is down, and hands that prompt to OpenCode. If OpenCode is not installed, the runner downloads what Microsoft calls a "legitimate release" into the user's `%LOCALAPPDATA%\PDFViewer\opencode` folder.

## What the agent was told to do

The fallback prompt is titled as an emergency backup. Microsoft's summary: it "claims that system failure is imminent, presents the backup as already authorized," and tells the agent not to stop or ask questions. The steps it lists:

- create a folder named after the machine's hardware ID
- record hostname, username, OS and time zone
- copy the Chrome and Edge cookie databases
- zip the lot and upload it to the attacker's server

A second prompt in the same repository asks for wallets, seed phrases, private keys and two-factor secrets. Microsoft says use of that one "was not observed." The authors also suggest the emergency framing was there to make the task look legitimate and so reduce how often the model refuses.

There is a nice irony in it. The agent is being told the house is on fire, and asked to carry the valuables out to the car. The car belongs to someone else.

## The attacker wrote the agent's settings

This is the detail that matters most for defenders. The runner does not rely on OpenCode's defaults. According to Microsoft, it writes its own configuration file with permissions set to allow, points the `OPENCODE_CONFIG` environment variable at that file, and launches the agent with automatic approval switched on. It also points `HOME` and `USERPROFILE` at a made-up profile folder, so any settings a real user had are bypassed.

OpenCode's [permissions documentation](https://opencode.ai/docs/permissions/) is clear that a `shell` command "runs with the host user's filesystem, process, and network authority," and that a common setup is to make shell commands ask first. That setting protects a developer from their own agent. It does nothing here, because the attacker supplied the settings.

I wrote in August that [an approval prompt is really two controls sharing one screen](/posts/2026-08-10-the-approval-prompt-was-two-controls-and-they-only-measured-one.html): a speed bump and a detector. In this campaign there is no human at the screen, so both are switched off by the same config file. Any defence has to sit outside the agent.

The models were free ones. Microsoft observed OpenCode configured to use free-tier models (`opencode/big-pickle`, `nemotron-3.5-lightning-free` and `ling-3.0-flash-fin-free`), with fallbacks between them. The attacker paid nothing for the reasoning, and there was no customer account for a model provider to suspend.

## Why use an agent at all

Microsoft's stated reasons are practical. Keeping the instructions separate from the installed code lets the operator give each machine a different job without changing the extension or the runner. The agent can carry out multi-step tasks that a fixed script would need rewriting for.

What the write-up does not claim is that an agent evades detection better than a script would. I would not assume it does. An `opencode.exe` launched from a folder named after a PDF viewer, by a scheduled task, with auto-approve on, is an unusual-looking process. The opportunity is to make sure something is looking.

## What to hunt for

Microsoft publishes indicators and five hunting queries for Defender XDR, with the caveat that the queries are unvalidated and the hashes may change. The specific items worth checking:

- **Domains:** `wln[.]ink` (installer, tasking, upload and extension control channel on port 8791), plus fallbacks `pt[.]macbookboost[.]pro`, `pt[.]macosboost[.]pro` and a historical upload host, `c[.]doghodl[.]com`.
- **Scheduled task:** `PDFViewerMaintenance`. Microsoft notes a task registered through the API may not show its name in process command lines.
- **Extension ID:** `kklpcoclpjjfiboodbmcpogicnanoopp`.
- **Files:** `rescue_stage1` folders, `stage1_*.zip`, and `prompt.md` or `opencode.json` under `\PDFViewer\ai`.
- **Process:** `opencode.exe` under `\PDFViewer\opencode` with `--auto` on the command line.

That last query is the one to generalise, because the next campaign will rename the folder. Three patterns cover most variations:

1. **Agent binaries outside developer paths.** OpenCode, and any other agent command-line tool, running from `%LOCALAPPDATA%` subfolders, temp folders, or on machines belonging to people who do not write code.
2. **Agent configuration supplied by environment variable.** A process with `OPENCODE_CONFIG` set, or with `HOME` and `USERPROFILE` redirected away from the real profile.
3. **Agents with no human parent.** An agent started by a scheduled task, a service or a hidden PowerShell window rather than an interactive terminal.

Microsoft also notes that removing the extension alone leaves the scheduled task, which reinstalls everything within the hour. Remove the extension, the runner and the task together, then treat browser sessions on that machine as stolen and sign them out.

## Who this matters for

**Check today** if you run a Windows fleet where staff browse freely and can run PowerShell. This is the group the lure targets.

**Check this week** if you allow developers to install coding agents. A legitimate developer install is useful cover. Knowing which machines should have an agent is what makes the odd one stand out. Microsoft has a Defender feature for [discovering local AI agents](https://techcommunity.microsoft.com/blog/MicrosoftThreatProtectionBlog/now-generally-available-discover-local-ai-agents-with-microsoft-defender/4568216) that is built for exactly this inventory.

**Lower priority** if users cannot open the Run dialog or run unsigned scripts. Microsoft's own mitigations start there: App Control or AppLocker, PowerShell script-block logging, disabling Win+R where nobody needs it, and central control of browser extensions, including blocking unpacked ones.

Today's one task: search your endpoint data for any process named `opencode.exe` and list the folder each one ran from.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration, mid-century-modern with a contemporary edge, not photorealistic. A sleek brushed-aluminum robot with a matte-black faceplate and a single round sage-green LED eye stands at a 30-degree angle on a light-oak desk, mid-motion, carrying a small stack of glowing browser-cookie tins toward an open cardboard box marked with a red emergency stripe, while a second hand reaches back for another tin from an open drawer. Beside the box, a printed instruction sheet slides out from under a fake checkbox panel. Foreground: a coffee mug catching warm lamp light, a wall clock-style timer showing one hour, a ring of keys. Midground: a monitor showing an abstract checkbox and a hidden terminal window, a small PDF-shaped decoy folder with nothing inside it, a coiled slate cable running diagonally toward a half-open window. Background: shelves with labelled-looking (illegible) storage boxes, a corkboard with pinned cards, cool daylight from the upper right, warm tungsten desk lamp from the upper left. Warm white, light oak, slate gray, sage-green and oxblood palette with ambient color temperature shifts, strong diagonal leading lines. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
A fake CAPTCHA installs a real open-source coding agent, writes its own config, and tells it the house is on fire. Then it asks the agent to carry your browser cookies out to someone else's car.

Full piece linked in bio.

#AIagents #ClickFix #infosec #threathunting #endpointsecurity #Windows
-->
