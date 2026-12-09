---
title: "Quantum series, part 1: which blockchains are actually quantum-safe (and why Mina isn't one of them)"
description: "A deep dive into the cryptography behind 'quantum-resistant' crypto: hash-based vs lattice-based signatures, why STARKs survive and most SNARKs don't, and where QRL, Algorand, NEAR, Starknet, Solana, Zcash and Mina really stand in December 2026."
pubDate: 2026-12-09
tags: ["quantum", "cryptography", "blockchain", "zero-knowledge"]
draft: true
---

*This is part 1 of a four-part quantum series. Part 2 covers the AI labs' cryptography statement and Bitcoin, part 3 covers Vitalik and Ethereum, and part 4 covers the quantum-safe Bitcoin transaction from Yale and NYU researchers. Everything here is as of 9 December 2026, and this story is moving fast.*

"Quantum-proof" is a marketing word. Nothing in cryptography is proven unbreakable. What exists is cryptography that rests on maths we have no known way to break, with either a quantum computer or a normal one.

Until a few weeks ago this was a slow, far-future conversation. Then AI labs reported finding new weaknesses in some of the cryptography the internet uses (part 2 has the details), the Ethereum Foundation told people to treat one popular elliptic curve as insecure, and every major chain rushed out a timeline. So this is a good moment to ask a simple question properly: **which blockchains are actually safe, and what makes them safe?**

## Step 1: what actually breaks

Almost every blockchain uses cryptography for two jobs:

1. **Signatures** prove you own the coins you're spending.
2. **Proofs and commitments** (in zero-knowledge systems) prove a computation was done correctly.

There are three threats to keep apart:

- **Shor's algorithm** (quantum) solves the maths behind RSA and elliptic curves. On a big enough quantum computer, it turns a public key into its private key.
- **Grover's algorithm** (quantum) speeds up brute-force search. Against hash functions like SHA-256 it roughly halves the security level, so you fix it with bigger hashes. It's a tax, not a break.
- **New classical attacks** (normal computers). This is December's twist. The weaknesses the AI labs reported don't need a quantum computer, and the public reporting points at elliptic curves.

Notice what's in the firing line for both Shor and the December rumours: **elliptic curves.** Bitcoin (secp256k1), Ethereum wallets (also secp256k1), Ethereum validators (BLS12-381), Solana (Ed25519) and most zk-SNARKs all lean on them.

## Step 2: the two families that survive

Post-quantum cryptography mostly comes in two families. Every "quantum-resistant" chain uses one or both.

### Hash-based signatures

These need nothing except a hash function. The simplest version, a **Lamport one-time signature**, works like this:

- Your private key is a long list of random numbers.
- Your public key is the hash of each of those numbers.
- To sign, you reveal some of the secret numbers, chosen by the bits of the message.
- Anyone can hash what you revealed and check it matches your public key.

Breaking it means reversing a hash function, which neither Shor nor any December rumour touches. The catch is that each key can only sign **once**, because every signature reveals part of the secret.

Modern schemes build on that idea:

- **XMSS** puts thousands of one-time keys into a Merkle tree, so one public key can sign many times. It's **stateful**: you must remember which one-time keys you've used, and reusing one is catastrophic.
- **SPHINCS+**, standardised by NIST as **SLH-DSA** (FIPS 205), is **stateless**. No bookkeeping, but signatures run to many kilobytes.
- **SHRINCS** is a Bitcoin-specific design with a small stateful signing path and a larger stateless fallback. Part 2 covers why Bitcoin developers like it.

Hash-based signatures are the most conservative choice there is. Their weakness is size: kilobytes instead of 64 bytes.

### Lattice-based signatures

These rest on problems like "find the shortest vector in a high-dimensional grid", which nobody knows how to solve quickly, even with a quantum computer. NIST standardised **ML-DSA** (Dilithium), and **Falcon** is on track as FN-DSA. Lattice signatures are much smaller than hash-based ones, which is why many chains pick Falcon.

One caution from this month: on 30 November, Anthropic published papers describing a new quantum algorithm for *structured* lattice problems, the kind ML-KEM and ML-DSA use. Anthropic and an independent review group of 21 cryptographers both said it isn't practical against the real parameters. The algorithm needs key sizes far larger than anything deployed. Still, Anthropic said the results lower its long-term confidence in structured lattices. That's why the most cautious designs, Bitcoin's especially, lean on hashes instead.

## Step 3: SNARKs vs STARKs, the zero-knowledge split

This is where "zk" gets misunderstood. Zero-knowledge is a *property* (you prove something without revealing it). It doesn't tell you what the proof is built on, and that's what decides whether it survives.

**Most zk-SNARKs are built on elliptic curves.** The popular ones (Groth16, PLONK with KZG commitments) use pairing-friendly curves like **BN254** and **BLS12-381**. A "pairing" is an extra mathematical operation these curves support, and it's what makes the proofs tiny. That extra structure is also an extra attack surface:

- BN254 was designed for about 128-bit security, but known attacks that exploit its pairing have already pushed it to roughly 78 bits, by Vitalik Buterin's estimate.
- On 6 December the Ethereum Foundation said BN254 should now be treated as insecure, even against attackers using **normal** computers, and told Tornado Cash users to withdraw over the coming weeks.
- Shor's algorithm breaks all of these curves regardless.

So "zk-SNARK" does not mean quantum-resistant. A Groth16 proof on BN254 is about as exposed as it gets right now.

**zk-STARKs are built on hashes.** A STARK commits to data with Merkle trees and checks it with a hash-based protocol called FRI. No elliptic curves, no pairings, no trusted setup. The price is bigger proofs (tens to hundreds of kilobytes instead of a few hundred bytes). In return, a STARK is about as quantum-safe as a hash-based signature.

Quick test for any zk project: **ask what its commitments are made of.** Elliptic-curve points means exposed. Hashes and Merkle trees means resistant.

## Step 4: where the chains actually stand

### QRL (Quantum Resistant Ledger)

QRL was built for this from day one and has used **XMSS** hash-based signatures since its 2018 launch. QRL 2.0 adds **ML-DSA** alongside XMSS, plus smart contracts, and its new libraries have been audited by Trail of Bits and Halborn. It's the clearest example of a chain that has run on post-quantum signatures for years without incident.

**Why it's safe:** signatures rest on hash functions only.

### Algorand

Algorand has signed its **State Proofs** with Falcon since 2022, so light clients and bridges can check Algorand's history with post-quantum signatures. In August 2026 it added native **Falcon-1024 accounts** on mainnet. The catch: ordinary accounts and consensus still use **Ed25519**, an elliptic curve, and the foundation is targeting broad resilience by the end of 2027.

**Why it's partly safe:** a Falcon account is lattice-protected, but the chain as a whole is still in transition.

### NEAR

NEAR already accepts post-quantum signatures on mainnet. The same rule applies as for Algorand: an account is only protected once you actually switch it.

### Starknet

Starknet is an Ethereum layer 2 whose proofs are **STARKs**, so its proof system was hash-based from the start. It also offers opt-in **Falcon-512** accounts. The weak point is that it settles on Ethereum, so it can't be more secure than Ethereum's own post-quantum migration. Its end-to-end target is 2027.

### Solana

Solana uses Ed25519 today. On 3 December the Solana Foundation set two dates: a recovery-key system that lets users protect assets with post-quantum signatures by **31 March 2027**, and a hash-based consensus upgrade called Quantumglow by the end of 2027. Its two main client teams, Anza and Firedancer, both independently picked **Falcon**.

### Zcash

A team working on Zcash announced "Bonsai", SPHINCS-based signatures for Zcash's transparent pool, with the aim of shipping within weeks.

### Bitcoin and Ethereum

Not quantum-safe today, with very active plans. Parts 2 and 3 cover them.

## Step 5: the Mina question

Mina is one of my favourite designs. The whole chain compresses into one constant-size recursive proof (about 22 KB), so a phone can verify the entire state. I covered how it works in [an earlier post](/forklore/posts/zk-mina-quantum-ai-crypto/). But **Mina is not quantum-resistant**, and it's worth being precise about why:

- Its proof system (Kimchi, with recursion by Pickles) is built on the **Pasta curves**, Pallas and Vesta. They're elliptic curves designed as a pair so that each can efficiently verify proofs made on the other. That's what makes recursion cheap.
- Transactions are signed with **Schnorr signatures over Pallas**, another elliptic curve.
- Its hash function, Poseidon, is fine. Hashes aren't the problem.

So Shor's algorithm would hit Mina twice: once in its signatures and once in its proofs.

On the December classical rumours, there's one nuance. Pasta curves are **not** pairing-friendly. Mina uses a different commitment scheme (an inner product argument) that doesn't need pairings. The specific extra structure that pushed BN254 down to roughly 78 bits doesn't exist on Pasta. Nobody has publicly said whether the new attacks apply to curves like these, so "not pairing-based" is a reason for less worry, not for no worry.

Making Mina truly quantum-safe would mean replacing its recursive proof system with a hash-based one (STARK-style recursion), not just swapping signatures. As far as I could find, Mina hasn't published a dated post-quantum plan.

## The scorecard

| Chain | Signatures today | Proofs | Post-quantum status (Dec 2026) |
| --- | --- | --- | --- |
| QRL | XMSS (hash), ML-DSA in 2.0 | n/a | Post-quantum since 2018 |
| Algorand | Ed25519, opt-in Falcon-1024 | Falcon state proofs | Partly; full resilience targeted end 2027 |
| NEAR | Opt-in post-quantum keys | n/a | Opt-in on mainnet |
| Starknet | Opt-in Falcon-512 | STARK (hash) | Proofs safe; settles on Ethereum |
| Solana | Ed25519 | n/a | Plan: recovery keys by Mar 2027 |
| Mina | Schnorr on Pallas | Kimchi/Pickles on Pasta curves | Not quantum-resistant |
| Bitcoin | ECDSA/Schnorr on secp256k1 | n/a | Drafts and demos (parts 2 and 4) |
| Ethereum | ECDSA (wallets), BLS (validators) | Mixed | Accelerated plan (part 3) |

## The takeaway

Three rules cover most of what you'll read:

1. **"zk" is not a security property against quantum computers.** Ask whether the proofs are built from curves or from hashes.
2. **An opt-in post-quantum account protects only the people who opt in.** A chain where most users still sign with elliptic curves is still mostly exposed.
3. **Hashes are the safe harbour.** That's why QRL started there, why Ethereum is moving validators to hash-based signatures, and why Bitcoin's developers built their December design around SHRINCS.

Next up, part 2: what Anthropic and OpenAI actually said, what Bitcoin's developers did in the week that followed, and whether anyone can really take Satoshi's 1.1 million coins.

## Sources

- [Anthropic and OpenAI joint statement on cryptography (5 Dec 2026)](https://www.anthropic.com/news/joint-statement-cryptography)
- [Ethereum Foundation BN254 advisory, reported by crypto.news](https://crypto.news/ethereum-foundation-bn254-security-warning-tornado/)
- [The Block: Vitalik on BLS12-381 and BN254](https://www.theblock.co/news/defi/2026-12-06-vitalik-buterin-says-cryptography-behind-ethereums-validators-is-no-longer-comfortably-safe-450816)
- [Security Affairs on Anthropic's lattice papers](https://securityaffairs.com/?p=204448)
- [Decrypt: how crypto projects are moving to go quantum-safe](https://decrypt.co/384554/from-bitcoin-to-zcash-how-crypto-projects-are-moving-to-go-quantum-safe)
- [GetBlock: post-quantum status of 15 blockchains](https://getblock.io/blog/quantum-resistant-blockchains/)
- [Solana Compass: Solana's March 2027 target](https://solanacompass.com/news/solana-targets-post-quantum-asset-security-on-mainnet-by-march-31-2027)
- [Mina book: Pasta curves](https://o1-labs.github.io/proof-systems/specs/pasta.html)
- [Mina Schnorr signatures over Pallas (Go package docs)](https://pkg.go.dev/github.com/bronlabs/bron-crypto/pkg/signatures/schnorrlike/mina)
