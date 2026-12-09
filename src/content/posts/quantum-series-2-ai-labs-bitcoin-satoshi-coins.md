---
title: "Quantum series, part 2: AI labs found cracks in cryptography. What Bitcoin did next, and what it means for Satoshi's coins"
description: "What Anthropic, OpenAI and the US government actually said in December 2026, how Bitcoin's developers responded within days, why Satoshi's 22,000 wallets are a slow target, and why the real risk is the wallets holding everyone else's coins."
pubDate: 2026-12-09
tags: ["quantum", "cryptography", "bitcoin", "ai-security"]
draft: true
---

*Part 2 of the quantum series. [Part 1](/forklore/posts/quantum-series-1-which-chains-are-quantum-safe/) explains which cryptography survives and why. Everything here is as of 9 December 2026.*

The first week of December 2026 was the week "quantum risk" stopped being a conference talk. Bitcoin fell below $41,000. Coins untouched since 2009 started moving. And the trigger wasn't a quantum computer at all. It was AI.

Here's what actually happened, what it does and doesn't mean, and what Bitcoin's developers have done about it.

## The timeline

**30 November: Anthropic's lattice papers.** Anthropic published four theoretical papers on lattice cryptography, saying unreleased Claude models found the results. The headline result is a quantum algorithm for structured lattice problems, the maths behind two of NIST's new post-quantum standards. Both Anthropic and an independent group of 21 cryptographers said it isn't a practical attack on the real parameters. It only works at key sizes far bigger than anything in use.

**2 December: the US government speaks.** The Office of the National Cyber Director, the NSA and CISA issued a joint statement saying US AI companies had disclosed discoveries affecting "some cryptographic systems currently in use". Their assessment was that these advances don't pose an immediate and widespread threat, but that infrastructure needs upgrading quickly. The NSA's companion advisory told organisations to flag elliptic curves other than P-384 and P-521 for ECDH, ECDSA and EdDSA when taking inventory.

**2 to 3 December: big tech backs the move.** Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle (some reports also list Meta) published a joint statement supporting the government's call to move to NIST's post-quantum standards as soon as possible.

**5 December: Anthropic and OpenAI explain.** The two labs published a joint statement. In short:

- Researchers at each company, testing unreleased models, separately found weaknesses in some of the cryptography that protects the internet.
- The weaknesses are in the underlying maths and have always existed. The AI found them, it didn't create them.
- The findings don't affect NIST's post-quantum standards and aren't an immediate threat to the public.
- They are unrelated to Anthropic's lattice papers.
- Both companies reported the weaknesses to the US government and coordinated the timing of disclosure with it.
- Both are moving their own systems to post-quantum cryptography by the first half of 2027.
- Access to the findings is restricted, and the methods aren't being published.

**What nobody has said:** which algorithm, which curve, which key size, or how expensive an attack is. That gap filled up with rumours fast. Cloudflare's CEO told people to assume anything using RSA or elliptic-curve cryptography could be affected. Cryptographer Filippo Valsorda read the NSA advisory as suggesting 256-bit curves are likely broken or significantly weaker than thought. On 6 December the Ethereum Foundation said the BN254 curve should be treated as insecure even against non-quantum attackers (part 3 covers that).

So the honest summary is that something real was found, it probably involves elliptic curves, it isn't a laptop attack, and the details are being kept back.

## Where Bitcoin fits

Bitcoin signs transactions with **secp256k1**, a 256-bit elliptic curve. No advisory names it. But it falls into the NSA's flagged group by exclusion, just like P-256 and Ed25519. Some people pointed out that secp256k1 isn't the curve everyone was worried about. That's true, but a 256-bit curve with a different shape doesn't add up to a safety guarantee. Right now nobody outside the labs and the government knows.

The market didn't wait for details. Bitcoin dropped to about $40,906 on 5 December, roughly half its 4 November peak and the lowest price since January 2024. Meanwhile, early miners started moving old coins. Arkham counted about 3,400 BTC from 68 early wallets sent to new addresses after 3 December. Data from CryptoQuant suggests these old coins mostly went to fresh addresses rather than exchanges. That looks like owners hiding their public keys, not people selling.

## What Bitcoin's developers did

Bitcoin is famously slow to change, so the speed here is notable.

**3 December: "top priority".** Nine well-known developers, signing as individuals (Antoine Poinsot, Cory Fields, Greg Sanders, Jonas Nick, Matt Corallo, Michael Ford, Murch, Pieter Wuille and Tim Ruffing), said post-quantum signatures are now their top priority. They plan draft proposals by the end of **January 2027** covering three things: a post-quantum signature scheme, a way to use it in Bitcoin Script, and at least one new output type. They also said they know of no concrete attacks and have no non-public information.

**7 December: a design that drops secp256k1.** Ten developers, including Wuille, Corallo and Poinsot, published a design for a new output type:

- A Merkle tree of Tapscript-like spending scripts.
- **SHRINCS**, a hash-based signature scheme, as the required core. Every address must have at least one SHRINCS spending path.
- **P-521**, the largest standard elliptic curve, as an optional cheaper path while elliptic curves stay secure.
- A **"Tripwire"** rule so P-521 can be switched off if it's ever broken. That's why a SHRINCS path is mandatory, so funds never become unspendable.
- **No secp256k1 path at all.** Several of these developers had earlier favoured keeping one. The argument now is that if the curve is weakened, that path would have to be disabled soon after launch, which invites confusion and lost funds.

The Bitcoin Security Consortium, whose members include BlackRock, Fidelity Digital Assets, Coinbase and Strategy, pledged support the same day.

**Why SHRINCS?** It's built on SHA-256, a hash function Bitcoin already trusts with everything. It has two signing modes. A compact **stateful** mode produces signatures from about 548 bytes, but the wallet must never reuse a one-time key. A **stateless** fallback produces signatures of about 5,777 bytes, which are bigger but safe even if the wallet loses track. For comparison, today's Bitcoin signatures are 64 to 71 bytes. Bigger signatures mean fewer transactions per block and higher fees, and that's the trade-off people will be arguing about in January.

**The older drafts still matter:**

- **BIP-360 (Pay-to-Merkle-Root, P2MR)**, previously called P2QRH, is a new output type that works like Taproot without the key-path spend, so no public key sits on-chain while coins are unspent. It's a draft and isn't activated.
- **BIP-361 (Post Quantum Migration and Legacy Signature Sunset)** would stop new vulnerable outputs about three years after activation and restrict old ECDSA and Schnorr spends about five years after activation. In effect, coins nobody migrates would be frozen. Also a draft.

## Satoshi's coins: the 22,000-wallet problem

Satoshi Nakamoto is estimated to hold about 1.1 million BTC. It isn't sitting in one wallet. It's spread across roughly **22,000** early outputs, mostly 50 BTC each (the block reward back then). They're **P2PK** outputs, an early format where the full public key is written directly on the blockchain. That makes them the textbook quantum target: an attacker has the public key and unlimited time.

Here's my argument for why that's less scary than it sounds. **Every one of those 22,000 keys is a separate puzzle.** Breaking one tells you nothing about the next.

Let's put rough numbers on it. A 2026 paper led by Google Quantum AI (with co-authors including Ethereum Foundation researcher Justin Drake and Stanford's Dan Boneh) estimates a first-generation fast quantum computer would need about 9 minutes per key on average, and 18 to 23 minutes for a single unoptimised run.

- At 9 minutes a key, 22,000 keys is about 198,000 minutes, roughly **137 days** of non-stop work on one machine.
- At 18 to 23 minutes a key, it's roughly **9 to 12 months**.

More machines and clever optimisations shrink that (the paper discusses both), and the first such machine doesn't exist yet. If the December weakness turns out to be a classical attack, the per-key cost is what matters. Vitalik Buterin described the curves as possibly within reach of a nation-state, not a laptop. Multiply a nation-state-sized cost by 22,000 and draining Satoshi's stash in one go stops looking realistic.

**But here's the catch: a market crash doesn't need all 22,000.** On 5 December a single 50 BTC transfer from a December 2009 reward was briefly labelled as Satoshi's. Bitcoin fell about 5.5%, around $2,500, within minutes, then recovered once Arkham said it was probably an early miner. One wallet, wrongly attributed, moved the whole market. The first genuinely cracked Satoshi wallet wouldn't need 21,999 friends to cause panic.

That's why the "freeze Satoshi's coins" debate exploded. Some argue frozen coins are better than stolen ones. Tether's Paolo Ardoino argued the coins are the canary in the mine and should be left alone. BIP-361 co-author Jameson Lopp says any sunset wouldn't target anyone by identity and would come with long migration periods. Nic Carter says he's against a freeze in principle but expects that side to win. The core problem is that a protocol can't tell a lost key from a patient owner from a thief.

## The real issue is everyone else's wallet

Satoshi's coins are the headline. They aren't the biggest risk.

The same Google-led paper estimates about 1.7 million BTC sit in P2PK outputs and roughly 6.7 to 6.9 million BTC sit in addresses whose public keys are already exposed (mostly through address reuse). Binance Research puts it at about 7.12 million BTC, roughly a third of all bitcoin. Those are ordinary people, funds and companies, not a mythical founder.

And if an attacker can break 256-bit elliptic curves, Bitcoin isn't the only thing on the menu. TLS, the encryption behind every banking site and app, uses elliptic curves for key exchange. Card payments, online banking logins, and the exchanges and custodians that hold most people's crypto all lean on RSA or elliptic curves somewhere. That's exactly why the NSA's advice was aimed at national security systems and why the AI labs are rushing their own migrations. A break this deep is an internet problem, not a Bitcoin problem.

There is one difference that makes crypto worse off. When a bank is hacked, transactions can be reversed, accounts frozen and losses covered. A blockchain has no undo button, and every public key ever revealed on it is public forever. So the practical risk for most people isn't Satoshi. **It's the wallets holding our own coins, and the keys we've already exposed.**

## What you can do today

- **Don't reuse addresses.** A Bitcoin address that has never spent doesn't reveal its public key on-chain.
- **If you've spent from an address, move what's left** to a fresh address in your own wallet. Your public key is already public.
- **Watch for real post-quantum options** (part 4 covers one you can technically use today), and be very sceptical of anyone selling "quantum-proof" products before January's drafts are out.
- **Ignore "Satoshi moved" headlines** until on-chain analysts confirm them. December showed how fast a mislabelled wallet can move the market.

Next, part 3: what Vitalik Buterin said about elliptic curves being weakened, and Ethereum's plan, explained simply.

## Sources

- [Anthropic and OpenAI joint statement (5 Dec 2026)](https://www.anthropic.com/news/joint-statement-cryptography)
- [TechCrunch: OpenAI and Anthropic say the vulnerabilities aren't an immediate threat](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/)
- [CSO Online: NSA urges immediate post-quantum shift](https://www.csoonline.com/article/4256210/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs.html)
- [Security Affairs: Anthropic's lattice papers](https://securityaffairs.com/?p=204448)
- [Forklog: nine Bitcoin developers target January 2027](https://forklog.com/en/bitcoin-developers-to-draft-post-quantum-security-proposals-by-january-2027/)
- [The Block: Bitcoin developers detail post-quantum upgrade](https://www.theblock.co/news/ecosystems/2026-12-08-bitcoin-developers-post-quantum-upgrade-proposal-451186)
- [Bitcoin.com: ten developers propose retiring secp256k1](https://news.bitcoin.com/featured/ten-bitcoin-developers-unveil-plan-to-retire-bitcoins-curve-design/)
- [Decrypt: Meet SHRINCS](https://decrypt.co/383666/meet-shrincs-bitcoin-emerging-frontrunner-post-quantum-signature)
- [Bitcoin.com: the Satoshi freeze debate](https://news.bitcoin.com/featured/freeze-satoshis-1-1-million-btc-bitcoins-most-explosive-debate-intensifies/)
- [Babbush et al., Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities (arXiv)](https://arxiv.org/abs/2603.28846)
- [OfficeChai: the mislabelled 50 BTC transfer](https://officechai.com/ai/bitcoin-crashes-5-5-after-arkham-flags-50-btc-move-from-wallet-potentially-linked-to-satoshi-nakamoto-recovers-after-clarification/)
- [Cobo: Bitcoin below $41,000](https://www.cobo.com/agentic-wallet/news/bitcoin-plunges-below-41-000-as-ancient-wallet-movements-and-quantum-com)
- [CryptoQuant: old coins moved but didn't sell](https://cryptoquant.com/insights/quicktake/6b13e89096dd75598209081d-On-Bitcoins-Quantum-Selloff-Day-Old-Coins-Moved-But-They-Didnt-Sell)
