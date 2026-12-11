---
title: 'Hashcover: a minimal, opt-in hash-based cover for Bitcoin'
description: 'A smaller alternative to the cryptography upgrade proposed by Bitcoin Core developers: P2MR plus opt-in SHRINCS signatures, nothing more'
date: 2026-12-11
permalink: /hashcover/
language: en
type: text
topics: ['bitcoin', 'cryptography', 'quantum']
---

Today, together with a few friends maintaining Bitcoin implementations, we announced [Hashcover](https://hashcover.org/), a proposal to prepare Bitcoin for a possible weakness of elliptic curve cryptography in the least invasive way.

Hashcover does two things and nothing more: pay-to-merkle-root (P2MR), to hide script trees under a hash, and an opt-in SHRINCS signature check, a compact hash-based scheme, so that whoever is worried can add hash-based security on top of secp256k1 without giving anything up.

No tripwire that could one day switch off secp256k1 for the new outputs, no P-521, no new rules unrelated to the new scheme, and no door opened to "freeze or burn the coins" debates. Hashcover is a subset of the [earlier proposal](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade) published on Delving Bitcoin, which we consider too broad.

I'm listed among the supporters for [Bitcoin Roots](https://github.com/LuganoPlanB/bitcoin-roots/releases) and the [LNP/BP Association](https://github.com/LNP-BP).

- Website: [hashcover.org](https://hashcover.org/)
- Announcement: [James O'Beirne on X](https://x.com/jamesob/status/2131475522525831211)
- BIPs: [bitcoin-hashcover/bips](https://github.com/bitcoin/bips/compare/master...bitcoin-hashcover:bips:p2mr-checkshrincs)
- Implementation: [bitcoin-hashcover/bitcoin](https://github.com/bitcoin-hashcover/bitcoin/tree/p2mr-checkshrincs)
