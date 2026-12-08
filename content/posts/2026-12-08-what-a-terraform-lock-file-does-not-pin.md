---
title: "What a Terraform Lock File Does Not Pin"
date: 2026-12-08
category: Ops Brief
excerpt: "HashiCorp asks users to pause automated upgrades while it investigates malicious activity in its build systems. A lock file covers providers only. Check your modules, CLI version and upgrade bots too."
tags: [HashiCorp, Terraform, Vault, supply chain, CI security, dependency pinning, HCSEC-2026-64]
---

![](/images/2026-12-08-what-a-terraform-lock-file-does-not-pin-hero.png)

HashiCorp, the company behind the infrastructure tool Terraform and the secrets manager Vault, [says it found potentially malicious activity](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) in its build systems on 5 December. It asks users to temporarily avoid automated upgrades of its software. Turn off whatever upgrades Terraform for you, and note that the dependency lock file covers only part of the job.

## What HashiCorp has said

The advisory, HCSEC-2026-64, was published on 7 December. The company is checking whether credentials used to build, sign and distribute its software were accessed, and it is rotating potentially affected signing credentials. It has also put restrictions on new releases while it works.

The most important sentence is the reassuring one: "we have not identified evidence that published community or enterprise releases of HashiCorp products have been compromised." The investigation is still open.

The recommendations are short. Review activity logs, pin Terraform dependencies with lock files, download from official channels such as the [Terraform Registry](https://registry.terraform.io/), and hold automated upgrades. The advisory also lists three IP addresses and two domains to search your logs for.

## What outside researchers reported

[The Hacker News summarises](https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html) analyses by the security firms Aikido, SafeDep and StepSecurity. These are their findings, and HashiCorp's advisory does not confirm the detail.

Over about six hours on Saturday, two HashiCorp automation accounts pushed branches to 12 GitHub repositories, including Vault, Packer and the Terraform providers for AWS, Google Cloud and Azure. Nothing was merged. A job in the Google Cloud provider repository reportedly wrote release and signing credentials into downloadable files. As of 7 December no stolen token had been seen publishing anything, though misuse cannot be ruled out. How the attacker got control of the accounts is not known.

For Vault operators, the report is clear on one point: nothing in the public findings involves the secrets organisations keep in their own Vault servers.

## The lock file covers providers

A provider is the plugin Terraform uses to talk to a service such as AWS. The `.terraform.lock.hcl` file records which provider versions you selected and checksums for them. HashiCorp's [documentation](https://developer.hashicorp.com/terraform/language/files/dependency-lock) says `terraform init` returns an error if a package matches none of the recorded checksums.

That check is trust on first use. It tells you the package is the same one you recorded earlier. It cannot tell you the first one was good. A provider with no entry in the file gets the newest version your constraint allows, and that version is then written down. During an open question about signing credentials, a brand new entry deserves a second look.

Think of a wax seal you photographed the day a letter arrived. You can spot a swapped letter later, but the photograph says nothing about who sealed the first one.

## Three things outside the file

**Modules.** A module is a reusable bundle of Terraform configuration. The same documentation says Terraform does not remember version selections for remote modules, and picks the newest version that meets your constraint. Set an exact version for registry modules. For modules pulled from Git, set `ref` to a full commit hash.

**The Terraform CLI itself.** The [`required_version` setting](https://developer.hashicorp.com/terraform/language/block/terraform) limits which versions may run your configuration. It installs nothing, and a loose range will accept a newer binary that your CI runner fetched on its own. Pin the exact version wherever it is installed: pipeline steps, container images, laptop version managers.

**The robots.** Dependency bots, scheduled `terraform init -upgrade` jobs, image rebuilds that grab the latest package, and package manager auto-updates all count as automated upgrades. The `-upgrade` flag tells Terraform to ignore the selections in the lock file.

## A setting for your pipeline

Run CI with `terraform init -lockfile=readonly`. According to the [command documentation](https://developer.hashicorp.com/terraform/cli/commands/init), it verifies checksums against what is recorded and suppresses changes to the file. It cannot be combined with `-upgrade`. Commit the lock file to version control, so any change to it arrives in a pull request where a person can read it.

**Act today** if a bot or a schedule upgrades Terraform, providers or Vault without a human approving it. **Check this week** if you pin providers but use version ranges for modules. **Lower priority** if you already pin all three and upgrade by hand; your job is to keep doing nothing new and watch the advisory.

Today's one task: search your pipeline files for `init -upgrade`, and remove it until HashiCorp closes the investigation.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration, mid-century-modern with a contemporary edge, not photorealistic. A sleek brushed-aluminum robot with a matte-black faceplate and a single round sage-green LED eye stands at an angle to a light-oak workbench, pressing a hand down to stop a small conveyor belt that carries sealed parcels with oxblood wax seals diagonally across the frame. In the foreground one open brass-free modern steel padlock closes around only one of three parcel stacks, the other two stacks left loose, beside a coffee mug and a notebook with a hand-drawn dependency tree. Midground: a magnifying glass over a wax seal, a toggle switch panel with one switch turned off, coiled slate cables. Background: shelves of server hardware, a corkboard with pinned cards, a window with cool daylight from the upper right, warm tungsten lamp glow from the upper left. Warm white, light oak, slate gray, sage-green and oxblood palette with ambient color temperature shifts, strong diagonal leading lines. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
HashiCorp wants automated Terraform upgrades paused. Your lock file holds the providers still, while modules and the CLI can keep moving.

Full piece linked in bio.

#Terraform #HashiCorp #devops #supplychainsecurity #infosec
-->
