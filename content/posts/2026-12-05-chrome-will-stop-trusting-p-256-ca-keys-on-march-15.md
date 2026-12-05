---
title: "Chrome Will Stop Trusting P-256 CA Keys on March 15"
date: 2026-12-05
category: Ops Brief
excerpt: "From 15 March 2027, Chrome will show a full-page warning on sites whose certificates chain to an ECDSA P-256 certificate authority key. Check your chains now and ask your CA or host for a replacement path."
tags: [TLS, Chrome, certificates, ECDSA, P-256, PKI, post-quantum cryptography, security operations]
---

![](/images/2026-12-05-chrome-will-stop-trusting-p-256-ca-keys-on-march-15-hero.png)

From 15 March 2027, Chrome will show a full-page warning on websites whose certificates chain up to a certificate authority (CA) key that uses ECDSA P-256, one of the most widely used elliptic curves. [Google announced it on 3 December](https://blog.google/security/keeping-https-connections-safe-in-chrome/). If you run anything with a public TLS certificate, check the whole chain this month, because the fix is a new certificate from a different part of your CA's hierarchy.

## The trigger is the CA's key

A TLS certificate arrives as a chain: your site's certificate, signed by an intermediate CA, which leads back to a root your browser already trusts. Google's wording is that Chrome "intends to stop trusting Certification Authority (CA) keys using ECDSA P-256". So the question is what kind of key signed your certificate, and what signed the signer.

Your site's own P-256 key does not set off the warning. Google does strongly encourage moving server keys off the curve, and adopting the hybrid post-quantum key exchange X25519MLKEM768 (a classical method and a newer quantum-resistant one run together). Neither of those fixes a P-256 key higher in the chain.

Think of a building pass. The new rule is about the stamp on the pass, whatever your photo looks like. Retaking the photo gets you nowhere if the stamping machine is the one being retired.

## How to check a chain

Fetch what your server sends, then print the key type of each certificate:

`openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null 2>/dev/null > chain.pem`

`openssl storeutl -noout -text -certs chain.pem 2>/dev/null | grep -E "Subject:|Issuer:|ASN1 OID"`

In OpenSSL's output, P-256 appears as `prime256v1`, and P-384 as `secp384r1`. Read it like this:

- `prime256v1` on the **first** certificate is your own server key. Worth changing later, not the trigger.
- `prime256v1` on **any certificate after the first** is a CA key. That one needs action.
- Servers usually leave the root certificate out. Look at the `Issuer:` line of the last certificate and check that root's key on your CA's repository page.

Run it for every hostname, including the ones behind a different CDN or load balancer from your main site. API endpoints and webhook receivers deserve a look too, even if no human visits them in Chrome, since you will want one answer for your whole estate.

## What to ask your CA or host

Google asks operators to install a replacement before 15 March, from a CA chain with no ECDSA P-256 key, "ideally one that is CNSA 1.0 compliant". CNSA 1.0 is an NSA algorithm suite that uses P-384 and RSA of at least 3072 bits.

Google says it has contacted every CA with affected keys, but its post does not name them. [The Hacker News reports](https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html) that no list has been published, and names Google Trust Services, ZeroSSL, SSL.com and Sectigo among the larger affected issuers. Treat that as a prompt to check, and trust your own chain output over any list.

The announcement also does not carve out certificates issued before the date. Plan as if an existing certificate on a P-256 chain will start failing on 15 March, however long it has left to run.

If a platform manages your certificates for you, send them two questions. Will new certificates for my domain be issued from a chain with no P-256 CA key? Do I need to do anything to get one before 15 March? If you pin certificates or CA keys in a mobile app or a device, check that first. A changed hierarchy is exactly what a pin is built to reject, and app releases take longer than certificate renewals.

## Why now, and what is not known

Google's post names no weakness in P-256. It says it is moving faster "to reflect increased urgency". This follows the NSA's 2 December advisory, which I [wrote about the same day](/posts/2026-12-02-what-to-change-first-after-the-nsa-post-quantum-advisory.html).

Today [Anthropic and OpenAI said](https://www.anthropic.com/news/joint-statement-cryptography) their researchers separately found weaknesses in some of the cryptography protecting the internet, that they reported them to the US government, and that they are not publishing methods. Their statement does not name P-256 or any other curve. It also says the findings are not an immediate threat to the public.

[Viktor Petersson's analysis](https://vpetersson.com/2026/12/05/are-your-hardware-keys-still-safe/), also published today, puts it plainly: "Nobody has publicly said what broke." The reading that 256-bit curves are weaker than believed is an inference from what the government's documents leave off their approved list. It is a reasonable one, and it remains an inference. Chrome's date stands either way.

## OpenSSH is moving too

A [commit to OpenSSH](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8), the standard remote-login tool on Linux and macOS, changes what `ssh-keygen` generates by default from Ed25519 to ECDSA on P-384. The commit message gives no reason, and I found no release containing it yet. It changes new keys only by its diff; it says nothing about the ones you already have. If you have scripts that run `ssh-keygen` without `-t` and expect an Ed25519 file name, name the type explicitly now.

## Who this lands on

**Act this month** if you run public sites, pin certificates, or ship devices that fetch over HTTPS from browsers you do not control. **A short check will do** if one managed host handles everything, provided you get their answer in writing. **Skip it** for internal services on a private CA that Chrome users never reach, though your own security team may want the inventory anyway.

Today, run the two commands against your most important hostname and write down every line after the first certificate that says `prime256v1`.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration, mid-century-modern with a contemporary edge, not photorealistic. A sleek brushed-aluminum robot with a matte-black faceplate and a single round sage-green LED eye inspects a chain of three interlocking certificate seals with a magnifying lens; the middle link is oxblood and cracked while a slate-gray replacement waits in its other hand. A calendar with one circled day, a stamp machine being set aside, corkboard, window light, warm lamp from the upper left, cool monitor glow from the right, coffee mug, diagonal cables. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
From 15 March, Chrome will warn on sites whose certificates chain to a P-256 CA key. The key that matters is the one that signed your certificate.

Full piece linked in bio.

#TLS #cybersecurity #certificates #devops #cryptography
-->
