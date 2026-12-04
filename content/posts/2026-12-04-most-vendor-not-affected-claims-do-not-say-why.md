---
title: "Most Vendor 'Not Affected' Claims Do Not Say Why"
date: 2026-12-04
category: Ops Brief
excerpt: "A study of 108 million 'not affected' statements from Red Hat, SUSE and Ubuntu found most give no specific reason, and Red Hat withdrew 281,259 files by deleting them. Here is what to check in your own scanner."
tags: [VEX, vulnerability management, CSAF, OpenVEX, Red Hat, SUSE, Ubuntu, Trivy, Grype, software supply chain]
---

![](/images/2026-12-04-most-vendor-not-affected-claims-do-not-say-why-hero.png)

A study posted to arXiv on 3 December read every "not affected" statement that Red Hat, SUSE and Ubuntu publish for their Linux distributions, more than 108 million of them. Most give no specific reason, the three suppliers disagree on the same vulnerability in the same package between 9% and 29% of the time, and Red Hat has withdrawn more files than its feed now holds by deleting them. If your vulnerability scanner hides findings on the strength of these statements, you should know which ones it is hiding and whether it would notice a withdrawal.

## What a VEX statement is and why a scanner obeys it

VEX stands for Vulnerability Exploitability eXchange. It is a machine-readable note from a software supplier saying that a product is affected, not affected, fixed or under investigation for a given CVE (a publicly catalogued vulnerability). It exists because scanners report hundreds of CVEs on a typical server image, and many of them cannot be exploited there: the vulnerable code was never shipped, or was compiled out.

There are two common formats. [CSAF](https://github.com/oasis-tcs/csaf), an OASIS standard, is what Red Hat and SUSE publish. [OpenVEX](https://github.com/openvex/spec), a lighter JSON format, is what Ubuntu publishes.

Scanners can act on these files without a person in the loop. [Trivy](https://trivy.dev/docs/latest/supply-chain/vex/), Aqua Security's open-source scanner, filters findings when you pass it `--vex` (the documentation marks the feature experimental). [Grype](https://github.com/anchore/grype), Anchore's scanner, lists "OpenVEX support for filtering and augmenting scan results" among its features. A "not affected" statement that is wrong therefore removes a real vulnerability from the report, quietly.

## What the study measured

The paper is [Not Affected, Says Who?](https://arxiv.org/abs/2612.06042v1) by Naveen Babu Narayanan Nair, an independent researcher. It was submitted to the Journal of Systems and Software and has not been peer reviewed yet. The [code, tests and derived data are on GitHub](https://github.com/nbn07/vex-study).

Nair downloaded the complete public VEX archives of the three suppliers on 27 November 2026. They cover 94,681 CVEs. He then asked four questions of the "not affected" statements: do they explain themselves, do suppliers agree, do the checkable ones hold, and what happens when a claim is changed or withdrawn.

## Finding one: the reason field is filled in, and says little

The CISA-coordinated working group that defined VEX [gave suppliers five standard justifications](https://www.cisa.gov/sites/default/files/2023-01/VEX_Status_Justification_Jun22.pdf) to choose from, such as "component not present" or "vulnerable code not present". The study found the field carries almost no information in practice.

- **Red Hat** attaches a label to every one of its 6.9 million statements, and 99.6% carry the same one, `vulnerable_code_not_present`. Human-written explanations sit in a separate note per CVE. An estimated 23.4% of Red Hat CVEs with a "not affected" claim state a specific reason there; 32.0% have no note at all.
- **SUSE** attaches no justification, no impact statement and no note to any of its 8.8 million statements. The claim is a bare status.
- **Ubuntu** attaches a justification and a sentence to every statement, but the sentences come from a small fixed set. By the paper's rule-based count, 1.9% of Ubuntu CVEs carry a note with a specific reason.

Think of a building inspector's report where every room is marked "pass" with the same rubber stamp. The stamp may well be right. You still cannot tell the room that was inspected from the room that was skipped.

## Finding two: suppliers disagree, usually without a reason

On the same CVE in the same source package, Red Hat and SUSE disagree in 9.2% of comparable cases, Red Hat and Ubuntu in 24.4%, and SUSE and Ubuntu in 28.9%.

Much of that is probably legitimate. About 73.5% of disagreements set "not affected" against "fixed", which is what you would expect when two distributions ship different versions or backport patches differently. Nair says plainly that he did not compare shipped versions, and calls that the main limitation of this part.

The operational problem is that the files do not let you tell a version difference from a mistake. Where Red Hat says "not affected" and SUSE lists the package as vulnerable, 75% of Red Hat's claims have no explanatory note.

## Finding three: the checkable claims mostly hold

This is the reassuring part, and it deserves equal space. One justification, "component not present", can be tested against a supplier's own package archive.

For Ubuntu, 600 of 125,089 checkable claims (0.48%) named a package that Ubuntu's archive does list for that release. That is a low error rate. The paper notes one wrinkle: in a hand-checked sample, Ubuntu's own tracker listed some of those packages as "Ignored", so the export appears to fold several different statuses into one "does not exist" sentence.

Red Hat is harder to check. In 99.4% of its 5,565 "component not present" claims on RHEL, the named package is one Red Hat ships on the same major version. Nair's reading, which he flags as his inference and has not confirmed with Red Hat, is that the label refers to an unnamed part inside the package.

At the strictest comparison only 0.1% of those claims are directly contradicted. So the claims may be correct, and a consumer matching on package name still has nothing to verify them against.

## Finding four: withdrawn claims disappear, and dates mean "regenerated"

Red Hat publishes a [deletion log](https://security.access.redhat.com/data/csaf/v2/vex/deletions.csv) beside [its VEX feed](https://security.access.redhat.com/data/csaf/v2/vex/). The study counted 281,259 files deleted and not republished between August 2024 and the snapshot, 3.6 times the 78,003 files in the feed today. The paper could not inspect what the deleted files had claimed.

The VEX format has no "retracted" status. A withdrawal shows up only as a line in that separate log, a file path and a timestamp. A pipeline that cached the feed and does not read the log keeps applying claims the supplier has dropped.

Dates do not help either. In Red Hat's feed, 67.8% of files carry one of just five last-updated dates. Among CVEs from 2015 or earlier with a "not affected" claim, 54.4% of Red Hat's, 94.4% of SUSE's and all of Ubuntu's are dated 2026. The date records when the file was rebuilt, and says nothing about whether anyone looked at the claim again.

## Who needs to act on this

**This is for you if** your scanner or pipeline consumes VEX, or suppresses findings on a distribution's "not affected" status, and nobody reviews what was suppressed. It matters most if you mirror or cache vendor feeds, or if you report vulnerability counts to an auditor or a customer.

**You can mostly skip it if** you triage raw scanner output by hand and do not use VEX filtering at all. Your problem is the opposite one, too much noise, and VEX is still a reasonable way to cut it.

Three checks, in order of effort:

1. **Make suppressions visible.** Trivy has a `--show-suppressed` option that, in the words of [its documentation](https://trivy.dev/docs/latest/supply-chain/vex/repo/), shows "which vulnerabilities were filtered and why". Keep that output with the scan, so a hidden finding can be traced to the statement that hid it.
2. **Process withdrawals.** If you cache Red Hat's feed, read `deletions.csv` on every sync and drop the files it names.
3. **Stop reading the document date as a review date.** Remove any rule that treats a recently updated VEX file as recently assessed.

The paper also proposes five things suppliers should add, including a per-claim reason that is not a constant default, a separate assessment date and an explicit retracted status. Those are worth quoting in a procurement questionnaire.

A caution on scope: this is three Linux distributors, one author, and a single annotator validating the coding of explanations. Commercial vendors and the CycloneDX VEX format were not studied. The counts are reproducible from the released pipeline, which is more than most vulnerability-data studies offer.

Today, run your usual image scan once with suppressed findings shown and count them. If the number surprises you, pick five and look for the reason each one was hidden.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of a full New Yorker cover by Christoph Niemann or a rich Tom Gauld panel, photographic-painterly but clearly art, not photorealistic. A light-oak inspection bench seen on a strong diagonal from lower-left to upper-right. In the sharp foreground a sleek brushed-aluminum and matte-black robot with a single round sage-green LED eye is mid-motion: one arm holds a large rubber stamp just lifted from a manila card, the other arm reaches toward the next card on a slow conveyor belt. Three states are visible at once: on the left a tall tidy stack of cards all bearing the same identical oxblood circular stamp mark, in the centre the card being stamped, and on the right a wire wastebasket overflowing with discarded cards, a few caught mid-fall. One single card in the stamped stack is turned over to show a small hand-drawn schematic sketch on its back, the only one with any detail. Midground: an open ledger, a magnifying glass on a brass-free matte-black stand, a ceramic mug, a small potted fern, a desk calendar with its pages fanned. Background in soft focus: tall slate-gray filing shelves with gaps where folders have been removed, and a window. Warm tungsten lamp light from the upper-left at about 3200K, cool daylight from the window on the right at about 5600K, long diagonal shadows across the bench. Palette of warm white, light oak, slate gray, with sage-green and oxblood accents. Mood: quiet, watchful, slightly tired but alert, a long audit partway through. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
Red Hat, SUSE and Ubuntu publish over 108 million "not affected" statements, and your scanner can hide findings on their say-so. A new study found most give no specific reason, and 281,259 Red Hat files were withdrawn by deletion.

Full piece linked in bio.

#vulnerabilitymanagement #softwaresupplychain #devsecops #linux #infosec #VEX
-->
