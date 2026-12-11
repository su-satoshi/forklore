---
title: "Quantum series, part 3: the quantum-safe Bitcoin transaction that needed no upgrade"
description: "Yale and NYU cryptographers sent a quantum-resistant Bitcoin transaction on mainnet, signed in about 20 seconds on a laptop, with no soft fork. How PQSB works, and why it's the easiest fix available right now."
pubDate: 2026-12-11
tags: ["quantum", "cryptography", "bitcoin"]
draft: true
---

*Part 3 of the quantum series. [Part 1](/forklore/posts/quantum-series-1-bitcoin-quantum-readiness/) covers why Bitcoin needs this. As of 11 December 2026.*

Bitcoin's quantum fix is supposed to take years: write the proposals, argue about them, then convince the whole network to adopt a soft fork. So it got attention when a quantum-resistant transaction turned up on Bitcoin's **main network** in the first week of December, using Bitcoin exactly as it is today.

## Who did it

The method is called **Practical Quantum Safe Bitcoin (PQSB)**. It comes from Espresso Systems, the company run by **Ben Fisch** (Yale) and **Benedikt Bünz** (NYU). Mempool.space developer Mononaut spotted an unusual transaction on-chain, and on 4 December Espresso confirmed it was their test and published the paper. Real bitcoin, not testnet coins, about $2 in fees. Transactions have since been mined by AntPool, F2Pool, MARA and Foundry USA, and people have started copying it. One daily tally counted 2,255 transactions using these experimental locks on 8 December, up from 191 the day before. They're tiny test amounts, and one wallet alone cycled coins through 93 rounds, so that's experimentation rather than real adoption.

## The concept: sign with hashes, not curves

PQSB uses **hash-based one-time signatures**. [Part 1](/forklore/posts/quantum-series-1-bitcoin-quantum-readiness/) explains why these are the safest option: the only thing protecting them is a hash function, and neither quantum computers nor December's elliptic-curve rumours threaten hashes in any serious way. Fisch called hash-based signatures the most conservative approach to post-quantum signing.

The hard part isn't the signature. It's that **Bitcoin Script can't directly check a hash-based signature against a transaction.** Script has no instruction for "read this transaction and verify a hash-based signature over it". That missing piece is the reason everyone assumed a soft fork was needed.

## The mechanism: a puzzle tied to the transaction

PQSB gets around that with a trick that looks a lot like proof of work:

1. **Locking:** you move your coins into a PQSB script. While they sit there, they're protected by 160-bit hash commitments. No elliptic-curve public key is exposed.
2. **Building the puzzle:** to spend, your wallet derives a puzzle from the **hash of the spending transaction**.
3. **Searching:** your wallet tries candidate transactions until one produces a puzzle solution that passes checks Bitcoin Script can already do. That search is the 20 seconds.
4. **Signing:** you sign the solution with your hash-based one-time signature.
5. **Verifying:** the script checks the hash-based signature, then uses Bitcoin's normal signature-check instruction to confirm the solution really belongs to *this* transaction.

The key idea, in Fisch's words to The Block: changing the transaction changes the puzzle. If an attacker, quantum or otherwise, tries to swap in a different transaction (say, one that pays them), the puzzle changes. They'd need a new solution signed with **your** hash-based key, which they can't forge. The elliptic-curve check is still there, but it's no longer what protects your money. It only binds the puzzle to the transaction.

## Two versions

| | PQSB-legacy | PQSB-segwit |
| --- | --- | --- |
| Security | About 124 bits | Lower; the mainnet spend was about 88 bits |
| Signing time | About 17 seconds on an Apple M3 MacBook Pro | About 72 seconds on a laptop (at 80 bits), 0.3 seconds on an RTX 5090 |
| Broadcast | Nonstandard, so it has to go straight to a miner | Relays through the normal network like any transaction |

The paper argues the segwit version's lower security is enough, because it only has to hold for the short time a transaction is in flight. Coins at rest keep their 160-bit protection either way.

For comparison, earlier designs needed StarkWare's demo of about 3,100 GPU hours or Fireblocks' roughly eight high-end GPU hours, plus a private deal with a miner. Going from GPU-hours to laptop-seconds is the breakthrough.

## Why it's the easiest fix available right now

- **No soft fork.** It works under today's consensus rules. No vote, no activation, no waiting for January's proposals.
- **Opt-in, one holder at a time.** You can protect your own coins without convincing anyone else.
- **Built on the most boring maths possible.** Hashes are the primitive cryptographers trust most. That's why Ethereum is moving its validators to hash-based signatures and why Bitcoin's developers built their December design around SHRINCS.
- **It scales further than you'd think.** Espresso estimates most bitcoin could migrate in about 64 days using a quarter of block space.

More broadly, the pattern of using hash-based signatures and bolting them onto what already exists is the most conservative quantum fix available to almost any system right now. It's cheap to reason about, and it doesn't depend on maths that might be weakened next month.

## The fine print

- **It's research and hasn't been audited.** The paper itself says it hasn't formally established what security level is enough for Bitcoin, and calls its forgery-cost maths an estimate of scale, not a proof.
- **It's expensive on block space.** A typical Espresso spend is around 1,072 vbytes, versus about 111 for an ordinary simple transaction, so it costs almost ten times as much at the same fee rate.
- **There's a size cap.** At the 91-bit segwit setting, it advises keeping no more than about 30,000 BTC in a single address.
- **Wallets don't support it yet.** Espresso says integration is the next hurdle and is working on "Bunker Mode" accounts.
- **It only protects coins that move into it.** Satoshi's coins, lost coins and anyone who doesn't migrate stay exposed. It's a lifeboat, not a fix for the whole network. That still needs the protocol upgrade covered in part 1.

So, should you put your savings into PQSB today? Not yet. Wait for audits and wallet support. But it proves something important: Bitcoin holders aren't stuck waiting for a soft fork if things get bad quickly. There's already a working way out.

*That's the end of the quantum series. If one rule sticks, make it this: when the curves look shaky, move to hashes.*

## Sources

- [The Block: Espresso reveals the quantum-safe method behind an unusual mainnet transaction](https://www.theblock.co/news/ecosystems/2026-12-04-espresso-reveals-quantum-safe-bitcoin-method-behind-unusual-mainnet-transaction-450625)
- [Bitcoin Magazine: Espresso unveils a quantum-safe Bitcoin method with no fork](https://bitcoinmagazine.com/news/espresso-systems-quantum-safe-bitcoin-pqsb)
- [Crypto Briefing: Yale and NYU cryptographers send a quantum-resistant transaction](https://cryptobriefing.com/yale-nyu-quantum-safe-bitcoin-transaction/)
- [Bitcoin.com: major miners confirm PQSB test transfers](https://news.bitcoin.com/technology/bitcoin-quantum-defense-takes-shape-as-major-miners-confirm-test-transfers/)
- [Espresso on X: The First Practical Path to Quantum-Safe Bitcoin](https://x.com/EspressoSys/status/2128882010231918709)
- [CryptoSlate: Bitcoin can already process quantum-resistant payments, so why does it still need an upgrade?](https://cryptoslate.com/bitcoin-can-already-process-quantum-resistant-payments-so-why-does-it-still-need-an-upgrade/)
