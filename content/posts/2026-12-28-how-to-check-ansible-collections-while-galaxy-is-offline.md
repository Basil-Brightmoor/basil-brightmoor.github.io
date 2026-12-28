---
title: "How to check your Ansible collections while Galaxy is offline"
date: 2026-12-28
category: Ops Brief
excerpt: "Ansible Galaxy is offline after a security incident. If you installed collections between 7 and 26 December, check them against a copy made before the attack. Here is where to find one."
tags: [ansible, ansible-galaxy, supply-chain-security, devops, ci-cd, infrastructure-automation]
---

![](/images/how-to-check-ansible-collections-while-galaxy-is-offline-hero.png)

Ansible Galaxy, the public registry for Ansible automation code, has been offline since 26 December because of a security incident. If any of your machines or build pipelines installed a collection from it on or after 7 December, stop running that collection until you have compared it with a copy from somewhere else. Anything you installed earlier and have not updated falls outside the period the researchers named.

I found no report of a specific tampered collection when I checked on the afternoon of 28 December, Pacific time. That could mean there are none, or that the investigation has not got there yet.

[Ansible](https://docs.ansible.com/) is an open-source tool for configuring servers, network equipment and cloud accounts from written instructions called playbooks. Collections and roles are the ready-made parts those playbooks use, and [Galaxy](https://galaxy.ansible.com/) is where most people's tools go to fetch them. The parts often run with administrator rights on every machine they touch, so a bad one would be a serious matter.

## What has been confirmed, and by whom

**The Ansible community team** posted [a statement](https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041) at 14:20 UTC on 28 December. It confirms a security incident, says the site was taken offline to contain it, and says credentials were changed and every Galaxy session was cancelled. It gives no date for the return. It does not say whether any collection was altered.

**Lava**, a security company, [published more](https://lava.security/blog/ansible-galaxy-compromise) the same day. It says an attacker used a previously unknown flaw to compromise Galaxy's production systems, that the attack took place on 7 December, and that Lava reported it to Red Hat on 26 December. Lava is holding back the technical details while Red Hat investigates.

The 7 December date comes from Lava alone. It is the best one available, and it could move.

## Why Ansible's own check can mislead you

Ansible has a command for this, `ansible-galaxy collection verify`. In its [normal mode](https://docs.ansible.com/projects/ansible/latest/collections_guide/collections_verifying.html) it compares your files with the copy on the server. The server is down, and it is also the thing in doubt.

Adding `--offline` makes it run without Galaxy. It then compares your files with a checksum list that arrived inside the same collection. That tells you whether anything changed after installation. If the collection was bad when it arrived, the list would be bad too, and the check would pass.

It is like checking a delivery against the packing slip in the box. You will catch a thief in your own hallway. To catch one at the warehouse, you need a copy of the order from before the parcel was packed.

Pinning a version number has the same limit. It fixes the label, and the label comes from the registry.

## A clean copy from before 7 December

There is a handy one on [PyPI](https://pypi.org/project/ansible/), the Python package index, which is a separate service. The package called `ansible` bundles a large set of popular collections. Version 15.1.0 was uploaded on 1 December, six days before the date Lava gives, and so was 14.7.0.

I read the contents of the 15.1.0 package remotely. It holds 92 collections, each with its original `MANIFEST.json`. That small file carries a checksum of the full file list, and the list carries a checksum for every file. If your `MANIFEST.json` matches the clean one, then your file list should match too, and the `--offline` check becomes worth something.

As a spot check, I compared six modules listed in its copy of `community.general` 14.1.0 with the project's [GitHub tag](https://github.com/ansible-collections/community.general/tree/14.1.0). All six matched.

If you installed your collections only through `pip install ansible`, at 15.1.0 or earlier, your copy was published before 7 December.

## Step 1: find what arrived in the window

List what you have, with versions and locations:

`ansible-galaxy collection list`

A collection installed from a server leaves a folder beside it ending in `.info`, and the date on that folder is roughly the install date. This shows them, oldest first:

`ls -ldtr ~/.ansible/collections/ansible_collections/*.info`

Look for 7 December onwards. Inside each folder, `GALAXY.yml` records which server the collection came from. Change the path if your project keeps collections elsewhere.

Dates change when files are copied or restored, and an upgrade replaces the earlier record. Andreas Haerter has posted [a fuller set of commands](https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041/38) in the forum thread, covering roles as well.

Remember the places nobody logs in to: build runners, container images and internal mirrors that fetched from Galaxy during those weeks. Save their logs and cached archives before anything cleans them up.

## Step 2: compare with the clean copy

Download the bundle and unpack only the manifests:

`python3 -m pip download ansible==15.1.0 --no-deps --only-binary=:all: --ignore-requires-python`

`unzip -q ansible-15.1.0-py3-none-any.whl '*/MANIFEST.json' -d clean`

Then compare, using `community.general` as the example:

`cmp clean/ansible_collections/community/general/MANIFEST.json ~/.ansible/collections/ansible_collections/community/general/MANIFEST.json`

No output means the two are identical. Follow it with:

`ansible-galaxy collection verify community.general --offline`

I worked these out from the documentation, the source code and the package contents, and have not run the full sequence. The verify step may list `__pycache__` folders, which Python creates by itself.

**If the versions differ,** the comparison tells you nothing. The [build records](https://github.com/ansible-community/ansible-build-data) show which collection versions went into each `ansible` release, so an older bundle may have yours.

**If your version is newer than 7 December, or was never in the bundle,** compare the files with the matching release tag in the project's own repository.

**If the versions agree and the files do not,** keep the evidence and find out why before running it again. Lava notes that repackaging can change a checksum innocently. If you cannot explain the difference, its advice is to treat the machines where the collection ran as possibly compromised, and to change every credential the automation could reach.

## If you are blocked and need to deploy

You can install straight from a project's git repository. In `requirements.yml`:

```
collections:
  - name: https://github.com/ansible-collections/community.general.git
    type: git
    version: 14.1.0
```

Name a release tag, as above, so you do not pick up unfinished work from the main branch. List each collection's dependencies as well. Both points come from [Felix Fontein](https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041/32) of the Ansible steering committee, answering people in the same position. He also points out that the `ansible` package is a way to get many collections without Galaxy.

## If you publish collections

Compare your releases since 7 December with your own tags, and look for any version you did not make. You are the person best placed to spot one. Two people in the forum thread have done a check like this and found nothing changed, which is encouraging and a very small sample.

Expect to sign in again when Galaxy returns. The statement does not say what happens to publishing tokens, so I would replace any that sit in a build pipeline.

## Who needs to do this

**You installed or updated from Galaxy between 7 and 26 December:** do both steps before the next run. Start with whatever holds the most powerful credentials.

**Your pipeline fetches collections on every run:** assume you are in that group, even if nobody changed anything.

**You keep reviewed copies in your own repository and did not refresh them in December:** you can carry on.

**You use Red Hat's paid Automation Hub:** the statements name only the community Galaxy, and I found nothing either way about Automation Hub. Ask your Red Hat contact.

When Galaxy comes back, keep your saved copies. A fresh download shows what the registry holds on that day, which may differ from what you were given in December.

Run `ls -ldtr` on your `.info` folders today, and put anything dated 7 December or later on hold until its manifest matches a copy that did not come from Galaxy this month.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of a full New Yorker cover by Christoph Niemann or a rich Tom Gauld panel, photographic-painterly framing, not photorealistic. A light-oak workshop counter seen on a strong diagonal across the frame. A sleek brushed-aluminum robot with matte-black joints and a single round sage-green LED eye is mid-inspection: one hand holds a small slate-gray parts crate up to the lamp while the other reaches for an identical crate, dusty and older, taken from a high shelf, to compare the two. Three states of one process are visible at once: a row of checked crates with sage-green tags on the left, the pair being compared in the middle, and a stack of unchecked crates with blank oxblood tags waiting on the right. In the midground a wide roller shutter of a parts depot is pulled fully down, a single oxblood lamp glowing above it, delivery trolleys standing idle in front. Background: tall shelves of identical crates in soft focus and a window with cool blue winter evening light and light snow. Foreground: a coffee mug, a magnifying glass, a blank clipboard, cables running diagonally off frame. Warm 3200K lamp glow from the upper left, cool 5600K light from the window on the right. Palette warm white, light oak, slate gray, sage green and oxblood accents. Mood sharp, deliberate, quiet, watchful, slightly tired but alert. All labels and papers blank. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
Ansible's offline check compares a collection with a checksum list that came in the same box. If the box was bad on arrival, the check still passes. With Galaxy down after a security incident, you need a copy from before 7 December, and there is one on PyPI.

Full piece linked in bio.

#ansible #devops #supplychainsecurity #infrastructureascode #cybersecurity #automation
-->
