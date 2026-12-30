---
title: "Check your Postgres containers for the glibc root bug"
date: 2026-12-30
category: Ops Brief
excerpt: "A glibc bug lets an ordinary Linux user become root without a password. Updates have been out since 8 December, but some popular Postgres images still carry the old library."
tags: [linux, glibc, postgres, docker, containers, patching]
---

![](/images/check-your-postgres-containers-for-the-glibc-root-bug-hero.png)

A flaw in glibc, the C library that most Linux programs rely on, lets an ordinary user become root without a password. Fixes came out on 8 December, so a server that takes its updates promptly is probably covered. Your containers carry their own copy of the library and do not get the server's update. Check the Postgres ones first. Until its library is updated, the official image has everything this attack needs.

I read the library version inside fourteen public Postgres-based images today. Seven still had one from before the fix. Among them is the official `postgres:14`, which has dropped off the list of images Docker's maintainers rebuild.

## What the bug does

The flaw is [CVE-2026-136270](https://www.openwall.com/lists/oss-security/2026/12/08/8), rated 7.8 out of 10. The security company Wakefield, which reported it, has [published the details](https://wakefield.co/research/glibc-local-privilege-escalation), last updated on 29 December. Its researchers say their AI agents found it.

Some Linux commands, such as `su`, run with root's powers whoever starts them. glibc is supposed to strip risky settings out of the user's environment before such a command begins. It missed one, `OUTPUT_CHARSET`, which chooses the text encoding for translated messages. With an awkward encoding, a translated error message can run on into memory the attacker has filled, and root's own program then acts on what it finds there.

It is like a guard who searches every bag at the door and never looks in the umbrella stand.

The attacker must already be able to run commands on the machine. That covers a shared server, a build runner, or a web application someone has broken into.

## Who is exposed

According to Wakefield, the attack needs three things: a system that uses glibc, a version containing two changes made in 2020, and message translations for at least one language.

**Exposed until updated:** Debian 11, 12 and 13, Ubuntu desktop, Red Hat Enterprise Linux 8 and 9 and their rebuilds, Amazon Linux 2023, Fedora and Arch. Debian 13 needs a regional language setting switched on. An English-only Red Hat install is still exposed, because the package containing `su` brings its own translations.

**Not exposed to this attack:** Alpine, which uses a different C library, and Ubuntu's server and cloud images unless someone has added a language pack. Most container images strip the translations out, which spares them too. Update them all the same.

Attempts often fail, and the attacker can simply try again. Wakefield's slowest case, Red Hat 9 on a virtual machine, took about half an hour on average.

[CISA's list](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) of vulnerabilities known to be exploited did not include it when I looked today. Several GitHub projects now claim to have working exploits. I have not tested them, and I would not wait to find out.

## Check the server first

On Debian or Ubuntu:

`dpkg-query -W libc6`

On Red Hat, Amazon Linux or Fedora:

`rpm -q glibc`

You want these versions or later:

- **[Debian](https://security-tracker.debian.org/tracker/CVE-2026-136270) 12:** 2.36-9+deb12u15
- **Debian 13:** 2.41-12+deb13u6
- **[Ubuntu](https://ubuntu.com/security/CVE-2026-136270) 22.04:** 2.35-0ubuntu3.19
- **Ubuntu 24.04:** 2.39-0ubuntu8.13
- **Ubuntu 26.04:** 2.43-2ubuntu2.8
- **[Red Hat](https://access.redhat.com/security/cve/cve-2026-136270) 8:** 2.28-251.el8_10.55
- **Red Hat 9:** 2.34-290.el9_9.2
- **Red Hat 10:** 2.39-147.el10_3.2
- **[Amazon Linux 2023](https://alas.aws.amazon.com/AL2023/ALAS2023-2026-3597.html):** 2.34-231.amzn2023.0.8

Compare the whole string. The upstream fix is in glibc 2.45, but distributions add it to their older versions, so a "2.36" can be perfectly safe. Ubuntu still lists 20.04 as vulnerable, with no fixed version yet.

Commands like `su` load the library afresh each time they start, so this particular hole should close as soon as the package is installed. Long-running programs keep the old copy until they restart, and the same updates often fix other glibc bugs. A reboot at a convenient hour is still sensible.

## Why Postgres images stand out

The official [Postgres image](https://hub.docker.com/_/postgres) is built on Debian's slim image, which leaves translations out. Its [build file](https://github.com/docker-library/postgres/blob/master/18/trixie/Dockerfile) deliberately turns them back on so the database can support regional settings. It also sets a language by default. Wakefield names this image and PostGIS as exceptions to the rule that containers are spared.

A database account can reach the flaw too. Postgres has a feature, [`COPY ... TO PROGRAM`](https://www.postgresql.org/docs/current/sql-copy.html), that runs a command on the server. Only superusers and specially authorised roles may use it. In the official image, though, the account you name in `POSTGRES_USER` is a superuser, and plenty of setups will hand that same account to the application.

Root inside a container is a smaller prize than root on the host. It still gives an intruder control of everything in that container, and a better starting point for getting out.

## What I found inside the images

I read the package records in the 64-bit Intel/AMD version of each image on 30 December, at about 18:00 UTC.

**Fixed:** the official `postgres` tags `latest` (now version 19), `18`, `18-bookworm`, `17`, `16` and `15`, all built on 19 December. `postgis/postgis:latest` is fixed as well.

**Still on an older library:**

- `postgres:14` and `postgres:14-bookworm`, built on 12 November
- `postgres:13`, built in November 2025
- `postgis/postgis:17-3.5` and `14-3.5`, built on 31 August
- `pgvector/pgvector:pg17` and `pg14`, built on 8 December and 12 November

Postgres 14 [reached its end of life](https://www.postgresql.org/support/versioning/) on 12 November, the day that image was built. It is no longer in the [official build list](https://github.com/docker-library/official-images/blob/master/library/postgres), so I would not expect a fixed one.

The `pgvector` result catches people who are up to date. Postgres 17 is fully supported, and that image was built on the very day the fix came out, a few hours too early. It may well have been rebuilt by the time you read this.

A fixed tag also does nothing for a container you started in November. It keeps running the image it was created from.

## Check and fix your containers

This prints the library version in every running container:

`docker ps --format '{{.Names}}' | while read c; do echo "$c: $(docker exec "$c" dpkg-query -W libc6 2>&1 </dev/null)"; done`

An error usually means the image is not based on Debian or Ubuntu. I put this together from the documentation and have not run it.

**If your tag has a fixed build,** pull it and recreate the container. Restarting the old one is not enough. With Docker Compose:

`docker compose pull && docker compose up -d`

Take a backup first, and make sure your data lives in a volume. If you use the `latest` tag, stop and pin your current major version. `latest` is now Postgres 19, which will not open an older version's data files.

**If your tag has no fixed build,** make your own while you plan the move:

```
FROM postgres:14
RUN apt-get update && apt-get -y upgrade && rm -rf /var/lib/apt/lists/*
```

Check the version in the result before you rely on it. This buys time for the library only. Postgres 14 itself gets no more security fixes.

It will not help the two older PostGIS tags. They are built on Debian 11, and Debian's tracker lists no fixed package for that release. Move those to a newer tag.

**If you cannot rebuild today,** stop programs in the container from gaining extra powers. Docker's option is [`--security-opt no-new-privileges`](https://docs.docker.com/reference/cli/docker/container/run/), and its documentation says commands like `su` and `sudo` then no longer work. The Kubernetes equivalent is [`allowPrivilegeEscalation: false`](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/). That takes away the step this attack depends on, and it is a good setting to keep. Try it on a test copy first.

## Who should move first

**Do this today** if strangers or customers can run code on your machines, or if an application logs in to Postgres as a superuser. Giving the application a more limited account is worth doing whatever happens with glibc.

**This week is reasonable** for a server only you log in to, with no exposed applications.

**Managed database customers** cannot run any of these checks. Ask the provider whether CVE-2026-136270 has been dealt with.

Run the container check above, and rebuild anything on Debian 12 that reports lower than `deb12u15`, or on Debian 13 lower than `deb13u6`. Replace anything still on Debian 11.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of a full New Yorker cover by Christoph Niemann or a rich Tom Gauld panel, photographic-painterly framing, not photorealistic. A light-oak workshop seen on a strong diagonal. A sleek brushed-aluminum robot with matte-black joints and a single round sage-green LED eye is midway along a row of identical small slate-gray strongboxes on a long bench, swapping an old worn oxblood lock cylinder for a new sage-green one. Three states of one job are visible at once: finished boxes with sage-green locks on the left receding into soft focus, the box being worked on in the middle with its old lock half out, and one forgotten dusty box on a high shelf at the right with its old oxblood lock still in place and its door slightly ajar, warm light leaking from the gap. Foreground: a tray of removed old lock cylinders, a coffee mug, a small screwdriver, a blank clipboard, cables running diagonally off frame. Midground: a desk lamp and a monitor showing a plain sage-green glow. Background: tall window with cool blue winter morning light and bare branches, shelves of boxes. Warm 3200K lamp glow from the upper left, cool 5600K daylight from the right. Palette warm white, light oak, slate gray, sage green and oxblood accents. Mood sharp, deliberate, quiet, watchful, slightly tired but alert. All labels and papers blank. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
You patched the server against this month's glibc root bug. Your database container has its own copy of that library, and the official postgres:14 image was last built in November, before the fix.

Full piece linked in bio.

#postgres #docker #linux #devops #cybersecurity #containers
-->
