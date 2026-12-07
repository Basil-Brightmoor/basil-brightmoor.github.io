---
title: "Update TeamViewer to 15.84.7, Then Find the Copies Nobody Manages"
date: 2026-12-07
category: Ops Brief
excerpt: "TeamViewer disclosed a CVSS 10.0 chain that could run code on a device over the network. Update desktop clients to 15.84.7 today, or stop the service until you can. No exploitation is indicated."
tags: [TeamViewer, remote access, CVE-2026-125690, patching, asset inventory, security advisory]
---

![](/images/2026-12-07-update-teamviewer-to-15-84-7-and-find-the-copies-nobody-manages-hero.png)

TeamViewer, the remote access tool many help desks use to reach other people's machines, published [a critical security bulletin](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) today. A chain of flaws could let an attacker run code on an affected device over a network, and the severity score is 10.0 out of 10. Update desktop clients to 15.84.7 now. Where you cannot, stop the TeamViewer applications and services until you can.

## What the bulletin says

The identifier is CVE-2026-125690. The affected products are TeamViewer Remote, Tensor and ONE. TeamViewer DEX, Frontline and Engage are listed as not affected.

The [CVSS](https://www.first.org/cvss/) string, the industry's shorthand for how a flaw can be attacked, reads as network reachable, low complexity, no account needed and no action by the user. TeamViewer is withholding the technical details and says they will follow in a later update to the bulletin.

The company says the report came through its bug bounty program and that there is no indication of exploitation. [The Hacker News reports](https://thehackernews.com/2026/12/teamviewer-warns-of-critical-cvss-100.html) that an independent researcher sent it on 4 December.

## The version numbers to check

The bulletin gives fixed versions and does not spell out the affected ranges. Treat anything below the fixed number on its line as needing the update.

- **Current desktop clients** (full client, Host, QuickSupport on Windows, Linux and macOS, plus Portable and Windows ARM): 15.84.7.
- **Windows 7 and 8 builds** on the 15.64 line: 15.64.12.
- **Version 14.7** on any desktop platform: 14.7.48883.
- **Version 13.2**: 13.2.36233 on Windows, 13.2.154025 on Linux, 13.2.154024 on macOS.

Mobile apps have their own numbers. QuickSupport is fixed at 15.84.325 on Android and 15.84.419 on iOS, and Android Host at 15.84.326. The table also covers the Assist AR apps and the Android SDK, so developers who embed TeamViewer in their own app have a rebuild to ship.

For the older 13.2 and 14.7 full clients, the bulletin says the fix arrives through the in-product update only. Plan on opening the application, since a fresh download may not be the route.

## What the server-side restriction covers

TeamViewer has also acted on its own side. In its words, affected devices "will only accept connections from partners that have successfully connected to them before." New connection partners work again after the update.

That is a useful brake, and the company says plainly that it does not replace the update. My reading, which the bulletin does not discuss: the restriction sorts callers by history. A partner that has connected before is still accepted, so a technician's laptop that was itself compromised would sit inside the allowed set. With no technical detail published, I cannot tell you whether that path works.

Think of a building that locks the front door to strangers but still honors every key cut last year. It helps a great deal, and you would still want to change the faulty lock.

## The copies your update policy misses

For managed devices, TeamViewer advises an update policy that checks daily, and automatic updates generally. Turn those on. Then ask which copies the policy cannot see.

QuickSupport and Portable are built to run without a normal installation. That is their charm: someone downloads a file, reads out an ID, and help arrives. It also means the file may still be sitting in a Downloads folder, outside the software inventory.

Places worth looking:

- Downloads folders and desktops, for QuickSupport files saved after an old support call.
- Shared drives and USB sticks in the help desk kit that carry the Portable version.
- Unattended machines with Host: point of sale terminals, lab PCs, signage, the server in the cupboard.
- Phones and tablets with QuickSupport or Host installed.
- Vendors who connect into your equipment with their own TeamViewer setup. Ask them for their version number in writing.

On Windows, `winget list --name TeamViewer` is a quick first look at installed copies on one machine. It will not find a loose executable, so search the file system for those.

## If you cannot update today

The bulletin's fallback is to stop the TeamViewer applications and services on affected devices until the update is applied. For an unattended machine that you only reach through TeamViewer, update first or arrange another way in before you stop it. Otherwise you will be driving to the cupboard.

**Act today** if you run Host on unattended machines or let outside vendors connect with it. **Act this week at the latest** if you have an occasional QuickSupport copy on a laptop: delete it, and download a fresh one when you next need help. **Skip this** if your only TeamViewer products are DEX, Frontline or Engage.

Watch the bulletin for the promised technical details. Once they are public, anyone still on an old version is easier to target.

Today's one task: open your TeamViewer device list, sort by version, and then walk the list of places above for the copies that are not in it.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration, mid-century-modern with a contemporary edge, not photorealistic. A sleek brushed-aluminum robot with a matte-black faceplate and a single round sage-green LED eye leans diagonally across a light-oak help desk, lifting a forgotten USB stick out of a half-open drawer with one hand while the other rests on a laptop showing a partly filled progress bar. Midground: a small point-of-sale terminal, a phone and a mini PC connected by oxblood cables, two with sage-green status lights and one dark. Background: a half-open cupboard with an old server blinking inside, shelves, and a window with cool daylight from the upper right, warm tungsten lamp glow from the upper left. Foreground: a clipboard with a hand-drawn inventory list, some boxes ticked, and a coffee mug going cold. Warm white, light oak, slate gray, sage-green and oxblood palette with ambient color temperature shifts, strong diagonal leading lines. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
TeamViewer just disclosed a 10.0 flaw. Your update policy covers the copies it knows about, so go look for the QuickSupport file left over from last spring's support call.

Full piece linked in bio.

#TeamViewer #cybersecurity #sysadmin #patchmanagement #infosec
-->
