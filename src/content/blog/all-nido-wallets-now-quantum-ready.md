---
title: "Nido: Now Quantum-Ready"
category: Protocols
lede: "All new Nido wallets are now quantum-ready with dual-signing: the same simple, secure fingerprint or face scan as before now signs every transaction with two keys: the WebAuthn standard used previously, plus now a quantum-hardened ML-DSA-65."
author: elizabeth-engelman
authorBio: Principal Engineer at The Aha Company; lead engineer on Nido since July 2026
date: December 15, 2026
readMinutes: '3'
cover: /images/covers/all-nido-wallets-now-quantum-ready.webp
coverCaption: ''
relatedWork: /open-source/nido
relatedWorkLabel: "Nido: advanced security, unmatched approachability. The web's next authentication system, for humans and agents. Built on Stellar."
audience: Protocols and products
network: Stellar
description: "All new Nido wallets are now quantum-ready with dual-signing: Nido's gorgeous passkey flow signs with both WebAuthn and a quantum-hardened ML-DSA-65."
---

## TL;DR

* Hybrid passkey + ML-DSA accounts by default, and every transaction needs both signatures.
* No seed phrase: the ML-DSA key is derived from the passkey via the WebAuthn PRF extension each time you sign, so nothing is stored, and it follows the passkey to your other devices.
* One prompt to sign: a send is still a single fingerprint.
* Verified on-chain by Perch’s perch-mldsa-verifier, using the protocol 30 host function.
* Recovery works for these accounts too: it replaces both keys. It’s not in the video, since it involves trusted friends and a waiting period.
* Devices whose passkey doesn’t support PRF yet fall back to passkey-only, and the wallet tells the user up front.

<div class="videoWrapper">
  <iframe src="https://www.youtube-nocookie.com/embed/z6I98rHW1m4?si=bsRqz1Hc9FBUnqlC" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

## Everyone: Post-Quantum, Now

Two weeks ago, the US National Security Agency [urged everyone](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) (or at least: everyone who maintains computer systems) to update to quantum-ready cryptography. AI and quantum computing advances will soon break the cryptography that protects most computer systems.


> Adversaries are already collecting encrypted information to decrypt once the capabilities become available.

Within our own spheres, we saw the mad scrabble to comply. All hands on deck, breakneck chatter in the Slack threads, community calls to get the word out, and for those of us who maintain wallets: an urgent request from an SDF Project Manager to update to quantum-ready cryptography.

## Stellar is uniquely positioned

As SDF communicated in [their own blog post](https://stellar.org/blog/foundation-news/stellars-quantum-preparedness-update), Stellar is ready to meet this moment. [Protocol 30](https://stellar.org/blog/developers/introducing-bell-protocol-30-on-stellar) has been [live on mainnet](https://developers.stellar.org/docs/networks/software-versions) since November 23, 2026, adding [post-quantum cryptography](https://github.com/stellar/stellar-protocol/blob/master/core/cap-0087.md) as a core primitive.

Specifically, it adds [ML-DSA-65](https://en.wikipedia.org/wiki/ML-DSA) cryptographic keys to Stellar's contracts and contract-based accounts.

Such accounts are not the default on Stellar yet. Also called "C- accounts" (because they start with the letter C), "smart accounts" or "passkey accounts", Stellar has had the foundational capability to support these [for two years](https://meridian.stellar.org/sessions/2024/enabling-defi-adoption-through-passkeys), but ecosystem rollout has been slow. 

Stellar is aware of this, which is why they have accelerated the rollout of the rest of their quantum-preparedness plan, as outlined in their blog post.

## Nido is uniquely positioned

Enter Nido.

We'll just come out and say it: Nido is the most advanced and capable smart account wallet on Stellar.

We've been working hard on upgrading not just how signing happens on Stellar, but how authentication can work for the entire web and the entire agentic web, since February (starting out as the innocuously-named [g2c](https://communityfund.stellar.org/dashboard/submissions/recoFPcf15Bm06ynq)). We have a ton of ideas about how passkeys, policies, grants, revocation, recovery, and security can work.

No classic "G- account" quantum-readiness yet? No problem. Nido makes smart accounts usable now.

And we've had quantum-readiness baked into our architecture all along.

## Post-Quantum since before Stellar

Before Stellar launched Protocol 30 with ML-DSA keys, we implemented ML-DSA [within a smart contract](https://github.com/nidohq/nido/issues/142) so that we could get ahead of this transition.

It's been part of our architecture and roadmap, but it wasn't "turned on". It wasn't in the UI, and we were thinking that adding a quantum-hardened key would be an opt-in, per-user, down the road.

Last week improved those plans.

With all the urgency around upgrading to post-quantum systems, we decided to **make quantum-readiness the default.** Don't wait for people to opt-in, and don't let them opt-out.

Now when you sign up for Nido, you get two keys:

1. The same WebAuthn PRF key as before. WebAuthn is the standard that allows websites and apps to use passkeys, based on your fingerprint or face and held in a secure enclave on your device, rather than passwords.
2. Use that WebAuthn key as a seed to derive an ML-DSA key.

Then every transaction signs with both. Dual-signing. If one key gets compromised (because of advanced quantum systems and AI, say), the other one acts as its backup.

Best of all, this all still uses the uber-user-friendly "no seed phrase" architecture that we love about Nido. Your passkey——your fingerprint, your face——acts as your authentication layer. No seed phrase to write down, nothing to forget. You can still enlist the help of friends to get you back in, if you get locked out or hacked.

## One caveat

If you're on a device or browser that [doesn't support PRF](https://caniuse.com/?search=prf), then we can't generate the ML-DSA key. In this case, Nido falls back to passkey-only, the way it worked before, and gives you a warning.

## Try it

Live on testnet:

* [test.nido.fyi](https://test.nido.fyi)

Ready on mainnet:

* [get an invite](/contact)

Expect ungated mainnet later this week.
