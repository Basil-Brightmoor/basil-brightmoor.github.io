---
title: "Forgejo's Actions fix is out: upgrade, then rebuild the issue index"
date: 2026-12-23
category: Ops Brief
excerpt: "Forgejo 17.0.5 and 15.0.15 close a flaw that let a pull request run its author's workflow with your repository's secrets. After upgrading, there is one job to run by hand and some secrets to consider replacing."
tags: [forgejo, ci-cd, supply-chain, self-hosting, codeberg, security-patches]
---

![](/images/forgejos-actions-fix-is-out-upgrade-then-rebuild-the-issue-index-hero.png)

If you run your own [Forgejo](https://forgejo.org/) server, upgrade to [17.0.5 or 15.0.15](https://forgejo.org/releases/) today. Both came out this evening, 23 December 2026. They close a hole that let a signed-in user run a workflow of their own with access to a repository's stored secrets, and it has been used at least once.

After the upgrade, run "Rebuild issue indexer" from the admin panel. One of the four fixes does nothing on a default installation until you do. If strangers can open accounts on your server, plan to replace your Actions secrets as well.

Forgejo is a self-hosted home for Git repositories, much like a GitHub you run yourself. Forgejo Actions is its automation system: it runs tests, builds and deployments when something happens in a repository.

## What happened on Codeberg

[Codeberg](https://codeberg.org/), the non-profit code host that runs on Forgejo and also houses the Forgejo project, [posted on 22 December](https://social.anoxinon.de/@Codeberg/117831508891479730) that somebody had found an exploit and used it against the Forgejo organisation there. It said no other organisations or users on Codeberg were affected, and it switched Actions off.

Forgejo then [told everyone else](https://floss.social/@forgejo/117831604053194879) to switch Actions off too, because there was no patch. The fixed versions followed roughly 26 hours after Codeberg's post. Forgejo has since said it is [safe to turn Actions back on](https://codeberg.org/forgejo/security-announcements/issues/66) once you are running one of them.

The flaw now has a number, [CVE-2026-159194](https://www.cve.org/CVERecord?id=CVE-2026-159194), with a severity score of 9.9 out of 10.

## How a pull request got the keys

A pull request says "please merge my branch into yours." Yours is the base branch. Forgejo has a workflow trigger called [`pull_request_target`](https://forgejo.org/docs/latest/user/actions/reference/) that relies on that distinction. The workflow file comes from your side, so it is considered safe, and it is therefore given your secrets.

Forgejo did not check that the base was really a branch. The [release notes](https://codeberg.org/forgejo/forgejo/src/branch/forgejo/release-notes-published/17.0.5.md) explain the consequence: the contents of a pull request are also visible inside the base repository, so a later pull request could name that earlier content as its base. The attacker's file was then read as if it were yours.

Think of a building where the guard admits anyone whose pass was printed on the premises. Visitors may use the lobby printer. Every pass the guard sees is, strictly speaking, printed on the premises.

Two things follow for anyone judging their exposure:

- **The workflow was supplied by the attacker.** By the release notes' description, avoiding `pull_request_target` in your own files would not have protected you.
- **The attacker needed permission to run jobs.** Forgejo's first notice said they must sign in; the later one says they must be allowed to run jobs. A server with open registration is in a very different position from one with six colleagues on it.

## Two of the four fixes finish earlier ones

The same release repairs two problems that Forgejo had already patched this month.

**Anonymous issue search.** The [10 December release](https://codeberg.org/forgejo/forgejo/src/branch/forgejo/release-notes-published/17.0.3.md) stopped logged-out visitors from finding issues in public repositories whose owner is private. Today's notes say an implementation error meant only the database-backed search was fixed. The other three search engines, bleve, Elasticsearch and Meilisearch, were missed.

Forgejo's [configuration reference](https://forgejo.org/docs/latest/admin/config-cheat-sheet/) lists bleve as the default. So if you never touched that setting, the 10 December fix did not cover you. Today's does, but only after the index is rebuilt.

**Code execution when creating a repository.** The [17 December release](https://codeberg.org/forgejo/forgejo/src/branch/forgejo/release-notes-published/17.0.4.md) blocked a trick that let a user who can create repositories write files elsewhere on the server, and so run code on it. A second route, using writes inside the new repository, turned up afterwards. That one is closed now.

The fourth fix matters only if you use SSH certificates signed by your own authority.

I would not read this as carelessness. In November a member of Forgejo's security team [wrote publicly](https://codeberg.org/forgejo/discussions/issues/514) that the workload was unsustainable and that they were writing almost all of the security patches themselves. Three security releases have come out since 10 December, and the latest says plainly what the earlier two missed. If your organisation depends on Forgejo, that thread is worth reading as a request for help.

For tonight, it means that "we patched last week" is no answer.

## What the upgrade does not do

The new version stops fresh attacks. It also refuses to run workflows for any existing pull request whose base is not a branch, which is a thoughtful touch in the [code change](https://codeberg.org/forgejo/forgejo/pulls/15766).

It cannot tell you whether a secret was read last week, and a stolen password keeps working after the hole is closed. The release notes do not mention replacing secrets, so what follows is my advice and not the project's.

**Look first.** Forgejo's API lists pull requests at `/api/v1/repos/{owner}/{repo}/pulls?state=all`, and each entry carries its base name in `base.ref`. Compare those names with the repository's branch list. A name that was never a branch deserves attention. Deleted branches will show up too, so expect some innocent matches, and a clean result is not proof that nothing happened.

**Then read the Actions history** for `pull_request_target` runs you do not recognise, especially from accounts you do not know.

**Replace what was reachable.** Secrets can be stored on a repository, a user or an organisation, and the [documentation](https://forgejo.org/docs/latest/user/actions/basic-concepts/) says an organisation's secrets are available to all of its repositories. Begin with deployment keys, package-publishing tokens and cloud credentials.

## Who needs to do what

**Public servers with open registration:** upgrade before turning Actions back on, rebuild the index, run the checks above, and replace secrets even if the checks look clean.

**Private servers with known users:** upgrade and rebuild. Replace secrets if you find something odd, or if former staff still have accounts.

**Servers with Actions switched off:** you still need this release. The search leak and the repository-creation flaw have nothing to do with Actions.

**Anyone on version 16:** there is no patched 16. Forgejo lists it as discontinued, and the CVE record marks 16.x as affected, so the way out is 17.0.5. Older discontinued versions are in the same position, with 15.0.15 as the long-term support choice, maintained until July 2027.

**People who only host code on Codeberg:** there is no server for you to patch. By Codeberg's account, nobody outside the Forgejo organisation was affected.

If you set `ENABLED=false` under `[actions]` yesterday, remember to reverse it, but only after the upgrade. Then open the admin panel, find the cron tasks, and run "Rebuild issue indexer" before you close the tab.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of a full New Yorker cover by Christoph Niemann or a rich Tom Gauld panel, photographic-painterly framing, not photorealistic. A modern workshop bench in warm white and light oak, seen at a diagonal. A sleek brushed-aluminum robot with a matte-black body and a single round sage-green LED eye is mid-motion, tightening a new steel hinge onto a small oak gate that stands on the bench. Three states are visible at once: a finished gate behind it already closed, the gate in its hands half repaired with an oxblood-red broken latch lying beside it, and a third gate still standing open with a thin ribbon of light slipping through. In the midground a small conveyor belt has been stopped, its parcels waiting in a line, a large matte-black power lever pulled down beside it. A wooden card-catalogue drawer hangs open with a few blank cards spilling out diagonally toward the foreground. Background: shelves of blank ring binders and tools, a corkboard with blank pinned cards, a tall window with cool blue winter dusk. Foreground details: a coffee mug, a ring of freshly cut keys, a small potted plant, a coil of cable leading off frame. Warm 3200K lamp glow from the upper left, cool 5600K window light from the right. Palette warm white, light oak, slate gray, sage green and oxblood accents. Mood sharp, deliberate, quiet, watchful, slightly tired but alert. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
A pull request could name its own earlier contents as the trusted side, and Forgejo handed it the secrets. The fix came out this evening, and one part of it does nothing until you press a button.

Full piece linked in bio.

#forgejo #selfhosted #cicd #devops #opensource #supplychainsecurity
-->
