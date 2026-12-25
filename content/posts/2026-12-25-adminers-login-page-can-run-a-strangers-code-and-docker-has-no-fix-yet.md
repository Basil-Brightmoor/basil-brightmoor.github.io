---
title: "Adminer's login page can run a stranger's code, and Docker has no fixed image yet"
date: 2026-12-25
category: Ops Brief
excerpt: "Adminer 6.3.4 closes a hole that lets anyone who can open the login page run code on the server. The official Docker image still ships 6.3.2. Block access first, then replace the file."
tags: [adminer, docker, postgresql, php, security-patches, self-hosting]
---

![](/images/adminers-login-page-can-run-a-strangers-code-and-docker-has-no-fix-yet-hero.png)

If you run Adminer, close off its login page to strangers now, then move to version 6.3.4, released this morning, 25 December. In earlier releases, says the [security advisory](https://github.com/vrana/adminer/security/advisories/GHSA-ppcf-545x-q33p), a visitor with no account can run code on the web server from the login page. A strong password makes no difference.

If you run it from Docker, pulling the image again will not help yet. When I checked at about 23:05 UTC, `adminer:latest` still contained 6.3.2.

[Adminer](https://www.adminer.org/en/) is a tool for managing databases from a web browser. The whole thing is one PHP file, which makes it very easy to drop on a server for a quick job and just as easy to forget. Forgotten copies are the ones to worry about tonight.

## Which copies are affected

The advisory lists everything up to and including 6.3.3 as affected. The PostgreSQL part of Adminer is the way in, but you do not need to use PostgreSQL. Having PHP's `pdo_pgsql` extension installed is enough, because the visitor chooses which kind of database to connect to.

The published attack also needs three other things:

- the web server can make an outgoing connection to the attacker's machine
- the temporary folder allows programs to run from it
- the server has OpenSSL 3.x with its plug-in "engine" feature

The official Docker image supplies the driver, and the advisory's test ran in it. The attack also worked on Debian 13 with Apache and with nginx.

One small mercy: Adminer publishes a separate MySQL-only file. I searched the 6.3.3 copy of it and found no PostgreSQL driver inside, so this route should be shut there. Update it anyway, because the second fix in this release concerns MySQL.

## How the login page gives way

Adminer connects to whatever database server the visitor names, and only afterwards decides whether to let them in. That is how it can work with any database, and it means a good deal happens before the password matters.

Picture a receptionist who fills in a form from what callers say. The form has quotation marks printed around each answer. This caller ends the first answer with a character that makes the receptionist stop writing, so the closing quotation mark never goes down. Everything said next is read as an instruction from the office.

Here the character is a NUL byte, written `%00` in a web address, placed in the database name. The user name that follows is then read as connection settings. One of those settings tells OpenSSL to load a file as part of itself, and the attacker sends that file in the same request.

Version 6.3.1 had already added a check for this character to one of Adminer's two PostgreSQL connection methods. The other went without, and a setting in the web address lets a visitor choose it. The [6.3.4 fix](https://github.com/vrana/adminer/releases/tag/v6.3.4) sits in code shared by all the PDO drivers, PHP's common layer for talking to databases.

## What an attacker gets

The code runs as the web server's account, which is short of full control of the machine. In the Docker image, though, that account owns the web folder. An intruder can alter Adminer itself and collect every database login typed into it afterwards, and can reach any database on the same network.

[The Hacker News](https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html) reports no publicly known attacks so far. The advisory includes a complete working demonstration, so I would not lean on that for long.

## Where the Docker fix has got to

I read the version recorded inside the live images on [Docker Hub](https://hub.docker.com/_/adminer):

- **`latest`, `6` and `fastcgi`** contain 6.3.2, which is affected.
- **`5` and `5-fastcgi`** contain 5.5.1, which is in the affected range.

The image's maintainer [merged the update to 6.3.4](https://github.com/TimWolla/docker-adminer/pull/258) at 20:58 UTC. The [request to publish it](https://github.com/docker-library/official-images/pull/23108) as an official image was still open when I looked. It may well be through by the time you read this.

That update touches only the 6 series. I found no fixed 5.x release of Adminer, so anyone pinned to `adminer:5` should plan to change the tag as well as pull.

## What to do tonight

**1. Close the door.** Stop Adminer if nobody needs it. If they do, limit it to your own network or a VPN at the firewall or web server. The advisory also suggests a separate HTTP password in front of it, or refusing any request with `%00` in the query string, and says it has not tested either.

Do not rely on Adminer's own `login-ip` plugin. With only the local machine allowed, the attack still ran.

**2. Find every copy.** The version is written near the top of the file:

`grep -m1 '@version' /path/to/adminer.php`

In a container made from the official image:

`docker exec CONTAINER grep -m1 '@version' /var/www/html/adminer.php`

The file is often renamed, so search your web folders for the words "Adminer - Compact database management" too.

**3. Replace it.** For a plain PHP install, download 6.3.4 from [adminer.org](https://www.adminer.org/en/) and delete the old copies. An old file under a forgotten name is still a working login page.

**4. On Docker, wait or build.** Leaving Adminer stopped until the official image shows 6.3.4 is the simplest course. If you cannot wait, Docker can build from the maintainer's updated source:

`docker build -t adminer:6.3.4-local "https://github.com/TimWolla/docker-adminer.git#950dac9afc6c251fae6f2f3e7657f3e10a180f5f:6"`

I have not run that build. Whichever way you get the image, recreate the container, since pulling alone leaves the old one running. Then repeat the version check.

## If you installed it from Debian or Ubuntu

Debian's [security tracker](https://security-tracker.debian.org/tracker/source-package/adminer) shows the fix in unstable, as 6.3.4-1. Debian 12, Debian 13 and testing are still marked vulnerable. Ubuntu's [package page](https://launchpad.net/ubuntu/+source/adminer) lists 5.4.1 for 26.04 LTS and 4.8.1 for 24.04 LTS, both inside the affected range, with no update.

The tracker also shows a long list of older Adminer flaws still open in Debian 12 and 13. If you like Adminer, use the current file from the project and keep the packaged version off anything reachable.

## Checking whether somebody got there first

Search your web server's access log for the traces the advisory describes, a database name containing `%00` and a user name containing `sslkey`:

`grep -i 'sslkey' /var/log/nginx/access.log* | grep '%00'`

Change the path for your server, and use `zgrep` for compressed logs. For the standard Docker image, look in `docker logs` for the container.

A hit deserves a full response: rebuild the server or container from clean sources and change every database password that was entered into Adminer. An empty result is weaker evidence, since logs get rotated and an intruder may have been able to edit them. If the page was open to the internet, I would change those passwords regardless.

## The other fix in 6.3.4

The same release closes [a flaw in importing database dumps](https://github.com/vrana/adminer/security/advisories/GHSA-g58q-jvwr-x3pg) on MySQL and MariaDB. Someone allowed to create a table could store text that later runs as an administrator's command, when that administrator exports the database and imports the file through Adminer.

The researchers found that the ordinary `mysql` command-line client read the same file safely. Until you have updated, use it for restores.

## Who can relax

**Adminer on your own laptop, reachable only from it:** update when convenient.

**Adminer behind a VPN:** update this week, remembering that anyone inside the VPN can still use the hole.

**Adminer open to the internet, or a server whose history you do not know:** this one is for tonight.

Even after the update, keep the login page off the public internet: Adminer has to talk to a server of the visitor's choosing before it knows who the visitor is.

Run the version check on every copy you can find, and take anything below 6.3.4 offline until it is replaced.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of a full New Yorker cover by Christoph Niemann or a rich Tom Gauld panel, photographic-painterly framing, not photorealistic. A small light-oak reception counter in a records archive, seen on a strong diagonal across the frame. A sleek brushed-aluminum robot with matte-black joints and a single round sage-green LED eye stands behind the counter, mid-motion: one hand still reaching for a blank visitor form, the other already plugging a cable from the wall of filing drawers into a small oxblood-red box that an unseen visitor has slid across the counter. Three states of one process are visible at once: a blank form cut cleanly in half on the counter, the red box connected and beginning to glow, and behind the robot one tall filing drawer already sliding open on its own. A closed, sturdy modern padlock lies unused on the counter. In the midground a second identical counter waits with a new sage-green shutter still wrapped in brown paper, not yet installed. Background: a deep wall of slate-gray archive drawers in soft focus, a tall window with cool blue winter evening light and falling snow, a small undecorated evergreen in a pot. Foreground: a coffee mug, a pencil, a desk lamp, cables running diagonally off frame. Warm 3200K lamp glow from the upper left, cool 5600K light from the window on the right. Palette warm white, light oak, slate gray, sage green and oxblood accents. Mood sharp, deliberate, quiet, watchful, slightly tired but alert. All labels and papers blank. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
Adminer connects to whatever database a visitor names before it checks who they are. This morning's fix closes a hole that let strangers run code from the login page. The official Docker image was still on the old version this evening.

Full piece linked in bio.

#adminer #docker #postgresql #selfhosting #devops #cybersecurity
-->
