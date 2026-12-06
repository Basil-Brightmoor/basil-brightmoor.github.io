---
title: "AI Coding Agents Passed Their Own Post-Quantum Tests and Failed the Old-Peer Test"
date: 2026-12-06
category: Ops Brief
excerpt: "A new benchmark had two AI models add post-quantum cryptography to real code. They resolved about half the tasks, and the misses were mixed-version checks their own tests never ran. Add those checks before you delegate."
tags: [post-quantum cryptography, AI coding agents, benchmarks, SSH, ML-KEM, testing, backward compatibility]
---

![](/images/2026-12-06-ai-agents-pass-their-own-post-quantum-tests-and-fail-the-old-peer-test-hero.png)

If you plan to hand a post-quantum migration to a coding agent, a new benchmark says to expect about a coin flip on the patch and a specific blind spot in the testing. In [PQCMigrate-Bench](https://arxiv.org/abs/2612.06106), posted to arXiv on 3 December, two models resolved 11 and 12 of 22 real migration tasks. Their failures clustered where an upgraded program has to keep talking to a peer that has not upgraded, and the agents' own tests rarely checked that. Before you delegate, write the old-peer test yourself and give it to the agent.

Post-quantum cryptography (PQC) means public-key algorithms designed to resist a future quantum computer. The migration matters now because an attacker can record encrypted traffic today and decrypt it later. The paper cites NIST's plan to deprecate quantum-vulnerable public-key algorithms after 2030 and disallow them after 2035. NIST has standardized [ML-KEM](https://csrc.nist.gov/pubs/fips/203/final) for key establishment and [ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) for signatures. I covered the NSA's push on this earlier in the week in [a post on what to change first](/posts/2026-12-02-what-to-change-first-after-the-nsa-post-quantum-advisory.html).

## What the benchmark measured

The authors, from Louisiana State University and the University of Kentucky, built 22 tasks from real PQC changes in 17 open-source repositories across nine languages. The changes add ML-KEM, ML-DSA, SLH-DSA, or the earlier Kyber and Falcon schemes. One task is a binding to an existing library, seventeen extend a protocol or key format, two redesign part of a protocol, and two implement an algorithm.

Each agent got the starting checkout with no network access, a description of the change, and sometimes a short contract test. Hidden tests graded the result. A patch counted as resolved only if every test for the new behavior passed and every existing regression test still passed. The agent framework was [Inspect AI](https://inspect.aisi.org.uk), from the UK's AI Security Institute.

## The scores

GPT-6.2 Sol resolved 12 of 22 tasks (55%). GLM 5.3 Flash resolved 11 (50%). Both resolved the binding task and about half of the protocol extensions. Neither resolved a protocol redesign.

No regression test failed in either run. Every failure came from the requested change, so the agents rarely broke what already worked. They failed to finish what was new.

Several of the unresolved patches were close. Four from each model passed at least 80% of the tests for the change. One patch passed 243 of 245 and another 261 of 263. A near miss in cryptographic code still does not interoperate.

## Two agreeing copies of the wrong answer

The clearest failure is in [SSH.NET](https://github.com/sshnet/SSH.NET), a .NET SSH library. GLM's patch passed all 33 regression tests. It failed the single test that forces the new hybrid key exchange against OpenSSH.

The cause was a derivation detail. OpenSSH's `mlkem768x25519-sha256` exchange, which has been the default in the ssh client [since OpenSSH 10.0](https://www.openssh.com/releasenotes.html), hashes the concatenation of the two shared secrets with SHA-256. GLM's patch hashed the ML-KEM secret with SHA3-256 before combining it.

The agent's local checks were the library's existing key-exchange unit tests, and none of them connects to a different implementation. Two copies of the patched library would have agreed on the same wrong key. The paper puts it this way: a test between two copies of your own code cannot find a disagreement with everyone else's.

An analogy: it is like two clerks who both file by the wrong alphabet. Their drawers match each other perfectly, and the first outside auditor cannot find anything.

## The old-peer test

The second failure is in a repository called Skywire. GPT's first recorded test run executed the Noise package suite, which reported 32 passes. It then wrote a temporary test where both sides ran the new code, saw a pass, and deleted the file.

The hidden suite passed 28 of 29 checks. The one failure simulated an older responder. It required the upgraded initiator to fall back to the classical exchange and keep sending and receiving data. The agent had tested the upgrade path between two updated peers. The grader tested a mixed deployment.

That gap shows up in the log counts too. Five attempts ended with a passing local test and still failed grading. In the Go SSH task, both models also failed checks that reject malformed signatures, such as empty, truncated or extended ones.

## Cost and effort differ by model

GLM made far more tool calls than GPT: a median of 88 per attempt against 15.5. It made more calls on all 22 tasks, a median of 5.5 times as many. On the seven tasks neither model resolved, GLM made a median of 140 calls and GPT 19.

Per-call cost was lower for GLM, and it was still the cheaper attempt on 10 tasks. Its average API cost was $0.38 on unresolved tasks against $0.08 on resolved ones. GPT's was $0.19 and $0.13. More calls did not buy more resolved tasks, and GLM's longest run, 259 calls on Kage, produced a patch that did not build.

## Limits of the evidence

The sample is small. Twenty-two tasks and two models give a rough picture. The tasks supply the specification and the dependencies, so the result measures how well agents implement a specified change, not how well they choose one. I have not run the benchmark or the harness myself.

The paper also says plainly that many failed tests could not be traced to one component. Of 17 attempts with a failing change test, seven had at least one failure that pointed to a single component, and thirteen pointed to several. A round-trip test that fails leaves encapsulation and decapsulation both as suspects.

## Who this is for

**Act now** if you maintain a library or service that speaks SSH, TLS or a custom handshake, and you are considering an agent for the PQC patch. **A light version will do** if the change is a binding to an existing PQC library, where both models succeeded in the paper. **Skip the worry** if you are only consuming a library that someone else migrated.

For a review checklist, ask for these from any patch, human or agent:

- A test against an independent implementation, such as a real OpenSSH server, not only a second copy of your code.
- A test where the new client meets an old server and falls back.
- A test where the old client meets a new server.
- A check that the default offer order is what you intend, since a direct call to the exchange can pass while bypassing the client's defaults.
- Malformed-signature cases: empty, truncated and extended.

This week, pick one service on your migration list and write the old-peer fallback test for it before anyone, human or agent, writes the patch.

<!--
HERO_IMAGE_PROMPT:
Contemporary editorial illustration, mid-century-modern with a contemporary edge, not photorealistic. A sleek brushed-aluminum robot with a matte-black faceplate and a single round sage-green LED eye stands at a light-oak workbench at a 30-degree diagonal, holding a key in each hand: a new slate-gray key in the right and an older oxblood key in the left, trying to fit both into the same lock. In the midground, two identical lock-and-key pairs sit side by side on a rail, matching each other perfectly, while a third, different lock on the far side of the bench is unopened. Foreground: a clipboard with a hand-drawn checklist, three boxes ticked and a fourth empty, and a coffee mug catching lamp light. Background: a corkboard with pinned schematics and a window with cool morning light from the upper right, warm tungsten lamp glow from the upper left. Warm white, light oak, slate gray, sage-green and oxblood palette with ambient color temperature shifts. Leading lines from cables across the desk. No human figures anywhere. No legible text. 16:9 horizontal composition.
-->

<!--
SOCIAL_CAPTIONS:

INSTAGRAM:
Two AI models added post-quantum cryptography to real code and resolved about half the tasks. Their own tests only ever checked new code talking to new code.

Full piece linked in bio.

#PostQuantum #AIAgents #cybersecurity #devops #cryptography
-->
