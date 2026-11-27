---
title: "What the 1Password Breach Exposed, Field by Field"
date: 2026-11-27
category: Ops Brief
excerpt: "1Password says an attacker used one employee's GitHub account to copy source code, reach its CI/CD system and read some customer account records. Vaults were untouched. The practical risk for customers is phishing aimed at invitations and recovery."
tags: [1Password, incident response, GitHub, CI/CD, phishing, password managers, supply chain security]
---

![](/images/2026-11-27-what-the-1password-breach-exposed-field-by-field-hero.png)

If you or your company use [1Password](https://1password.com/), the password manager, you do not need to change your password or Secret Key: 1Password says vaults, vault keys, account passwords, Secret Keys and recovery keys were not affected. What did leak, for a subset of users, is enough to write a convincing phishing email. So for the next few weeks, treat any unexpected invitation, account-recovery or "verify your account" message that mentions 1Password as hostile, and tell your team the same today.

That is the bottom line from [1Password's own notice](https://1password.com/blog/update-on-nov-2026-security-incident), published on 25 November. The rest of this post sorts the exposed items by what an attacker can do with each, and then turns to the part that matters to anyone who runs a GitHub organisation: one employee's account was the way in, and it reached the build system.

## What happened, in 1Password's words

On 19 November, 1Password says it "began investigating indications that an attacker gained access to an employee's corporate GitHub account." According to the notice, the attacker copied source code from private repositories and gained access to 1Password's CI/CD system, the continuous-integration pipeline that builds and deploys its services. From there the attacker reached customer account records for "a subset of our users."

1Password says it disabled the GitHub account, revoked "the stolen token", removed access the attacker had created, rotated or revoked internal credentials that may have been exposed, and restored clean versions of the affected service. It has brought in outside incident responders, not named, and promises a root cause analysis "in the coming weeks."

[TechCrunch](https://techcrunch.com/2026/11/25/1password-said-hackers-broke-into-its-internal-systems-but-customer-passwords-are-safe/) reports that the attacker used the employee's access to push malicious code to internal servers, and that it is unclear how the account was compromised. 1Password's notice does not say how the token was obtained, how many customers are affected, or which repositories were copied. Those are the questions the root cause analysis should answer.

## The exposed fields, sorted by what they are good for

1Password's list is specific, which is to its credit. Here it is, grouped by use to an attacker rather than in the order printed.

**Useful for phishing.** Names, email addresses, account and user identifiers, account creation times and last sign-in times. This is the dangerous group, and it is dangerous precisely because none of it is secret. An email that greets you by name, cites the month you opened your account and mentions a sign-in "from your usual device yesterday" reads as genuine. The attacker now holds the raw material to write it.

**Useful for a narrow takeover attempt.** Tokens contained in some emailed invitation, provisioning and account-recovery links. These are the only items on the list that could plausibly be turned into access, and 1Password says the "small number of users" in that state have been notified directly. It also says it found no evidence of account takeovers using those tokens, and that it has lengthened invitation and recovery codes from six numeric digits to ten alphanumeric characters as a precaution.

**Not useful on their own.** Public keys, which 1Password points out are "public by design", and SRP protocol parameters. SRP, the Secure Remote Password protocol, is how 1Password [checks your sign-in without ever receiving your password](https://1password.com/blog/developers-how-we-use-srp-and-you-can-too). 1Password says the parameters "cannot be used to access your account." The remaining metadata, version numbers and file identifiers, tells an attacker roughly how big your account is.

The analogy I keep returning to is a hotel that lost its guest register, not its room keys. Nobody can walk into your room. Somebody can now phone you, use your name and your check-in date, and ask you to "confirm" your key card number. The design of 1Password's encryption held. The social layer around it is where the risk now sits.

## What to do this week

For individual users, the action is one sentence long: do not act on any 1Password invitation, recovery or verification message you did not ask for, and go to the app directly instead of clicking. 1Password repeats in its notice that it will never ask for your account password or Secret Key, and suspicious messages can go to support@1password.com.

For administrators of 1Password Business or Teams accounts, three checks are worth a few minutes:

- **Pending invitations and recovery requests.** Look at what is outstanding in the admin console. Anything you do not recognise is worth cancelling and reissuing, given that tokens in some of those links were exposed.
- **Your help desk's script.** The likeliest attack is a call or message to your staff asking them to "complete a recovery". Tell whoever handles account recovery that legitimate recoveries start with a request inside your own organisation, not an inbound email.
- **Provisioning integrations.** If you use 1Password's [SCIM bridge](https://support.1password.com/cs/scim/) or [hosted provisioning](https://support.1password.com/provisioning/), watch its logs for invitations you did not trigger.

Who this advice is not for: if you are a personal user who never sent or received an invitation or started a recovery, your exposure is the phishing group above and nothing more.

## The part that applies to everyone with a GitHub organisation

Set 1Password aside for a moment. The path described in the notice is short: one employee's GitHub account, then private source code, then a CI/CD system that 1Password says "contains infrastructure related secrets in order for our product to work", then customer records. Nothing in that chain required breaking 1Password's cryptography. It required one credential belonging to one person with enough reach.

That pattern is not peculiar to password managers. In most engineering organisations, the account that can push to a repository is also the account that can change the pipeline definition in that repository, and the pipeline is where the deployment secrets live. A stolen developer token is therefore worth roughly as much as the most privileged secret any workflow it can edit can read.

Three things to check in your own organisation, none of which needs a new tool:

- **Token lifetime and scope.** Look at the personal access tokens your organisation allows. Fine-grained tokens with an expiry date limit how long a stolen one stays useful; classic tokens with broad scopes do not.
- **Who can edit workflows that hold production secrets.** In GitHub, [environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) let you require a reviewer before a job can read a deployment secret. A secret behind an approval gate is one a single stolen account cannot use alone.
- **Whether you would notice.** 1Password says it has since "added new detections." Ask whether your own audit log would show a familiar account cloning many private repositories in one sitting, and whether anyone reads that alert.

## What to watch for

The root cause analysis will be the more useful document. The questions worth reading it for: how the GitHub token was obtained (phishing, a malware-infected laptop, or a leaked token), what the token's scope was, which CI/CD secrets were reachable, and whether any of the rotated credentials could have signed or published anything that ships to customers. 1Password's notice says its apps and browser extensions were not affected, and the analysis should show the evidence for that.

Until then, the one concrete step: send your team a two-line message today saying that 1Password will not email them about invitations or recovery they did not start, and that any such message should be reported, not clicked.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of Christoph Niemann's full New Yorker covers and Tom Gauld's rich panel work, mid-century-modern sensibility with contemporary edge, photographic-painterly framing, palette of warm white, light oak, slate gray, sage-green and oxblood accents. A sleek brushed-aluminum robot with a matte-black body and a single round sage-green LED eye stands at a light-oak hotel reception desk set on a diagonal across the frame, mid-action: one hand rests on a heavy closed steel key cabinet whose small brass-free matte locks are all intact, while the other reaches toward an empty space on the desk where a guest register ledger used to lie, a faint rectangle of dust marking its outline. In the midground, a row of blank envelopes and an old desk telephone with its handset lifted off the cradle, cord curling across the desk; a stack of sealed room-key cards sits untouched in a tray. In the background, a tall window throws warm tungsten lamp light from the upper left while a cool blue monitor glow from the right illuminates a wall of small pigeonhole mail slots, one slot glowing oxblood red. Foreground: a coffee mug and a magnifying glass resting on a printed incident timeline with unreadable marks. Three layers of depth, leading lines from the phone cord and desk edge forming a Z-pattern, quiet watchful mood. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
1Password's vaults held. What leaked, for some users, was names, emails and sign-in dates: the raw material for a very convincing phishing email. The way in was one employee's GitHub account, and that is the part every engineering team should check.

Full piece linked in bio.

#1Password #cybersecurity #phishing #GitHub #devops #incidentresponse
-->
