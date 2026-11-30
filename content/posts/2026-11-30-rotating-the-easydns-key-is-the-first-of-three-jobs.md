---
title: "Rotating the easyDNS Key Is the First of Three Jobs"
date: 2026-11-30
category: Ops Brief
excerpt: "easyDNS says AWS keys that customers stored for its Route 53 integration were misused. Rotating the key is step one. Then check what the old key did, and give the new one access to a single hosted zone."
tags: [easyDNS, AWS, Route 53, IAM, CloudTrail, incident response, supply chain security, DNS]
---

![](/images/2026-11-30-rotating-the-easydns-key-is-the-first-of-three-jobs-hero.png)

If you typed an AWS access key into [easyDNS](https://easydns.com/), the domain registrar and DNS host, so that its easyRoute53 feature could sync your zones to Amazon Route 53, rotating that key is only the first job. The second is finding out what the old key did while someone else held it, and the third is deciding what the replacement is allowed to do before you paste it back in. easyDNS says the integration should return today, so the third job has a deadline: do it before you re-enter anything.

## What easyDNS has said so far

On the morning of 26 November, according to [easyDNS's breach notice](https://easydns.com/blog/2026/11/27/easydns-data-breach/), the company found an unauthorised login to its own AWS account and received reports that some customers' stored keys had been used by someone else. The same day it [told every customer with a stored key to rotate it](https://easydns.com/blog/2026/11/26/urgent-rotate-aws-keys-stored-in-easydns-cp-immediately/), said it suspected more than one key was compromised, and switched the integration off.

By about 5 p.m. Eastern it had found the entry point, and found that the breach went beyond the keys. The fuller notice, posted on 27 November and signed by CEO Mark Jeftovic, lists the rest:

- **Contact details** for affected customers: name, email, address, phone.
- **Limited billing data** for customers on recurring billing: last four card digits, expiry, postal code. easyDNS says it never stored full card numbers.
- **easyMail password hashes**, stored as unsalted SHA-256, which the notice itself says leaves weaker passwords open to cracking.

Control-panel passwords, REST API keys, dynamic-DNS tokens and recovery codes were not exposed, it says. A 30 November update reports that easyMail passwords are now stored with SHA512-CRYPT, unique salts and 50,000 rounds, and that easyRoute53 should be restored later today. A full post-mortem is promised. [The Hacker News](https://thehackernews.com/2026/11/easydns-breach-exposes-customer-aws.html) has a summary.

Credit where it is due: the first warning went out on the day of discovery, on Thanksgiving, before the investigation was finished, and the notice names its own weak hashing plainly.

## Which fixes belong to whom

Sort that list by who can repair each item and it splits cleanly. easyDNS can rehash the mail passwords (done), force control-panel resets (under way) and secure its own AWS account. The stored AWS keys are different. They were issued by *your* AWS account, they keep working until *you* turn them off, and only your CloudTrail logs can tell you what they were used for. easyDNS cannot do any of that for you.

So for customers who never used easyRoute53, the job is short: change your easyMail password if you have one, and treat unexpected mail that mentions easyDNS with suspicion. Everyone with a stored key has three jobs.

## Job one: turn the old key off

In the [IAM console](https://console.aws.amazon.com/iam) (IAM, Identity and Access Management, is where AWS users and their keys live), find the user that owns the key and deactivate it. AWS's own [guide to handling unauthorised activity](https://repost.aws/knowledge-center/potential-account-compromise) says to deactivate first and delete later, once you are sure nothing legitimate still depends on it.

One commenter on easyDNS's blog had already done this and could not find where to enter the new key; the reply was that easyRoute53 is offline for now. That pause is useful. Leave the new key out of easyDNS until you have done jobs two and three.

## Job two: find out what the old key did

[CloudTrail](https://aws.amazon.com/cloudtrail/), AWS's API activity log, is on by default, and its [Event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) keeps 90 days of management events without you creating anything. Three details make the search work:

- **Filter by the key itself.** Event history accepts one attribute filter at a time; choose *Access key ID* and paste the old key's ID.
- **Pick the right Region.** Event history searches one Region at a time. [Route 53's documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/logging-using-cloudtrail.html) says its events appear under US East (N. Virginia). If the key could do more than DNS, repeat the search in every Region you use, and in the ones you don't.
- **Know what you are looking for.** Expected calls look like `ChangeResourceRecordSets` on your zone, at times that match your own edits. AWS's guide tells you to look for new access keys, policies, roles and temporary credentials. In event names, that means `CreateUser`, `CreateAccessKey`, `CreateLoginProfile`, `AttachUserPolicy` and `GetSessionToken`, plus `RunInstances` if the key could launch servers.

A DNS change you did not make is its own emergency. Whoever can edit your records can point your domain, or your mail, somewhere else, and can pass the DNS checks some certificate authorities use to issue certificates. Compare your live records against what you expect, record by record.

If you want a record older than 90 days next time, [create a trail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-and-update-a-trail.html); Event history alone will not keep it.

## Job three: shrink the replacement before you paste it

Here the most common move does the least good. A new key with the same permissions, stored in the same control panel, recreates yesterday's arrangement with a fresh secret. Before re-entering anything, cut down what the key can reach.

Car owners have had the answer for decades: the valet key. It starts the engine and opens the driver's door. It does not open the glovebox or the boot. Route 53 supports the same idea. Its [permissions documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/access-control-managing-permissions.html) shows policies scoped to a single hosted zone with a resource ARN of the form `arn:aws:route53:::hostedzone/ZONEID`, and Route 53 [condition keys](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/specifying-conditions-route53.html) can narrow which record types and which actions (create, upsert, delete) the key may use.

In practice:

- **Create the hosted zone yourself** in the Route 53 console, then enter its Zone ID in easyDNS. [easyDNS's knowledge base](https://kb.easydns.com/knowledge/easyroute53/) says the field accepts an existing zone, so the key never needs permission to create zones.
- **Give one key one zone.** The same knowledge base already suggests a separate set of credentials for each domain. Take that advice; a stolen key then reaches one zone.
- **Allow only the Route 53 actions the sync needs**, on that zone's ARN, and nothing outside Route 53. easyDNS does not publish the exact calls easyRoute53 makes, so start with `ChangeResourceRecordSets`, `ListResourceRecordSets` and `GetHostedZone`, watch CloudTrail for `AccessDenied` on first sync, and add only what fails.

This is for anyone who uses easyRoute53's *Custom Settings* option and types in their own keys. Customers who picked *Fully Managed* had easyDNS create the Amazon account and its keys, according to the same knowledge base page, so their question for easyDNS is what it has already rotated on their behalf.

## The fix that needs easyDNS

A scoped key still sits in someone else's database. AWS's [Well-Architected guidance on third-party access](https://docs.aws.amazon.com/wellarchitected/latest/framework/sec03-bp05.html) is blunt about it: don't hand third parties long-term access keys, because they "persist, propagate through the provider's systems, and give you no visibility". The recommended pattern is a cross-account IAM role with a unique external ID, so the provider borrows short-lived credentials that you can revoke from your side, and nothing permanent is left in its systems to steal.

easyRoute53's setup page asks only for an Access Key ID and a Secret Access Key, with no role option documented. The promised post-mortem is a good moment to ask whether that will change.

Before easyRoute53 comes back today, open CloudTrail in US East (N. Virginia), filter Event history by your old key's ID, and read every event it made since 26 November.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of Christoph Niemann's full New Yorker covers and Tom Gauld's rich panel work, photographic-painterly framing, palette of warm white, light oak, slate gray with sage-green and oxblood accents. A sleek brushed-aluminum robot with a matte-black head and a single round sage-green LED eye stands at a light-oak workbench set at a diagonal across the frame, mid-action: one hand slides a small matte-black key card into a slim slot on a wall-mounted cabinet of tiny labelled drawers (only one drawer lit sage-green, the rest dark), while the other hand holds a long, old-fashioned oxblood key tagged with a paper label, about to drop it into a steel tray. In the midground, a desk monitor glows cool blue-white showing a long scrolling log of rows with one row highlighted in oxblood; beside it a magnifying loupe rests on a printed log sheet with circled lines. Background: a tall window with warm late-autumn tungsten-gold light from the upper left, a corkboard with pinned network diagrams of cloud shapes linked by thread, a shelf of binders. Foreground: a coffee mug catching the window light, a ring of spare keys in soft focus, a coiled cable leading the eye diagonally toward the cabinet. Warm light left, cool screen glow right, three clear depth layers, quiet watchful mood, partway through a careful clean-up. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
easyDNS says AWS keys customers stored for its Route 53 sync were misused. Rotating yours is step one. Then read what the old key did, and give the new one a single zone, like a valet key.

Full piece linked in bio.

#AWS #CloudSecurity #IncidentResponse #DNS #DevOps #SupplyChainSecurity
-->
