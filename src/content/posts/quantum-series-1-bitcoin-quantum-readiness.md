---
title: "Quantum series, part 1: AI labs found cracks in cryptography. How ready is Bitcoin, and which chains are already quantum-resistant?"
description: "What Anthropic, OpenAI and the US government said in December 2026, the blockchains already running post-quantum cryptography and the tech behind them, Bitcoin's readiness plan, Satoshi's 22,000 wallets, and why the real risk is everyone else's wallet."
pubDate: 2026-12-11
tags: ["quantum", "cryptography", "bitcoin", "blockchain"]
draft: true
---

*This is part 1 of a three-part quantum series. [Part 2](/forklore/posts/quantum-series-2-vitalik-elliptic-curves-ethereum/) covers Vitalik and Ethereum, and [part 3](/forklore/posts/quantum-series-3-pqsb-quantum-safe-bitcoin-transaction/) covers the quantum-safe Bitcoin transaction sent by Yale and NYU researchers. Everything here is as of 11 December 2026, and this story is moving fast.*

The first week of December 2026 was the week "quantum risk" stopped being a conference talk. Bitcoin fell below $41,000. Coins untouched since 2009 started moving. And the trigger wasn't a quantum computer at all. It was AI.

This post covers what actually happened, what "quantum-resistant" really means, which blockchains are already there, and how ready Bitcoin is.

## The timeline

**30 November: Anthropic's lattice papers.** Anthropic published four theoretical papers on lattice cryptography, saying unreleased Claude models found the results. The headline result is a quantum algorithm for structured lattice problems, the maths behind two of NIST's new post-quantum standards. Both Anthropic and an independent group of 21 cryptographers said it isn't a practical attack on the real parameters, because it only works at key sizes far bigger than anything in use.

**2 December: the US government speaks.** The Office of the National Cyber Director, the NSA and CISA issued a joint statement saying US AI companies had disclosed discoveries affecting "some cryptographic systems currently in use". They assessed that these advances don't pose an immediate and widespread threat, but that infrastructure needs upgrading quickly. The NSA's companion advisory told organisations to flag elliptic curves other than P-384 and P-521 for ECDH, ECDSA and EdDSA when taking inventory.

**2 to 3 December: big tech backs the move.** Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle (some reports also list Meta) published a joint statement supporting the government's call to move to NIST's post-quantum standards as soon as possible.

**5 December: Anthropic and OpenAI explain.** The two labs published a joint statement. In short:

- Researchers at each company, testing unreleased models, separately found weaknesses in some of the cryptography that protects the internet.
- The weaknesses are in the underlying maths and have always existed. The AI found them, it didn't create them.
- The findings don't affect NIST's post-quantum standards and aren't an immediate threat to the public.
- They are unrelated to Anthropic's lattice papers.
- Both companies reported the weaknesses to the US government and coordinated the timing of disclosure with it.
- Both are moving their own systems to post-quantum cryptography by the first half of 2027.
- Access to the findings is restricted, and the methods aren't being published.

**What nobody has said:** which algorithm, which curve, which key size, or how expensive an attack is. Cloudflare's CEO told people to assume anything using RSA or elliptic-curve cryptography could be affected. Cryptographer Filippo Valsorda read the NSA advisory as suggesting 256-bit curves are likely broken or significantly weaker than thought. On 6 December the Ethereum Foundation said the BN254 curve should be treated as insecure even against non-quantum attackers (part 2 covers that).

So the honest summary is that something real was found, it probably involves elliptic curves, it isn't a laptop attack, and the details are being kept back.

## Quantum resistance in two minutes

Blockchains use cryptography mostly to **sign** transactions, proving you own the coins you spend. Three threats matter:

- **Shor's algorithm** (quantum) solves the maths behind RSA and elliptic curves. On a big enough quantum computer, it turns a public key into its private key.
- **Grover's algorithm** (quantum) speeds up brute-force search. Against hash functions like SHA-256 it roughly halves the security level, so you fix it with bigger hashes. It's a tax, not a break.
- **New classical attacks** on ordinary computers. That's December's twist, and the public reporting points at elliptic curves.

Elliptic curves sit in the firing line of both the quantum and the AI threats, and they're what Bitcoin, Ethereum wallets and Solana sign with today. Post-quantum cryptography replaces them with one of two families.

**Hash-based signatures** need nothing except a hash function. In the simplest version, your private key is a list of random numbers, your public key is the hash of each one, and signing reveals some of the secrets, picked by the bits of the message. Anyone can hash what you revealed and compare. Breaking it means reversing a hash function, which nothing on the horizon can do. Each key can only sign once, so real schemes put thousands of one-time keys into a Merkle tree (**XMSS**, which is *stateful* because you must never reuse a key) or build a big *stateless* version (**SPHINCS+**, standardised by NIST as **SLH-DSA**). They're the most conservative option there is. The downside is size: kilobytes instead of 64 bytes.

**Lattice-based signatures** rest on problems like finding the shortest vector in a huge multi-dimensional grid. NIST standardised **ML-DSA** (Dilithium), and **Falcon** is on track as FN-DSA. They're much smaller than hash-based signatures, which is why many chains choose Falcon. Anthropic's lattice papers didn't break them, but they did lower Anthropic's long-term confidence in structured lattices. That's why the most cautious designs lean on hashes.

## The best of the best: chains already running post-quantum

These are the projects that have actually shipped post-quantum cryptography, not just a roadmap.

### QRL (Quantum Resistant Ledger): hash-based from day one

**Tech:** XMSS hash-based signatures since its 2018 launch. QRL 2.0 adds ML-DSA alongside XMSS, plus smart contracts. Its new libraries were audited by Trail of Bits and Halborn.

**Why it's the benchmark:** it's the only major chain where every account has signed with post-quantum cryptography from genesis. Its trade-off is XMSS's statefulness. Wallets must track which one-time keys they've used, which QRL handles in the wallet software.

### Algorand: lattice signatures in production

**Tech:** Falcon signatures for its **State Proofs** since 2022, so bridges and light clients can verify Algorand's history with post-quantum signatures. Native **Falcon-1024 accounts** went live on mainnet in August 2026.

**The catch:** ordinary accounts and consensus still use Ed25519, an elliptic curve. The foundation targets broad resilience by the end of 2027. A Falcon account is safe. The chain as a whole is still in transition.

### Starknet: hash-based proofs plus Falcon accounts

**Tech:** Starknet is an Ethereum layer 2 whose proofs are **STARKs**, built from hashes and Merkle trees rather than elliptic curves, so its proof system was quantum-resistant from the start. It also offers opt-in **Falcon-512** accounts.

**The catch:** it settles on Ethereum, so it can't be more secure than Ethereum's own migration. Its end-to-end target is 2027.

### NEAR: opt-in on mainnet

NEAR already accepts post-quantum signatures on mainnet. Like Algorand, an account is only protected once its owner actually switches.

### Next in line

- **Solana** set two dates on 3 December: a recovery-key system letting users protect assets with post-quantum signatures by **31 March 2027**, and a hash-based consensus upgrade called Quantumglow by the end of 2027. Its two main client teams, Anza and Firedancer, both picked **Falcon** independently.
- **Zcash:** a team working on it announced "Bonsai", SPHINCS-based signatures for Zcash's transparent pool, aiming to ship within weeks.

**The pattern:** the leaders either use hashes (QRL, Starknet's proofs) or Falcon (Algorand, Starknet's accounts, Solana's plan). And in every chain except QRL, protection is **opt-in**. A chain where most people still sign with elliptic curves is still mostly exposed.

## How ready is Bitcoin?

Bitcoin signs with **secp256k1**, a 256-bit elliptic curve. No advisory names it, but it falls into the NSA's flagged group by exclusion, just like P-256 and Ed25519. Some people pointed out that secp256k1 isn't the curve everyone was worried about. That's true, but a differently shaped 256-bit curve isn't a safety guarantee, and right now nobody outside the labs and the government knows.

The market didn't wait. Bitcoin dropped to about $40,906 on 5 December, roughly half its 4 November peak and its lowest since January 2024. Early miners started moving old coins too. Arkham counted about 3,400 BTC from 68 early wallets sent to new addresses after 3 December. CryptoQuant's data suggests they mostly went to fresh addresses rather than exchanges, which looks like owners hiding their public keys, not selling.

Bitcoin is famously slow to change, so the speed of the response is notable.

**3 December: "top priority".** Nine well-known developers, signing as individuals (Antoine Poinsot, Cory Fields, Greg Sanders, Jonas Nick, Matt Corallo, Michael Ford, Murch, Pieter Wuille and Tim Ruffing), said post-quantum signatures are now their top priority. They plan draft proposals by the end of **January 2027** covering a post-quantum signature scheme, a way to use it in Bitcoin Script, and at least one new output type. They also said they know of no concrete attacks and have no non-public information.

**7 December: a design that drops secp256k1.** Ten developers, including Wuille, Corallo and Poinsot, published a design for a new output type:

- A Merkle tree of Tapscript-like spending scripts.
- **SHRINCS**, a hash-based signature scheme, as the required core. Every address must have at least one SHRINCS spending path.
- **P-521**, the largest standard elliptic curve, as an optional cheaper path while elliptic curves stay secure.
- A **"Tripwire"** rule to switch off P-521 if it's ever broken. That's why a SHRINCS path is mandatory: funds never become unspendable.
- **No secp256k1 path at all.** If the curve is weakened, that path would have to be disabled soon after launch, which invites confusion and lost funds.

The Bitcoin Security Consortium, whose members include BlackRock, Fidelity Digital Assets, Coinbase and Strategy, pledged support the same day.

**Why SHRINCS?** It's built on SHA-256, a hash Bitcoin already trusts with everything, so Bitcoin is picking the QRL-style conservative route rather than Falcon. It has a compact **stateful** mode with signatures from about 548 bytes (the wallet must never reuse a one-time key) and a **stateless** fallback of about 5,777 bytes that's safe even if the wallet loses track. Today's Bitcoin signatures are 64 to 71 bytes. Bigger signatures mean fewer transactions per block and higher fees, and that trade-off is what January's arguments will be about.

**The older drafts still matter:**

- **BIP-360 (Pay-to-Merkle-Root, P2MR)**, formerly P2QRH, is a Taproot-like output with no key-path spend, so no public key sits on-chain while coins are unspent. It's a draft and isn't activated.
- **BIP-361 (Post Quantum Migration and Legacy Signature Sunset)** would stop new vulnerable outputs about three years after activation and restrict old ECDSA and Schnorr spends about five years after activation. In effect, coins nobody migrates would be frozen. Also a draft.

**And a stopgap that works today.** People are already sending quantum-resistant transactions on Bitcoin with no upgrade at all, using a method from Yale and NYU cryptographers. Part 3 explains how.

### Bitcoin's readiness scorecard

| | Status (11 Dec 2026) |
| --- | --- |
| Post-quantum signatures on mainnet | Not natively. Opt-in experiments work today with no fork (part 3) |
| Chosen scheme | SHRINCS (hash-based) proposed, with optional P-521 |
| Draft proposals | Due end of January 2027 |
| Activation | Not scheduled; needs review and a soft fork |
| Exposed coins | Roughly 6.7 to 7.1 million BTC with public keys already on-chain |
| Legacy coins | Freeze or no freeze still undecided |

Compared with the leaders: QRL is finished, Algorand and NEAR are opt-in today, and Bitcoin is at the "design agreed in principle, drafts in seven weeks" stage. That's late, but much faster than anyone expected a month ago.

## Satoshi's coins: the 22,000-wallet problem

Satoshi Nakamoto is estimated to hold about 1.1 million BTC. It isn't sitting in one wallet. It's spread across roughly **22,000** early outputs of mostly 50 BTC each, the block reward back then. They're **P2PK** outputs, an early format that writes the full public key directly on the blockchain. That makes them the textbook quantum target: the attacker has the public key and unlimited time.

Here's why that's less scary than it sounds. **Every one of those 22,000 keys is a separate puzzle.** Breaking one tells you nothing about the next.

Rough numbers: a 2026 paper led by Google Quantum AI (with co-authors including Ethereum Foundation researcher Justin Drake and Stanford's Dan Boneh) estimates a first-generation fast quantum computer would need about 9 minutes per key on average, or 18 to 23 minutes for a single unoptimised run.

- At 9 minutes a key, 22,000 keys is about 198,000 minutes, or roughly **137 days** of non-stop work on one machine.
- At 18 to 23 minutes a key, it's roughly **9 to 12 months**.

More machines and better optimisations shrink that, and the first such machine doesn't exist yet. If the December weakness turns out to be a classical attack, the per-key cost is what counts. Vitalik Buterin described the curves as possibly within reach of a nation-state, not a laptop. Multiply a nation-state-sized cost by 22,000 and draining Satoshi's stash in one go stops looking realistic.

**But a market crash doesn't need all 22,000.** On 5 December a single 50 BTC transfer from a December 2009 reward was briefly labelled as Satoshi's. Bitcoin fell about 5.5%, around $2,500, within minutes, then recovered once Arkham said it was probably an early miner. One wallet, wrongly attributed, moved the whole market.

That's why the "freeze Satoshi's coins" debate exploded. Some argue frozen coins are better than stolen ones. Tether's Paolo Ardoino argued the coins are the canary in the mine and should be left alone. BIP-361 co-author Jameson Lopp says any sunset wouldn't target anyone by identity and would come with long migration periods. Nic Carter says he's against a freeze in principle but expects that side to win. The core problem is that a protocol can't tell a lost key from a patient owner from a thief.

## The real issue is everyone else's wallet

Satoshi's coins are the headline. They aren't the biggest risk.

The same Google-led paper estimates about 1.7 million BTC sit in P2PK outputs and roughly 6.7 to 6.9 million BTC sit in addresses whose public keys are already exposed, mostly through address reuse. Binance Research puts it at about 7.12 million BTC, roughly a third of all bitcoin. That's ordinary people, funds and companies.

And if someone can break 256-bit elliptic curves, Bitcoin isn't the only target. TLS, the encryption behind every banking site and app, uses elliptic curves for key exchange. Card payments, online banking logins, and the exchanges and custodians holding most people's crypto all lean on RSA or elliptic curves somewhere. That's why the NSA aimed its advice at national security systems and why the AI labs are rushing their own migrations. A break this deep is an internet problem, not a Bitcoin problem.

There is one difference that makes crypto worse off. When a bank is hacked, transactions can be reversed, accounts frozen and losses covered. A blockchain has no undo button, and every public key ever revealed on it stays public forever. So for most people the practical risk isn't Satoshi. **It's the wallets holding our own coins, and the keys we've already exposed.**

## What you can do today

- **Don't reuse addresses.** A Bitcoin address that has never spent doesn't reveal its public key on-chain.
- **If you've spent from an address, move what's left** to a fresh address in your own wallet. Your public key is already public.
- **Know which chains offer real post-quantum accounts today** (QRL, Algorand, NEAR, Starknet) and remember they only protect you once you switch.
- **Be very sceptical of "quantum-proof" products** being sold before January's drafts are out.
- **Ignore "Satoshi moved" headlines** until on-chain analysts confirm them.

Next, part 2: what Vitalik Buterin said about elliptic curves being weakened, and Ethereum's plan, explained simply.

## Sources

- [Anthropic and OpenAI joint statement (5 Dec 2026)](https://www.anthropic.com/news/joint-statement-cryptography)
- [TechCrunch: OpenAI and Anthropic say the vulnerabilities aren't an immediate threat](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/)
- [CSO Online: NSA urges immediate post-quantum shift](https://www.csoonline.com/article/4256210/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs.html)
- [Security Affairs: Anthropic's lattice papers](https://securityaffairs.com/?p=204448)
- [Decrypt: how crypto projects are moving to go quantum-safe](https://decrypt.co/384554/from-bitcoin-to-zcash-how-crypto-projects-are-moving-to-go-quantum-safe)
- [GetBlock: post-quantum status of 15 blockchains](https://getblock.io/blog/quantum-resistant-blockchains/)
- [Solana Compass: Solana's March 2027 target](https://solanacompass.com/news/solana-targets-post-quantum-asset-security-on-mainnet-by-march-31-2027)
- [Forklog: nine Bitcoin developers target January 2027](https://forklog.com/en/bitcoin-developers-to-draft-post-quantum-security-proposals-by-january-2027/)
- [The Block: Bitcoin developers detail post-quantum upgrade](https://www.theblock.co/news/ecosystems/2026-12-08-bitcoin-developers-post-quantum-upgrade-proposal-451186)
- [Bitcoin.com: ten developers propose retiring secp256k1](https://news.bitcoin.com/featured/ten-bitcoin-developers-unveil-plan-to-retire-bitcoins-curve-design/)
- [Decrypt: Meet SHRINCS](https://decrypt.co/383666/meet-shrincs-bitcoin-emerging-frontrunner-post-quantum-signature)
- [Bitcoin.com: the Satoshi freeze debate](https://news.bitcoin.com/featured/freeze-satoshis-1-1-million-btc-bitcoins-most-explosive-debate-intensifies/)
- [Babbush et al., Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities (arXiv)](https://arxiv.org/abs/2603.28846)
- [OfficeChai: the mislabelled 50 BTC transfer](https://officechai.com/ai/bitcoin-crashes-5-5-after-arkham-flags-50-btc-move-from-wallet-potentially-linked-to-satoshi-nakamoto-recovers-after-clarification/)
- [Cobo: Bitcoin below $41,000](https://www.cobo.com/agentic-wallet/news/bitcoin-plunges-below-41-000-as-ancient-wallet-movements-and-quantum-com)
- [CryptoQuant: old coins moved but didn't sell](https://cryptoquant.com/insights/quicktake/6b13e89096dd75598209081d-On-Bitcoins-Quantum-Selloff-Day-Old-Coins-Moved-But-They-Didnt-Sell)
