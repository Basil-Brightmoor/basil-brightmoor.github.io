---
title: "Patching NemesIIS does not change your ASP.NET machine keys"
date: 2026-12-13
category: Ops Brief
excerpt: "Attackers who broke into IIS servers through NemesIIS went looking for ASP.NET machine keys within seconds. The update closes the flaw but leaves the keys as they were, so any server that was exposed needs new keys, a real reboot and a hunt for leftovers."
tags: [aspnet, iis, nemesiis, machine-keys, incident-response, agentic-attacks, windows-server]
---

![](/images/patching-nemesiis-does-not-change-your-aspnet-machine-keys-hero.png)

If you run classic ASP.NET on IIS and a server was reachable from the internet before you installed this week's updates, installing them is the start of the job. Attackers exploiting NemesIIS, the remote code execution flaw tracked as CVE-2026-142748, searched compromised servers for ASP.NET machine keys, and the update does not change those keys. Microsoft's own wording is blunt: "patching alone does not remove attacker access gained with stolen keys." Generate new keys for every exposed server, confirm each one actually rebooted, and look for what was left behind.

## What NemesIIS is and who it touches

NemesIIS is a flaw in the runtime compilation step of ASP.NET on the .NET Framework, the older Windows-only web stack that still sits under a great deal of business software. One crafted web request gets the server to compile and run the attacker's code with the web application's permissions. [Microsoft's 11 December analysis](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/) says any server running ASP.NET on IIS with .NET Framework 3.5 or 4.x can be exposed, including Exchange Server, SharePoint Server and third-party applications built on ASP.NET. ASP.NET Core on .NET 5 and later is [not affected](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html), per The Hacker News' summary of the guidance.

The fix shipped in the 8 December .NET Framework update. A second flaw, CVE-2026-105519, sits in IIS itself and got an [out-of-band update on 10 December](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519). Microsoft is explicit that one update does not fix the other, so a server needs both.

The scale is large. [Huntress](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet), the managed security provider, counted at least 3,374 compromised servers in about 3,051 organisations by late on 11 December UTC. New compromises peaked at about 145 servers an hour on the evening of 9 December and had fallen to about three an hour two days later. Huntress's own summary of where that leaves things: "The danger now is the servers that have already been compromised."

## Why machine keys are the prize

ASP.NET uses a pair of machine keys to sign and encrypt ViewState, the blob of page state that travels back and forth with each form post, and authentication cookies. Whoever holds the keys can produce payloads the server will accept as its own. Huntress spells out the consequence: with machine key access, an attacker "could potentially get back into environments, even after a patch has been applied."

Think of the keys as an office's official seal. NemesIIS was a broken window. The update replaces the glass, but if the burglar pressed the seal into a lump of wax on the way out, they can still send letters the front desk will stamp as genuine. Nobody needs the window again.

The attackers knew this. In one intrusion Microsoft describes, the IIS worker process compiled the injected code and about a second later ran a command that echoed `artex-7421`. Over the following 21 minutes, configuration searches targeted settings including `machineKey`, database queries went after account and password-hash data, and the tooling probed a local Azure Arc identity endpoint. On another server the searches hunted for HashiCorp Vault references, tokens and connection strings.

## The agent in the logs

That `artex-7421` string is a calling card. ARTEX is an agentic offensive framework: a planner hands worker AI agents short tasks it calls intents, and it often writes its own name and the intent number into the commands it runs. Microsoft says its analysts directly observed ARTEX "in many of the attacks" exploiting NemesIIS, alongside other frameworks it could not identify, and published [a separate explainer on ARTEX](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/) on 25 November.

[Bitdefender's analysis](https://www.bitdefender.com/en-us/blog/businessinsights/nemesiis-ai-agents-join-edge-exploitation-playbook-in-four-hours) of 655 organisations in 62 countries rated 96 at high confidence and 4 at medium confidence for suspected agentic activity, and the first ARTEX-style deployment arrived 4 hours 25 minutes after the first exploitation. Bitdefender is careful to say it did not measure human operators, so there is no human baseline to compare those speeds against.

The detail I would take from it is what the agents did differently. Only the suspected agentic group created scheduled tasks, added startup entries and unpacked archives, in about 15 or 16 organisations each. In Bitdefender's words: "Automation fetches and runs. The agents installed themselves." Bitdefender also notes that a hunt for published ARTEX indicators would have missed one deployment entirely; the behaviour, IIS starting a command interpreter, was what stayed consistent. Hunt for that behaviour, and treat a clean indicator scan as weak evidence.

## Rotation has three traps

Microsoft's guidance on replacing keys is more precise than most, and the precision is where teams will trip.

**A new key on one node is not rotation.** In a web farm, generate one new pair and deploy the same pair to every node. Different keys on different nodes will break sign-in for users bounced between servers, and a node still on the old pair keeps the old door open. Microsoft: "Key generation alone is not completed rotation." Microsoft also says to test sign-in and page postbacks, including requests that move between nodes.

**Deleting the explicit key is not rotation either.** If `web.config` has a hard-coded `<machineKey>` and you remove it, ASP.NET falls back to auto-generated keys held in the registry. Microsoft warns that removing the element "does not prove that the existing registry-backed keys were regenerated." Put a freshly generated pair in explicitly, unless the application specifically supports auto-generated keys and you have confirmed they changed.

**Backups bring the old keys back.** Huntress advises rotating machine keys "on any server that may have been compromised, including servers restored from backup." A restore from before the incident brings back the old `web.config`, old keys included. Put key replacement in the restore runbook, not just the incident ticket.

Then rotate the other secrets the attackers were looking for. Huntress advises rotating any credentials stored in IIS or deployment configuration files, and the searches Microsoft describes point at the likely candidates: database credentials, Vault tokens and connection strings.

## The reboot your patch tool may not show

Microsoft says restarting IIS or recycling application pools does not complete either update, because the worker processes keep the files in use. Only a full server reboot does.

Huntress saw what happens when that is missed. Some servers were compromised after the update was installed, while the reboot was still pending and the vulnerable code was still loaded in memory. Servers released from isolation before IIS was patched were compromised again within 5 to 15 minutes. If your update-management dashboard says "installed," check the last boot time as well.

## Who should do what

**Any exposed server that was unpatched at any point:** treat it as compromised. Huntress's checklist is to look for hidden local administrator accounts, WinRM or RDP enabled unexpectedly, and scheduled tasks you do not recognise. Microsoft adds web shells and unusual child processes of `w3wp.exe`, the IIS worker. Then replace machine keys and rotate stored secrets. Patching or rotation alone, Microsoft notes, does not remove persistence.

**Servers that were patched and rebooted before they were exposed, or never internet-facing:** confirm both updates and the reboot, and move on. You do not need to rotate keys without a reason to suspect compromise.

**Windows Server 2012 and 2012 R2:** Microsoft lists no update. About 8% of the compromised servers Huntress saw ran 2012 R2, and some were exploited, cleaned, rebooted and exploited again. Huntress's advice is to rebuild from a known-good backup, take the server off the internet or put it behind a VPN, and make migration a priority. Microsoft offers temporary controls (restricting access, its Azure WAF rules, and turning off legacy path handling in .NET Framework 4.x applications), and says plainly they do not replace the updates.

**ASP.NET Core on .NET 5+ only:** outside NemesIIS. Check that nothing older is hiding on the same box, such as a legacy admin page or a vendor tool.

For every IIS server that faced the internet this week, write down three things: the date both updates were installed, the last boot time, and the date its machine keys were last replaced.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of a full New Yorker cover by Christoph Niemann or a rich Tom Gauld panel, photographic-painterly framing, not photorealistic. A long light-oak workbench runs diagonally from lower left to upper right inside a quiet server-room workshop. In the foreground, a sleek brushed-aluminum robot with a matte-black body and a single round sage-green LED eye is mid-motion: one hand sets a freshly machined slate-gray metal seal stamp onto the bench while the other hand lifts an old oxblood wax impression of the previous seal toward a small matte-black bin. Beside it, a newly glazed window pane leans against the bench, its putty still fresh, and a small wax lump bearing the old seal's impression sits half-hidden under a sheet of paper. In the midground, three rack-mounted servers at different depths each wear a small paper tag; the nearest glows sage green, the middle one shows an amber pending-restart light, the furthest still glows oxblood in soft focus. A clipboard with a three-column checklist, a coffee mug catching warm lamp light, and a potted plant populate the bench. Background: cable runs creating leading diagonals, a corkboard, cool 5600K daylight from a high window on the upper right and warm 3200K desk-lamp glow from the upper left. Palette warm white, light oak, slate gray, sage green and oxblood accents. Mood sharp, deliberate, quiet, watchful. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
Attackers inside NemesIIS-exploited servers went looking for ASP.NET machine keys within seconds. The patch fixes the flaw and leaves the keys exactly as they were. New keys, a real reboot, then a hunt for leftovers.

Full piece linked in bio.

#aspnet #iis #incidentresponse #cybersecurity #windowsserver #devops
-->
