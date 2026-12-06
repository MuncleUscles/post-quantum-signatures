# The exact size of the Candidate 2 down-set

## Question and scope

PR #15 proved that a shared chain vector alone cannot aggregate N messages: the vector authenticates every digest whose encoding sits below the coordinate-wise maximum, with no exclusion mechanism. Its verdict named the missing piece: no bound was actually computed, because the set size in Candidate 2 was left uncounted. This note counts it exactly.

Scope: one signer, N messages, one key, under pr-7's deterministic incomparable encoding. The shared vector is a, the coordinate-wise maximum of the N encodings. The down-set is the set of encodings below a. I count codewords first, then translate the count to digests.

## What pr-7 gives

pr-7 (this track, credited 500/500) proves an exact worst-case verification cutoff for 66 chains with 16 positions. Each digest uses exactly 442 verification steps and 548 signing steps. A codeword is a vector x in [16]^66 with rank sum(x) = 548. The encoding maps all 2^256 digests injectively into the rank-548 layer, and the layer is an antichain. A signature holds 66 chain elements, 2,112 bytes at 32 bytes per element. I use these numbers as given. I do not re-prove them.

Layer sizes, verified by exact convolution against pr-7's credited numbers: N(441) = 112101650233209645042019189632703548151609162860367953232562543460027527343276 and N(442) = 116447303614810365777943216526551517424194884344492365343285200720362736940186, where N(r) counts the vectors of rank r. The layer holds N(442) codewords, about 1.0057 times 2^256, so the encoding uses 2^256 of the N(442) available codewords.

## The exact count

Let a be a coordinate-wise maximum vector with coordinate sum S and deficit d = S - 548. The deficit is the slack between a and the rank-548 layer. For N >= 2 distinct encodings, d >= 1, and d <= 442, with d = 442 exactly when a is the all-15 vector.

Theorem. The number of rank-548 codewords below a is exactly D(a) = [t^d] prod_{i=1}^{66} (1 + t + ... + t^{a_i}), the coefficient of t^d in that product.

Proof. A codeword x of rank 548 sits below a exactly when the slack vector u = a - x satisfies 0 <= u_i <= a_i for every i and sum(u) = d. The map x -> a - x is a bijection between the down-set and these slack vectors. The generating function for slack vectors is prod_i (1 + t + ... + t^{a_i}), and the count is its coefficient of t^d. The count is computed exactly by integer convolution. No floating point is used anywhere.

The count depends on a only through its deficit d and its coordinate caps a_i. Two canonical profiles bracket the range. The even profile spreads S as evenly as possible over the 66 coordinates. The concentrated profile puts as many coordinates at 15 as possible and the rest at 0. Random max vectors fall between them. The table below gives exact layer counts for both profiles.

Closed form for small deficits. When no cap binds, that is when min_i a_i >= d, the slack count is stars and bars: D(a) = C(d+65, 65). The even profile satisfies this for d <= 7, so D(a) = 66, 2211, 50116, 12103014 and 1473109704 at d = 1, 2, 3, 5 and 7. These match the convolution exactly.

## Computed table

Columns: d is the deficit S - 548. Layer (even) and Layer (conc.) are the exact codeword counts D(a) for the even and concentrated profiles. Digests (even) and Digests (conc.) are the exact digest counts for the canonical layer-prefix encoder defined below. The concentrated digest column uses the arrangement with the 15s in the first coordinates.

| d | S | Layer (even) | Layer (conc.) | Digests (even) | Digests (conc.) |
|---|---|---|---|---|---|
| 1 | 549 | 66 | 37 | 66 | 2 |
| 2 | 550 | 2211 | 703 | 2211 | 73 |
| 3 | 551 | 50116 | 9139 | 50116 | 1369 |
| 5 | 553 | 12103014 | 749398 | 12103014 | 173641 |
| 7 | 555 | 1473109704 | 32224114 | 1473109704 | 9742174 |
| 10 | 558 | 828931103949 | 5171970297 | 828931103949 | 1986279399 |
| 20 | 568 | 14039201102453908620 | 1210269531867786 | 14039201102453908620 | 705232253694891 |
| 50 | 598 | 1155898107220921075463674470362148 | 26577074487740984299610008 | 1155898107220921075463674470362148 | 21551246427636372152222253 |
| 100 | 648 | 54662155000170538822192051923596522724864892566 | 4714028357381490935451692785525524304 | 54662155000170538822192051923596522724864892566 | 4313207233312513349810784605916791127 |
| 200 | 748 | 64647070009907205377171239972995590372721855278971564695478608 | 4949168682918928406475310456833627616600289549596569 | 64647070009907205377171239972995590372721855278971564695478608 | 4799984615215241771880819481235037338927848505602875 |
| 300 | 848 | 15409030389308135202829551501568607480675598878136617755000035623831493 | 4166697752693930129717364525370448164469711403538997890533935790 | 15409030389308135202829551501568607480675598878136617755000035623831493 | 4108524406429271464685798269662731061179580163333250158938775494 |
| 442 | 990 | 116447303614810365777943216526551517424194884344492365343285200720362736940186 | 116447303614810365777943216526551517424194884344492365343285200720362736940186 | 115792089237316195423570985008687907853269984665640564039457584007913129639936 | 115792089237316195423570985008687907853269984665640564039457584007913129639936 |

At d = 442 both profiles are the all-15 vector, so the layer count is N(442) and the digest count is exactly 2^256, the whole digest space.

## From codewords to digests

The layer count D(a) counts codewords. The number of digests it authenticates depends on which 2^256 of the N(442) codewords the encoder uses, and pr-7 does not fix that choice: its encoder is existential, proved to exist, not given as an explicit list. So for an arbitrary encoder the digest count lies in the exact interval [max(0, 2^256 + D(a) - N(442)), min(2^256, D(a))]. It is exactly 2^256 exactly when a is the all-15 vector.

For a canonical encoder the count is exact. pr-7's own artifact defines one order on codewords: its `words` list, lexicographic with the first coordinate most significant and digits ascending. Take the encoder to be the first 2^256 codewords of that list. Call its last codeword t. Then a digest is authenticated exactly when its codeword is below a and lexicographically at most t. A digit dynamic program over the 66 coordinates computes this count exactly, and it was validated against brute-force enumeration on small parameters.

Two exact consequences follow. First, the threshold t starts with coordinates 15, 15. So whenever the max vector a has first coordinate at most 14, every codeword below a is lexicographically before t, and the digest count equals the layer count D(a) exactly. The even profile satisfies this for every d <= 375, which is why the Digests (even) column equals the Layer (even) column throughout the table. Second, the concentrated digest count depends on the arrangement of the 15s, because the lexicographic order breaks the symmetry between coordinates. The table gives the arrangement with the 15s first. The digest count is always at most D(a), and the gap between the two columns at each d is exactly the encoder-range effect.

## Consistency check

The exposure-law lemma on this track proves that any two distinct rank-442 codewords expose at least 37 codewords above their coordinate-wise minimum. Complementing digits maps the rank-548 down-set below a maximum to the rank-442 up-set above a minimum, so that minimum is the same quantity as the minimum of D(a) over deficit-1 maxima. My formula gives exactly 37 there, attained by the concentrated profile. The two results agree.

## Security reading

PR #15 said the shared vector authenticates a set the signer never chose, but left the size uncounted. The count is now exact, and it is far larger than the batch in every case. A two-message batch with deficit 1 already authenticates 66 digests on the even profile, not 2. At deficit 10 it authenticates about 8.3 x 10^11 digests. At deficit 50 it authenticates about 1.2 x 10^30. The authenticated set grows explosively with the deficit, and the deficit grows with the batch: each new message can only raise the coordinate-wise maximum. The concentrated profile is the best case for the defender and still authenticates about 5.2 x 10^9 digests at deficit 10. There is no deficit at which the shared vector authenticates only the listed messages, except the degenerate case of a single message. The commitment fix of PR #15 Candidate 3 remains the only valid use of a shared vector, and the batch-sign baseline still dominates it.

## What this does not prove

This is a written counting argument, not a Lean theorem and not a complete security reduction. It covers single-signer batch aggregation under deterministic incomparable encodings with forward-hash verification, the pr-7 model. It does not cover multi-signer aggregation, randomized or stateful encodings outside the model, or non-chain primitives such as lattice-based aggregate signatures. The digest count for the canonical encoder assumes the layer-prefix encoder; for any other encoder the digest count lies in the interval stated above, and the layer count D(a) is the exact encoder-independent upper bound. The minimum exposure and the dominance-probability bounds are prior work, cited below, not re-proved here. The note distinguishes a combinatorial count from a complete security theorem, as the track requires.

## References

- MuncleUscles/post-quantum-signatures, PR #7: The exact 442-step verification threshold for 66 sixteen-position hash chains. Credited 500/500, 27 Nov 2026. Bundle f2cbb7f759e52938fca1aded4216015acf3e66789b9489ef267db0dcba0db27f.
- MuncleUscles/post-quantum-signatures, PR #14: LYM for products of chains: one hash-chain layer minimizes average verifier work. Credited. The layer sizes N(441) and N(442) used here are its exact numbers.
- MuncleUscles/post-quantum-signatures, PR #15: A shared chain vector cannot aggregate N messages for free. Credited 300/300, 29 Nov 2026. This note counts the set its verdict left uncounted.
- MuncleUscles/post-quantum-signatures, r-codeword exposure law: Exact minimum r-codeword exposure on constant-sum WOTS+C codes. Formal lemma. Its rank-442 minimum of 37 is the consistency check above.
- MuncleUscles/post-quantum-signatures, average-cost dominance-security limits: Sharp average-cost, dominance-security, and proof-friendly aggregation limits. Research note. Its dominance probabilities and top-ball collapse are averages over distributions, not the count below a given vector computed here.
- Zhang, Cui, Yu, Revisiting the Constant-sum Winternitz One-time Signature with Applications to SPHINCS+ and XMSS, IACR ePrint 2023/850.
- Khovratovich, Kudinov, Wagner, At the Top of the Hypercube - Better Size-Time Tradeoffs for Hash-Based Signatures, IACR ePrint 2025/889.
- de Bruijn, van Ebbenhorst Tengbergen, Kruyswijk, On the set of divisors of a number, Nieuw Archief voor Wiskunde, 1951. The symmetric-chain decomposition behind pr-7.
- Hulsing et al., XMSS: eXtended Merkle Signature Scheme, RFC 8391, 2018.
