---
title: "Quantum series, part 2: Vitalik says elliptic curves got weaker. Ethereum's plan, explained simply"
description: "What Vitalik Buterin posted about weakened elliptic curves, BN254 and BLS12-381, what the Ethereum Foundation told Tornado Cash users, and how Ethereum plans to become quantum-safe, in plain English."
pubDate: 2026-12-11
tags: ["quantum", "cryptography", "ethereum", "blockchain"]
draft: true
---

*Part 2 of the quantum series. [Part 1](/forklore/posts/quantum-series-1-bitcoin-quantum-readiness/) covers what the AI labs disclosed and how ready Bitcoin is. Everything here is as of 11 December 2026.*

On 6 and 7 December, Vitalik Buterin posted a thread on X that read like an alarm from someone who doesn't usually ring them. The short version: rumours suggest elliptic curves have been significantly weakened, two curves Ethereum depends on are less safe than everyone assumed, and Ethereum is speeding up its move to quantum-safe cryptography.

Here's what he said, what each part means, and what Ethereum is actually doing.

## First, a two-minute primer

**Elliptic curves** are the maths behind most crypto signatures. Your private key is a secret number. Your public key is that number "multiplied" by a fixed point on a curve. Going forward is easy. Going backwards, from public key to private key, is the hard problem everything rests on.

**Security bits** measure how hard that backwards step is. 128 bits means an attacker needs roughly 2^128 operations, which is out of reach for any computer that will ever exist. Every bit you lose halves the work:

- **128 bits:** comfortably safe.
- **80 bits:** within reach of a very well-funded attacker.
- **60 bits:** within reach of far more people than you'd like.

Ethereum uses curves in three places:

| Where | Curve | What it does |
| --- | --- | --- |
| Your wallet | secp256k1 (ECDSA) | Signs your transactions |
| Validators | BLS12-381 (BLS signatures) | Lets validators vote on blocks, with votes merged into one |
| Some apps | BN254 | Verifies zk-SNARK proofs cheaply (Tornado Cash, RAILGUN, many rollups) |

BLS12-381 and BN254 are **pairing-friendly** curves. They support an extra operation that makes signature aggregation and tiny zk proofs possible. That extra structure is useful, and it's also extra attack surface. That matters for everything below.

## What Vitalik said, translated

**1. "Whisper networks" point to elliptic curves being significantly weakened.**
He was clear that this is unconfirmed: rumours, not a published attack. His reading is that the weakening is not laptop-attackable, but also no longer 128-bit.

*In plain English:* he's heard enough from people he trusts to believe something real was found, probably the weaknesses Anthropic and OpenAI disclosed (part 1), but he hasn't seen it.

**2. BN254 was already down to about 78 bits, and could fall to around 60.**
BN254 was designed in an era when people thought it had 128 bits. Known attacks that exploit its pairing structure had already cut that to roughly 78 bits, he said, before any new results. If a new weakening stacks on top, it might drop to about 60 bits, maybe more or less. He described BN254 as fine for pocket change but breakable at very high cost. Ledger's CTO, Charles Guillemet, pushed back that the 78-bit figure rests on work that hasn't been peer-reviewed, so treat the exact numbers as rough.

*In plain English:* the curve under a lot of zk apps was already the weak link, and it may now be within reach of a serious attacker.

**3. BLS12-381 is "no longer comfortably safe".**
This is the curve Ethereum's validators sign with. Vitalik said he used to consider it comfortably safe and now sees it as maybe within nation-state reach, since it shares BN254's kind of extra structure.

*In plain English:* the signatures that hold Ethereum's consensus together might be breakable by a government-level attacker. Nobody has shown that, but it's no longer something he's willing to assume away.

**4. The roadmap was already reworked, and is now being pushed harder.**
He said the whole roadmap had been reworked over the previous five weeks or so, and that for days researchers had been refining even more accelerated plans for a bare-bones transition to post-quantum consensus. He's also become a proponent of pushing leanPCS (part of the hash-based proof stack) onto mainnet. He called hash-based methods exactly what Ethereum is maximally accelerating. He didn't give a new date.

**5. He doesn't like running a trustless network on rumours.**
He wants AI labs to disclose the target and severity of the attacks, and called relying on whispers a horrible epistemology for a network that's meant to need no trust in the AI labs, the NSA or anyone else. He made the same complaint about lattice-based systems.

*In plain English:* "we're acting on rumours because we have to, but this is a bad way to run security."

## What the Ethereum Foundation did

On 6 December, Ethereum Foundation researchers Justin Drake and Antonio Sanso published an advisory saying **BN254 should now be treated as insecure, including against classical, non-quantum attackers.**

- **Tornado Cash users** were told to withdraw to their own wallets over the coming weeks, calmly, with no hard deadline. Each deposit needs its own withdrawal.
- **RAILGUN and Privacy Pools** users were told to follow those projects' own guidance.
- **Rollups and bridges using BN254 proofs, on any chain,** were told to re-examine their defence in depth.
- **Ethereum itself and ordinary wallets are not affected**, and holders don't need to do anything.

Why privacy pools first? A pool like Tornado Cash holds everyone's deposits in one contract, and withdrawals are authorised by a zk-SNARK on BN254. If someone can forge that proof, they can withdraw money that isn't theirs. A single weakened curve puts the whole pool at risk.

## Ethereum's plan to go quantum-safe

Ethereum has four quantum-exposed areas. Here's the plan for each.

### 1. Consensus: BLS → leanXMSS

Validator signatures move from BLS to **leanXMSS**, a hash-based signature. The problem is that hash-based signatures are big and can't be merged like BLS signatures. So Ethereum uses **leanVM**, a minimal zero-knowledge virtual machine, to aggregate them into one compact proof.

This is the part being tested right now:

- **pq-devnet-0** launched on 23 November.
- **pq-devnet-1** followed on 27 November with 10,000 validators on 20 nodes.
- **pq-devnet-2** launched on 8 December with **65,536 validators on 182 nodes** and eight consensus clients, using leanXMSS from its very first block, and it's finalising blocks. Developer Terence Tsao said the goal is real performance numbers for a minimal version of the upgrade. The big open question is whether the network can cope with leanXMSS signatures, which are much larger than BLS ones, so developers are comparing three ways of sharing the proofs that bundle them.

### 2. Wallets: ECDSA → your choice of signature

Your wallet's ECDSA key on secp256k1 is the same curve Bitcoin uses. Ethereum's plan is **account abstraction** rather than one big switch: let each account choose how it verifies signatures. **EIP-8141** brings native account abstraction and is scheduled for the Hegotá upgrade, targeted for 2027. Developers have settled on a hash-based scheme called **leanSPHINCS** to replace ECDSA. Once your account switches, everything in it is protected, though contracts holding funds may need their own upgrades.

### 3. Data availability: KZG commitments

Ethereum's blob data uses KZG commitments on BLS12-381, which are also exposed. The roadmap replaces them with hash-based alternatives over time.

### 4. App-level SNARKs

Apps choose their own proof systems. The BN254 advisory is effectively the first forced migration: move to STARKs or other hash-based proofs ([part 1](/forklore/posts/quantum-series-1-bitcoin-quantum-readiness/) covers why hash-based systems like Starknet's STARKs survive).

### When?

Before December, ethereum.org pointed to around 2029 for full post-quantum protection, and Justin Drake had proposed pulling the base-protocol upgrade forward to December 2028.

Then, on 8 December, Vitalik said his current opinion is that Ethereum should **sprint a "slim" upgrade onto mainnet by June 2027**. It would be built around two pieces:

- **EIP-8288** (by Vitalik and Thomas Coratger) bundles a block's signatures and proofs into one proof per block. It's still a draft.
- **leanPCS**, which would make STARKs checkable on-chain with no trusted setup and speed up proving on users' own devices.

His reason was privacy. With BN254 no longer safe, he said there's currently no good option for doing $100 million-scale things privately on Ethereum. June is his opinion, not an agreed schedule, and the full migration (wallets, data availability, everything else) still runs into 2027 and beyond.

## What it means for you

- **Holding ETH in a normal wallet?** The Ethereum Foundation says you're not affected by the BN254 issue. Your wallet's long-term risk is the same as Bitcoin's (secp256k1), and the fix is account abstraction once it ships.
- **Using Tornado Cash, RAILGUN, Privacy Pools or a BN254-based bridge?** Follow the project's guidance, and in Tornado Cash's case withdraw over the coming weeks.
- **Building anything on BN254?** Treat it as broken and plan a migration.

The honest summary: Ethereum's most exposed pieces are the clever ones (pairings, aggregation, tiny proofs), and its plan is to replace them with the dullest, most trusted primitive available, the hash function. Part 3 shows that Bitcoin users can already do something similar, without waiting for an upgrade.

## Sources

- [The Block: Vitalik says BLS12-381 is no longer comfortably safe](https://www.theblock.co/news/defi/2026-12-06-vitalik-buterin-says-cryptography-behind-ethereums-validators-is-no-longer-comfortably-safe-450816)
- [CoinMarketCap Academy: Vitalik on weakened elliptic curves](https://coinmarketcap.com/academy/article/ethereum-post-quantum-shift-bn254-warning)
- [crypto.news: Ethereum Foundation declares BN254 insecure](https://crypto.news/ethereum-foundation-bn254-security-warning-tornado/)
- [Spaziocrypto: scope of the BN254 advisory](https://en.spaziocrypto.com/ethereum/ethereum-bn254-security-warning-tornado-cash/)
- [Cointelegraph: pq-devnet-2 puts 65,536 validators on the clock](https://cointelegraph.com/news/ethereums-next-post-quantum-test-validators-clock)
- [Forklog: pq-devnet-0, 1 and 2](https://forklog.com/en/?p=107878)
- [ethereum.org: post-quantum cryptography on Ethereum](https://ethereum.org/roadmap/security/quantum-resistance/)
- [Kate Grey: Ethereum's layer-by-layer Q-day map](https://katemgrey.substack.com/p/how-is-ethereum-preparing-for-q-day)
- [Bankless: Ethereum launches larger post-quantum testnet as Vitalik pushes for a June upgrade](https://www.bankless.com/read/news/ethereum-launches-larger-post-quantum-testnet-as-vitalik-pushes-for-a-june-upgrade)
