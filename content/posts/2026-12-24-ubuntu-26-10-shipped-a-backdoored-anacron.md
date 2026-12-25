---
title: "Ubuntu 26.10 shipped a backdoored anacron. Ubuntu 26.04 LTS did not"
date: 2026-12-24
category: Ops Brief
excerpt: "A small job scheduler in Debian testing and Ubuntu 26.10 has carried a hidden way to run code as root. Debian stable and Ubuntu LTS are clean. One command tells you which side you are on."
tags: [anacron, debian, ubuntu, supply-chain, linux, security-patches]
---

![](/images/ubuntu-26-10-shipped-a-backdoored-anacron-hero.png)

If you run Ubuntu 26.10, or Debian testing or unstable, check your anacron version tonight. Google's security team [disclosed](https://www.openwall.com/lists/oss-security/2026/12/24/12) that Debian's package versions 2.3-46 through 2.3-53 contain a deliberate backdoor that runs an attacker's file as root, the all-powerful administrator account.

Debian stable and Ubuntu 26.04 LTS never received the affected code. Here is the check:

`dpkg-query -W anacron`

If the number after `2.3-` is between 46 and 53, you have it. Debian unstable has a fixed version, 2.3-53.1. When I looked this evening, 24 December, Ubuntu 26.10 did not have one yet.

[Anacron](https://manpages.debian.org/trixie/anacron/anacron.8.en.html) is a scheduler for computers that are not always on. Ordinary cron runs the daily chores at a fixed hour. If your laptop was asleep at that hour, anacron notices and runs them later. It does this as root, which is why it makes a good hiding place.

## Who has the bad version

**Affected**

- **Debian testing** has 2.3-53. The fix is on its way.
- **Ubuntu 26.10** has 2.3-50ubuntu1. The fix is in preparation.
- **Ubuntu 27.04**, still in development, has 2.3-50ubuntu1. The fix has been uploaded.

**Not affected**

- **Debian 12 and 13** have 2.3-36 and 2.3-43.
- **Debian unstable** has the fixed 2.3-53.1, though it carried bad versions until today.
- **Ubuntu 26.04 LTS and older** have 2.3-45 or lower.

The Debian versions come from its [package tracker](https://tracker.debian.org/pkg/anacron), and the Ubuntu ones from [Launchpad](https://launchpad.net/ubuntu/+source/anacron). Dimitri Ledkov, who [opened Ubuntu's bug](https://bugs.launchpad.net/ubuntu/+source/anacron/+bug/2194102), [confirmed](https://www.openwall.com/lists/oss-security/2026/12/25/1) that 26.04 LTS and older are safe and that a 26.10 update is being prepared.

Ubuntu 26.04 carries 2.3-45, the last version before the backdoor went in. The long-term release missed it by a single package revision.

On 26.10, the [desktop image's package list](https://releases.ubuntu.com/26.10/ubuntu-26.10-desktop-amd64.manifest) includes anacron, so a standard desktop install has it. The [server image's list](https://releases.ubuntu.com/26.10/ubuntu-26.10-live-server-amd64.manifest) does not. Raspbian's testing branch also carries 2.3-53. Other distributions built on Debian testing deserve the same check.

## What the backdoor does

When anacron runs, the added code looks in `/tmp`, the shared scratch folder that any program can write to. It wants a file named `anacron-` plus seven characters, exactly 4,096 bytes long. If the contents match one particular fingerprint, anacron runs them as root.

Imagine a night caretaker who catches up on missed chores, and who has a private instruction tucked in the rota. If an envelope with one exact wax seal appears in the hall, do whatever the letter says, and leave it out of the logbook. The logbook part is real: Google found that the code also hides the extra job from anacron's own messages.

The fingerprint sat in plain view, dressed up as the example text in an error message. Nobody has said what the matching file contains. Google could not tell, and guesses that it fetches something larger.

This has a useful consequence. Only whoever holds that one file can use the door, so other criminals cannot simply borrow it.

## How worried to be

The backdoor makes no network connection and opens no port. An attacker must first get a file into `/tmp` on your machine, through a user account or some program they already control. Christoph Anton Mitterer [made this point](https://www.openwall.com/lists/oss-security/2026/12/24/21) on the disclosure list, and security researcher Michal Zalewski [agreed with it](https://www.openwall.com/lists/oss-security/2026/12/24/22).

So it turns a small break-in into a complete one. On a personal laptop with nothing else wrong, the odds are in your favour. On a shared machine, a build server or anything that runs other people's code, assume that writing to `/tmp` is easy.

I have seen no public report of it being used. That is thin comfort, because the file belongs to the attacker, who can delete it afterwards.

## How it got in

According to the disclosure, the person who wrote the change also filed the bug report asking for it. The request was for anacron to notice when a scheduled script had been altered. The [changelog](https://tracker.debian.org/media/packages/a/anacron/changelog-2.3-53.1) for 2.3-46, dated 18 December 2025, records it as "Add support for checking scripts".

It was, in other words, a security feature. A feature that checks fingerprints is a splendid excuse for adding fingerprint code and an odd-looking string to a program that never needed either.

Version 2.3-46 [reached Debian testing](https://tracker.debian.org/pkg/anacron/news/) four days later. Ubuntu 26.10 was released with a later copy in October 2026. The code was public for just over a year before an audit caught it.

Zalewski says he is more puzzled by the acceptance than by the backdoor, and raises the possibility that the maintainer's account was compromised. I have found no public statement from the maintainer or the contributor, so I would hold off on blaming either.

Another reader on the list, Sebastian Pipping, [noted](https://www.openwall.com/lists/oss-security/2026/12/24/26) that the original anacron project looks dead. If so, Debian's package had quietly become the place where new features were added, without a second project looking them over. Many small, old, root-level tools may be in the same position.

## What to do now

**Debian unstable:** run `sudo apt update && sudo apt install anacron` and confirm that you have 2.3-53.1 or later. The fix [removes the whole feature](https://www.openwall.com/lists/oss-security/2026/12/24/20).

**Debian testing:** do the same. If 2.3-53.1 has not reached you yet, treat yourself as an Ubuntu 26.10 user.

**Ubuntu 26.10:** install the update when it lands. Until then you can take anacron off with `sudo apt remove anacron`. Read the list of packages that apt proposes to remove before you agree. This is my suggestion, not Ubuntu's.

Removing it costs little on a machine that stays on. Debian's [standard cron table](https://sources.debian.org/data/main/c/cron/3.0pl1-197/debian/crontab.main) runs the daily, weekly and monthly jobs itself when anacron is missing. A laptop that is asleep at half past six in the morning will skip those jobs until you put anacron back.

**Container and machine images:** updating the running machine does not change the image it came from. Rebuild anything based on Debian testing or Ubuntu 26.10 that includes anacron.

**Debian stable and Ubuntu LTS:** nothing to do, unless somebody has pulled packages from a newer release. The version check will show it.

## Looking for signs of use

Shmulik Cohen of the security firm Apiiro [tested the affected binaries](https://www.openwall.com/lists/oss-security/2026/12/24/24) and found that anacron adds mail headers to the file when it fires. That leaves a line you can search for:

`sudo grep -laF 'Message-ID:1_LbOyJPOl_kNlU008ZLv4k_Uym-q9aY08ZfuTlk0B0=' /tmp/anacron-*`

That string is the fingerprint Google published, written in a different encoding. I converted one to the other and they match.

A hit means the machine should be treated as fully compromised: take it off the network, keep the disk for examination and rebuild from a clean image. "No such file" means only that there is nothing there now. Since the file can be deleted, a clean result does not prove that nothing happened.

For a shared or exposed machine that ran an affected version for months, I would rebuild it anyway if that is cheap. For a personal laptop, updating is a reasonable place to stop.

Run `dpkg-query -W anacron` on every Debian or Ubuntu machine you look after, starting with any on 26.10, and act on anything from 2.3-46 to 2.3-53.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of a full New Yorker cover by Christoph Niemann or a rich Tom Gauld panel, photographic-painterly framing, not photorealistic. A caretaker's workshop at night seen on a strong diagonal, warm white and light oak. A sleek brushed-aluminum robot with matte-black joints and a single round sage-green LED eye is mid-motion, winding a wall of small oak clocks: one clock already wound behind it, one clock open in its hands with gears showing, a third waiting on the bench. Inside the open clock, among ordinary steel gears, sits one extra oxblood-red gear that does not belong, faintly glowing. In the midground a small oak letter tray holds a single plain sealed envelope with an oxblood wax seal, lit by a thin beam of light that leads diagonally to the open clock. Background: shelves of blank binders and tools, a corkboard with blank pinned cards, a tall window with cool blue winter night and light snow, a small undecorated evergreen in a pot. Foreground: a coffee mug, a magnifying glass, a screwdriver, a coil of cable running off frame. Warm 3200K lamp glow from the upper left, cool 5600K screen glow from a blank monitor on the right. Palette warm white, light oak, slate gray, sage green and oxblood accents. Mood sharp, deliberate, quiet, watchful, slightly tired but alert. All clock faces blank with no numerals. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
Someone asked for a feature that checks whether scripts had been tampered with. The feature was the tampering, and it sat in a root-level Linux tool for a year. Ubuntu 26.10 shipped it and 26.04 LTS missed it by one revision.

Full piece linked in bio.

#linux #ubuntu #debian #supplychainsecurity #opensource #sysadmin
-->
