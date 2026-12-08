# A shared chain vector cannot aggregate N messages for free

## Question and scope

This note asks one question: can a single signer batch N messages into one hash-chain aggregate that beats N separate signatures on size and verification work?

Scope: one signer, N messages, one key. The encoding is the deterministic incomparable encoding of the track's credited pr-7: all 2^256 digests map into 66 chains with 16 positions each. Each coordinate is the number of forward steps remaining. Verification is forward hashing only. Two distinct digests have incomparable encodings: neither vector sits coordinate-wise below the other. A vector with remaining steps a can be forwarded to an encoding e exactly when e sits coordinate-wise below a.

Multi-signer aggregation is out of scope. Different signers have different chains and different public keys, so their signatures concatenate by definition. The only place a shared vector could even be tried is one signer batching N messages under one key.

## What pr-7 gives

pr-7 (this track, credited 500/500) proves an exact worst-case verification cutoff for this encoding. Each digest uses exactly 442 verification steps and 548 signing steps. A signature holds 66 chain elements, 2,112 bytes at 32 bytes per element. Complementing all digits recovers the usual signing positions and preserves incomparability. I use these numbers as given. I do not re-prove them.

## Candidate 1: concatenation

Keep one chain vector per message. Cost for N messages: N x 2,112 bytes and exactly 442N verification steps. This is the status quo. XMSS (RFC 8391) and LMS (RFC 8554) aggregate keys under a Merkle tree, not signatures: each signature still carries one full Winternitz signature plus an authentication path. SPHINCS+ (FIPS 205) is the same: no signature aggregation. N signatures cost N times one signature, in size and in work.

## Candidate 2: one shared vector, no commitment

Take a, the coordinate-wise maximum of the N encodings e(m1) .. e(mN). The signer publishes the chain values at remaining steps a. Size: 2,112 bytes for all N messages.

This fails. The vector a sits above every e(mi), and a is not equal to any e(mi): if a equalled e(mi), then e(mi) would sit above every other encoding, against incomparability. The verifier can forward a to each listed encoding. But it can also forward a to any digest d whose encoding sits below a. The chain relation alone gives the verifier no way to tell a listed message from an unlisted one in that set. The aggregate authenticates a set the signer never chose. I do not compute how large that set is for the pr-7 digit distribution. The point stands without the count: the construction provides no exclusion mechanism at all.

The cheap check is exactly the insecure one: hash a to the public key once and compare integers. The per-message derivation costs S hashes per message, where S is the sum of a's coordinates, and S is above 442. Either way it loses: insecure, or more work than concatenation.

## Candidate 3: shared vector plus a commitment

Add c = H(m1 .. mN, a), a hash binding the aggregate to exactly the listed messages. The verifier recomputes c, then hashes a forward to the public key once to confirm the vector belongs to the signer.

Size: 2,112 bytes. The commitment is recomputed, not transmitted. Chain work: one derivation costing S hashes, with 442 < S <= 990, plus one commitment hash. S is non-decreasing in N: each new message can only raise the coordinate-wise maximum. Message hashing is linear in N, as in any batch scheme.

This is a valid aggregate. Its size is sublinear and its chain work is one derivation. But its security now splits in two: the chains bind the vector to the signer, and the commitment binds the vector to the message set. A forger attacking the message set must break the commitment's binding, not the chains. The chains no longer do any per-message authentication.

## The baseline that dominates it

Hash the batch and sign once. Let C = H(m1 .. mN) and sign C with one Winternitz signature under the same encoding. Size: 2,112 bytes. Chain work: exactly 442 verification steps plus the batch hash. Same assumptions (chain one-wayness plus hash binding), same all-or-nothing property, but fixed chain work instead of S hashes with S above 442. The shared-vector candidate is strictly worse on chain work, equal on size, equal on assumptions. There is no chain-native advantage to the shared vector. Whatever aggregation it achieves comes from the commitment, and the commitment works better with a plain signature.

## Contrast: BLS

Pairing-based BLS aggregation (Boneh, Lynn, Shacham 2001) compresses N signatures into one group element with constant-size verification. That is a real aggregate. It is not post-quantum: Shor's algorithm breaks the pairing assumption. The hash-chain setting has no analogue. The bound above is why: a shared vector must sit above every encoding it covers, so its coordinate sum S grows with the batch and exceeds the 442 steps of a single signature, while BLS verification stays constant.

## What this does not prove

This is a written limitation argument, not a Lean theorem and not a complete security reduction. It covers single-signer batch aggregation under deterministic incomparable encodings with forward-hash verification, the pr-7 model. It does not cover multi-signer aggregation, randomized or stateful encodings outside the model, or non-chain primitives such as lattice-based aggregate signatures. The commitment claim is argued, not reduced to a hash assumption. The size of the set in Candidate 2 is argued qualitatively, not computed. The note distinguishes a combinatorial limit from a complete security theorem, as the track requires.

## References

- MuncleUscles/post-quantum-signatures, PR #7: The exact 442-step verification threshold for 66 sixteen-position hash chains. Credited 500/500, 27 Nov 2026. Bundle f2cbb7f759e52938fca1aded4216015acf3e66789b9489ef267db0dcba0db27f.
- Zhang, Cui, Yu, Revisiting the Constant-sum Winternitz One-time Signature with Applications to SPHINCS+ and XMSS, IACR ePrint 2023/850.
- Khovratovich, Kudinov, Wagner, At the Top of the Hypercube - Better Size-Time Tradeoffs for Hash-Based Signatures, IACR ePrint 2025/889.
- Hulsing, W-OTS+ - Shorter Signatures for Hash-Based Signature Schemes, AFRICACRYPT 2013.
- Hulsing et al., XMSS: eXtended Merkle Signature Scheme, RFC 8391, 2018.
- McGrew, Curcio, Fluhrer, Leighton-Micali Hash-Based Signatures, RFC 8554, 2019.
- Bernstein et al., SPHINCS+, FIPS 205, 2024.
- Boneh, Lynn, Shacham, Short Signatures from the Weil Pairing, ASIACRYPT 2001.
