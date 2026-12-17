---
title: "Nido: Now Quantum-Ready"
category: Protocols
lede: "All new Nido wallets are now quantum-ready with dual-signing. The same simple, secure fingerprint or face scan as before now signs every transaction with two keys: the WebAuthn-standard key used previously, plus a quantum-hardened ML-DSA-65 key."
authors:
  - id: elizabeth-engelman
    bio: Principal Engineer at The Aha Company; lead engineer on Nido since July 2026
  - id: chad-ostrowski
    bio: CTO at The Aha Company; Product Manager on Nido
date: December 17, 2026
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

We saw the whole Stellar community mobilize. All hands on deck, breakneck chatter in the Slack threads, community calls to get the word out, and for those of us who maintain wallets, a question: wen post-quantum?

## Stellar is uniquely positioned

As Stellar Development Foundation (SDF) communicated in [their own blog post](https://stellar.org/blog/foundation-news/stellars-quantum-preparedness-update), Stellar is ready to meet this moment. [Protocol 30](https://stellar.org/blog/developers/introducing-bell-protocol-30-on-stellar) has been [live on mainnet](https://developers.stellar.org/docs/networks/software-versions) since November 23, 2026, adding [post-quantum cryptography](https://github.com/stellar/stellar-protocol/blob/master/core/cap-0087.md) as a core primitive.

Specifically, it adds [ML-DSA](https://en.wikipedia.org/wiki/ML-DSA) signature verification to Stellar's contracts and contract-based accounts.

Such accounts are not common on Stellar yet, and they're not the default. Also called "C- accounts" (because they start with the letter C), "smart accounts" or "passkey accounts", they have been possible on Stellar [for two years](https://meridian.stellar.org/sessions/2024/enabling-defi-adoption-through-passkeys), but ecosystem rollout has been slow. And "classic accounts" (also called "G-accounts" because they start with the letter G) will likely always be a part of Stellar's architecture; indeed, most Stellar wallets still focus exclusively on these accounts. Protocol 30 did not add post-quantum signing to them.

SDF knows this: post-quantum C-accounts are a good start, and it was impressive that Stellar already had some post-quantum readiness at the time of the NSA warning. Their reaction to the NSA announcement was to highlight this capability, to speed up the rest of their quantum-preparedness roadmap, and, as outlined in chats with teams like us, to hopefully use this moment to accelerate the rollout of smart accounts, in partnership with wallets like Nido.

## Nido is uniquely positioned

We'll just come out and say it: Nido is the most advanced and capable smart account wallet on Stellar.

We've been working hard to upgrade not just how signing happens on Stellar, but how authentication can work for the entire web and the entire agentic web, since February (starting out with the decidedly-bland name [g2c](https://communityfund.stellar.org/dashboard/submissions/recoFPcf15Bm06ynq)). We have a ton of ideas about how passkeys, policies, grants, revocation, recovery, and security can work.

No G-account quantum-readiness yet? No problem. Nido makes smart accounts usable today.

And we've had quantum-readiness baked into our architecture all along.

## Post-Quantum since before Stellar core

Before Stellar launched Protocol 30 with ML-DSA keys, we implemented ML-DSA [within a smart contract](https://github.com/nidohq/nido/issues/142) so that we could get ahead of this transition.

It's been part of our architecture and roadmap, but it wasn't "turned on". It wasn't in the UI, and we were thinking that adding a quantum-hardened key would be an opt-in, per-user, down the road.

Last week improved those plans.

With all the urgency around upgrading to post-quantum systems, we decided to **make quantum-readiness the default.** Don't wait for people to opt-in, and don't let them opt-out.

Now when you sign up for Nido, you get two keys:

1. The same passkey as before, created using the WebAuthn standard (the [now-ubiquitous](https://caniuse.com/?search=webauthn) standard that allows websites and apps to use your fingerprint or face, generating a keypair that gets stored in a secure enclave on your device).
2. A second ML-DSA-65 key, generated from the [PRF](https://en.wikipedia.org/wiki/Pseudorandom_function_family) output of the first.

Both must sign, so an attacker has to break both. Dual signing is common in the industry: see, for example [Signal's Triple Ratchet protocol](https://signal.org/docs/specifications/doubleratchet/#combining-double-ratchets-for-hybrid-security).

Best of all, this all still uses the uber-user-friendly "no seed phrase" architecture that we love about Nido. Your passkey is your authentication layer:your fingerprint or your face. No seed phrase to write down, nothing to forget. You can still enlist the help of friends to get you back in, if you get locked out or hacked.

One caveat: If you're on a device or browser that [doesn't support PRF](https://www.corbado.com/blog/passkeys-prf-webauthn) then we can't generate the ML-DSA key. In this case, Nido falls back to passkey-only, the way it worked before, and gives you a warning.

## Try it

Live on testnet:

* [test.nido.fyi](https://test.nido.fyi)

Ready on mainnet:

* [get an invite](/contact)

Expect ungated mainnet soon.
