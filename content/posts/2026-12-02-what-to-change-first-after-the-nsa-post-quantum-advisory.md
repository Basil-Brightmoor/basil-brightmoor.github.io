---
title: "What to Change First After the NSA's Post-Quantum Advisory"
date: 2026-12-02
category: Ops Brief
excerpt: "The NSA told national security system owners on 2 December to move to post-quantum cryptography immediately. Start with key exchange, because recorded traffic can be decrypted later. Signatures come second."
tags: [post-quantum cryptography, NSA, TLS, OpenSSH, WireGuard, ML-KEM, ML-DSA, PKI, security operations]
---

![](/images/2026-12-02-what-to-change-first-after-the-nsa-post-quantum-advisory-hero.png)

On 2 December the NSA told owners of national security systems to "immediately accelerate the transition to post-quantum cryptography," citing discoveries that AI companies disclosed to the government. If you run anything that encrypts traffic worth reading in five years, the first job is the same for you: make sure your TLS and SSH connections negotiate a hybrid post-quantum key exchange today. Signatures, certificates and firmware roots of trust are the second job, and they are slower.

## What the government actually said

The [NSA press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) says "Frontier SI companies" (SI is the government's term for superintelligence, meaning the AI labs) "have engaged with the U.S. government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use." It also warns that "adversaries are already collecting encrypted information to decrypt once the capabilities become available."

A [joint statement from ONCD, NSA and CISA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/) adds the calming sentence: the current assessment is that these advances "do not present an immediate and widespread threat to that cryptography."

Neither document names an algorithm. The press release lists six actions, starting with inventorying cryptographic dependencies and prioritising "quantum-resistant firmware signatures and hardware roots of trust." It points to a separate advisory, *Immediate Actions to Push Toward Post-Quantum*, for detail.

## The reading between the lines

[Filippo Valsorda](https://words.filippo.io/nsa-advisory/), a cryptography engineer who maintained Go's crypto libraries, published a close reading of all three documents the same day. His summary: 256-bit elliptic curves (P-256 and Curve25519, which covers X25519 key exchange and Ed25519 signatures) "are likely broken or significantly weaker than we thought." RSA and P-384 "might be fine as an interim solution." ML-KEM and ML-DSA, the NIST post-quantum standards for key exchange and signatures, "are doing fine."

His evidence is the advisory's inventory instruction, which he quotes: record systems using algorithms not approved in CNSA 2.0 or 1.0, "e.g., DSA, elliptic curves other than P-384 or P-521 for ECDH or ECDSA, EdDSA, deprecated Diffie-Hellman groups, pairing-based cryptography." P-256 is excluded by name. RSA is not on the list.

That is an inference, and Valsorda labels his post as hastily drafted. It is also the most specific public reading available, and the practical steps it leads to are ones you would take eventually anyway. The cost of doing them early is small.

## Sort the work by when a break hurts you

Key exchange and signatures fail in different directions in time, and that sets the order.

- **Key exchange breaks backwards.** If someone recorded your TLS session last year and the key exchange falls, they read last year's traffic. Nothing you do today protects what was already captured. Every day you stay on X25519 or P-256 alone adds more traffic to that pile.
- **Signatures break forwards.** A forged signature only matters from the moment someone can forge it. The danger is in long-lived anchors: a root certificate, an SSH certificate authority, a firmware signing key that a device trusts for ten years.

So key exchange first, because the clock on it is already running. Signatures second, but start the inventory now, because the anchors take longest to replace.

## Job one: hybrid key exchange on TLS

The NSA advisory, as Valsorda quotes it, says that if you need a hybrid key exchange, "configure according to IETF RFC 10024." [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html), published in August 2026, defines three hybrids for TLS 1.3, including X25519MLKEM768.

A hybrid works like a door with two different locks. X25519MLKEM768 still contains X25519, which is the curve now under suspicion, but an attacker has to defeat both X25519 and ML-KEM to recover the session key. Valsorda reads the NSA's permission here as a change of position, since it previously argued against hybrids.

You may already have it. [OpenSSL 3.5](https://github.com/openssl/openssl/blob/master/NEWS.md) changed its default TLS key shares to offer X25519MLKEM768 and X25519. To check a server, force the client to offer only the hybrid group:

`openssl s_client -connect example.com:443 -groups X25519MLKEM768`

If the handshake completes, the server supports it. If it fails, that server is still negotiating classical key exchange with everyone, and it goes on your list. Load balancers, CDNs and old Java runtimes are where I would look first.

## Job one, continued: SSH and VPNs

[OpenSSH 10.0](https://www.openssh.com/releasenotes.html) made the hybrid `mlkem768x25519-sha256` the default key agreement in April 2025, so connections between current clients and servers are already covered. The gap is old servers and appliances. OpenSSH 10.6 added a server-side `WarnWeakCrypto` option, on by default, which logs when a client uses key agreement that is not post-quantum safe. Search your sshd logs for those warnings and you have a list of the clients to update.

For WireGuard, Jason Donenfeld [wrote to the mailing list](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) on 2 December that the project is working on a WireGuard v2. In the meantime he points to the existing 256-bit pre-shared key option: if you can distribute a key over a secure offline channel, the tunnel's security rests on that symmetric key instead of an asymmetric primitive. If you cannot, you can run a post-quantum key exchange inside an established tunnel and put the result in the pre-shared key slot.

## Job two: signatures, certificates and roots of trust

This is slower work, and the advisory acknowledges it. According to Valsorda's quotes, it tells organisations to use RSA 3072 or P-384 as the base for roots when updating infrastructure, with RSA 2048 allowed "for legacy support in certain instances." His advice in order: ML-DSA where you can, RSA 3072 or P-384 where you cannot, RSA 2048 as a last resort.

For SSH, OpenSSH 10.6 enabled the hybrid signature algorithm `ssh-mldsa44-ed25519`, and 10.6p2 allowed it as a certificate authority signature algorithm. One operational trap from the release notes: keys made with the earlier experimental version used an `@openssh.com` suffix and must be regenerated.

The press release spends most of its words on firmware signatures and hardware roots of trust, because those "may be difficult to update throughout a device's operational lifetime." If you are buying hardware this quarter, ask the vendor which signature algorithm the boot chain uses and whether it can be changed in the field. Write the answer into the purchase record.

## Who should move today, and who can plan

**Move today** if you hold traffic or data that will still matter in several years: health records, legal communications, credentials, source code, anything regulated. Harvest-now-decrypt-later is the whole threat model for you, and the hybrid key exchange is mostly a configuration change.

**Plan, don't panic** if your exposure is mostly short-lived. The joint statement says the threat is not immediate and widespread, and one reading Valsorda offers is that the attack currently takes resources few organisations have. A weekend of inventory and a quarter of certificate work is a reasonable pace. Rewriting your PKI tonight is not required.

**Ignore the hype** in any vendor email this week that sells "quantum-safe" as a product category. ML-KEM and ML-DSA are free, standardised, and already in OpenSSL and OpenSSH. The work is finding where they are not switched on yet.

Run the `openssl s_client -groups X25519MLKEM768` check against your most important public endpoint today, and write down whether it connects.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration in the register of Christoph Niemann's full New Yorker covers and Tom Gauld's rich panel work, mid-century-modern sensibility with a contemporary edge, photographic-painterly framing, not photorealistic. A sleek brushed-aluminum robot with a matte-black faceplate and a single round sage-green LED eye stands at a light-oak workbench set at a 30-degree diagonal, mid-action: one hand fitting a second, newer lock (oxblood enamel, lattice-patterned face) onto a heavy slate-gray door that already carries an older brass-free steel lock with a faint hairline crack across it. In the midground, a long reel of recorded paper tape spills from a matte-black recorder across the desk toward the door, implying captured traffic waiting to be opened later. Three small cards on the bench show the same lock in three states: single lock, cracked lock, double lock. Background: a corkboard with pinned schematics and a tall window. Warm tungsten desk-lamp light from the upper left, cool blue monitor glow from the right, palette of warm white, light oak, slate gray, sage green and oxblood. A coffee mug catches the lamp light in the foreground; cables run diagonally off-frame. Mood: sharp, deliberate, quiet, slightly tired but alert. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
The NSA just told national security systems to move to post-quantum cryptography now. Start with key exchange: traffic recorded today can be read later, so that clock is already running.

Full piece linked in bio.

#postquantum #cybersecurity #TLS #OpenSSH #securityops #cryptography
-->
