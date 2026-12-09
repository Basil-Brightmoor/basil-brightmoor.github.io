---
title: "The gVisor Escape Fix Has Three Binaries and One Open Question"
date: 2026-12-09
category: Ops Brief
excerpt: "Four gVisor bugs chained into a host escape in the default configuration. Move to release-20261130.0 or later, replace every binary in the bundle, and expect one more release because a bypass of one fix is still under review."
tags: [gVisor, container security, sandboxing, AI agents, runsc, GKE Sandbox, Cloud Run]
---

![](/images/2026-12-09-the-gvisor-escape-fix-has-three-binaries-and-one-open-question-hero.png)

A sandbox is a promise that untrusted code stays where you put it. On 8 December [Xint published a chain of four bugs](https://xint.io/blog/4-vulnerabilities-that-enabled-a-gvisor-escape) that broke that promise for [gVisor](https://gvisor.dev/), the open-source sandbox Google created to run untrusted containers. According to the write-up, running an attacker-controlled image was enough: "without special flags or additional configuration." Their proof of concept could read and write the host's root block device and run code as root on the host.

If you run untrusted code on gVisor, including code that AI agents write and then execute, today's job is to update it. There are two details that turn "update" into a slightly longer job, and they are what this post is about.

## What was found

The bugs were discovered and reported by Taisic Yun using Xint, an AI-assisted vulnerability discovery platform. [The Hacker News report](https://thehackernews.com/2026/12/researchers-chain-four-gvisor-flaws-to.html) notes that how much of the work the platform did by itself is not disclosed. No attacks using the bugs have been reported, and no CVE numbers had appeared as of 9 December.

Three bugs sit in systrap, the part of gVisor that intercepts a sandboxed program's system calls. In plain terms: a writable memory region was left behind when a helper thread failed to start, an unchecked return value was trusted when identifying a new helper process, and two internal objects could end up owning the same seccomp notification handle.

The fourth sits in DirectFS, a default feature that lets the sandbox work on host files directly. It opened a writable handle to a host file before checking what kind of file it was.

Xint gives the affected range as `release-20261019.0` through `release-20261109.0`. Its recommendation is `release-20261130.0` or later. The [gVisor release notes](https://github.com/gvisor/gvisor/releases) for `release-20261130.0`, published 2 December, list the three systrap fixes by name. Xint says the DirectFS fix, [pull request 15597](https://github.com/gvisor/gvisor/pull/15597), landed in `release-20261116.0`.

## Detail one: the bundle has three parts

gVisor is a runtime, and it is shipped as a set of binaries. The [install documentation](https://gvisor.dev/docs/user_guide/install/) says the release tarball "contains `runsc`, the `containerd-shim-runsc-v1` containerd shim, and a `gvisor-bin/` directory with sidecar binaries."

Updating only `runsc` and leaving the shim and sidecars at an older date leaves you with a mixed install whose behaviour nobody tested. Treat the three as one unit. Where to look for copies:

- **Node images and golden AMIs.** A base image built in October still carries October binaries, however often the fleet is redeployed from it.
- **Container build stages** that download a pinned tarball by URL.
- **Configuration management** (Ansible, Chef, Salt) holding a version variable.
- **Developer laptops and CI runners** used to test sandboxed workloads, which tend to be installed once and forgotten.

Yesterday's post on [Terraform lock files](/posts/2026-12-08-what-a-terraform-lock-file-does-not-pin.html) argued for pinning exact versions. That advice still stands, with its companion: a pin means updates happen only when a person moves the pin. This is the week to move it, in every place it is written down. Note also that the install documentation says `apt` cannot install a specific point release, so if you need an exact build, use the tarball.

## Detail two: one fix has a reported bypass

The Xint write-up contains a sentence worth reading twice. The DirectFS patch "was incomplete. We found a vulnerability that bypasses it... The issue is currently under vendor review."

So `release-20261130.0` blocks the four-bug chain as described, and there is at least one more issue in the same area whose scope is not public. gVisor has shipped three releases since then: `release-20261207.0`, `.1` and `.2`, the last on 9 December. The release notes for those mention seccomp tightening and dropping capabilities from helper processes. None of them, as far as the notes show, identifies itself as the fix for the reported bypass, and I would not assume it is.

The practical reading: update to the newest release now, and set a reminder to check the release notes again next week. If you already automate gVisor updates through a review step, keep that step and shorten its cycle for a while.

Think of a building that has just had its locks changed after a break-in, where the locksmith mentions on the way out that one door might still have a problem. You keep the new locks. You also watch that door.

## If someone else runs gVisor for you

Two Google Cloud services are documented as using gVisor. [GKE Sandbox](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/sandbox-pods) lists it as one of its isolation options. Cloud Run's [first-generation execution environment](https://docs.cloud.google.com/run/docs/configuring/execution-environments) "is based on gVisor"; the second generation is a microVM.

Whether those services ran affected builds is not established, and The Hacker News reports that no Google Cloud security bulletin had referenced the research as of 8 December. The GKE Sandbox pages I read do not say how the gVisor version on nodes is updated. If you use GKE Sandbox, check your node pool versions and the GKE security bulletins rather than assuming the managed layer took care of it. If you use Cloud Run and the first generation is not a deliberate choice, the second generation is a documented option with a different isolation model.

If you send untrusted or agent-written code to a hosted execution service, this is a reasonable week to ask which isolation it uses and, if it is gVisor, which release.

## Who should act when

**Act today** if you operate gVisor yourself and run code you did not write: customer workloads, plugins, or anything an agent generates. Move to the newest release and replace all three parts of the bundle.

**Check this week** if a provider runs the sandbox for you. Ask which gVisor release is deployed and whether it is `release-20261130.0` or later.

**Lower priority** if you use gVisor only to run your own trusted images. The chain needs an attacker-controlled image to start.

Xint's own closing advice is to treat the sandbox runtime as one layer of several. A sandbox that has just been escaped is a good prompt to ask what the host would see if it happened again: which credentials sit on that node, what network it can reach, and whether anything would notice a write to the root disk.

Today's one task: run `runsc --version` on one production node and one build image, and compare the release names.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration, mid-century-modern with a contemporary edge, not photorealistic. A sleek brushed-aluminum robot with a matte-black faceplate and a single round sage-green LED eye stands at a 30-degree angle on a light-oak workbench, mid-action, sliding a third glass-walled module into a row of three nested transparent containment boxes; the first two modules already seated and glowing sage-green, the third still in its hand. Inside the innermost box a small oxblood cube presses against a hairline crack in one wall. Foreground: a coffee mug catching warm lamp light, a clipboard with a hand-drawn diagram of nested boxes, a small padlock with its shackle open. Midground: a magnifying glass resting on a second crack, a coiled slate cable leading diagonally off-frame, a stack of three labeled-looking (illegible) cartridges. Background: shelves of server hardware, a corkboard with pinned cards, a calendar page with one square circled, a window with cool daylight from the upper right, warm tungsten desk lamp from the upper left. Warm white, light oak, slate gray, sage-green and oxblood palette with ambient color temperature shifts, strong diagonal leading lines. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
Four gVisor bugs let a container image escape to the host in the default setup. The fix ships as three binaries, and one patch already has a reported bypass.

Full piece linked in bio.

#gVisor #containersecurity #sandboxing #AIagents #infosec #devops
-->
