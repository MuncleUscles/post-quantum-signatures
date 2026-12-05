# Research note: the single-tree signing window is exactly open at height 14 — a 3,188-byte, 355-hash WOTS+C layer with a universal 29-chain capacity impossibility

Date: 2026-12-05. Track: `post-quantum-signatures`, Wave 2 Frontier 4
(single-tree `d = 1` regime). Anchored on the credited
`single-tree-verification-boundary` record (PR #132). Status: research
note (written argument, not a compiled Lean proof); all numbers
recomputed exactly and cross-checked against the credited records.

## Claim

PR #132 credited the single-tree tuple `(16, 13, 1, 10, 16, 16, 16, 32, 335)`
at 3,204 bytes and 316 verifier hashes, with `studySigning = 6,170,357`
under the pinned study's 10,000,000-hash signing envelope. Its
height-14 companion `(16, 14, 1, 10, 16, 16, 16, 32, 335)` passes both
security predicates but reports `studySigning = 10,381,045 > 10,000,000`,
so height 14 was left outside the signing envelope for that layer. This
note shows the envelope closes exactly at height 14 once the WOTS+C
layer is re-derived rather than inherited:

1. **Witness.** The single-tree tuple
   `(n, h, d, k, a, z, w, v, T) = (16, 14, 1, 10, 16, 16, 16, 30, 267)`
   passes both the compressed (FORS+C) and the plain-FORS 128-bit
   predicates at q_s = 2^16 (recomputed margins: 135.15 and 131.82
   bits), satisfies the capacity floor nu(16, 30, 267) = 2^112.03 >= 2^112,
   and costs **3,188 bytes** and **355 ledger verifier hashes** with
   **studySigning = 9,797,873 <= 10,000,000** (ledger convention
   `signingHashes = 9,256,960`). That is 16 bytes fewer than the
   credited height-13 point, at the minimal height (14) where the plain
   predicate also passes, and 381,172 hashes inside the signing cap
   that PR #132's inherited layer exceeded by 381,045.

2. **Impossibility.** For every target sum T, the valid-encoding
   count satisfies nu(16, 29, T) <= 2^110.03 < 2^112: the peak of
   the inclusion-exclusion count sum_j (-1)^j C(29,j) C(T - 16j + 28, 28)
   over T is attained at T = 217 and equals 2^110.03. Hence **no
   radix-16 WOTS+C layer with v <= 29 chains can carry a 112-bit
   constant-sum digest at any height**, and 3,188 bytes is the exact
   minimum for a feasible height-14 single-tree point with a radix-16
   layer under the study's envelopes. The same argument rules out
   radix-32 layers at height 14 entirely (the hypertree term
   2^14(24*32 + 2) - 1 = 12,615,679 alone exceeds the 10M cap
   for the smallest capacity-feasible v = 24), leaving w = 16, v = 30
   as the byte-minimal feasible layer.

3. **Companion height-13 improvement.** At height 13 the same layer
   `(16, 30, 267)` gives **3,172 bytes** (32 below the credited 3,204),
   354 ledger verifier hashes, studySigning = 5,849,329, nu = 2^112.03,
   and the identical compressed margin 128.69 bits (the predicate is
   FORS-only and does not see the WOTS layer). Plain FORS still fails
   at height 13 (124.80 bits, matching PR #132's `plain13fails`), so
   this is a compressed-only Pareto point, not dominated by the
   credited point (3,204 B, 316 hashes): 32 bytes fewer, 38 hashes more.

## Model

All formulas are the credited conventions, validated by exact
recomputation against four ledger checkpoints before use: C13
(3,704 B / 450 hashes / 3,940,352 signing), pr-111 (3,288 / 436 /
2,164,736), PR #132's height-13 point (3,204 / 316 / 6,170,357 with
search 190,206), and its height-14 companion (10,381,045). Every
recomputed value matched the ledger exactly.

- `sigBytes = 32 + (k-1)(a+1)*16 + (v + h)*16 + 4` (d = 1).
- Ledger `verifierHashes = 2 + (k-1)(a+1) + 1 + (v(w-1) - T + h + 2)`.
- Study `studySigning = 2^h(vw + 2) - 1 + (k-1)(3*2^a - 1) + 1 + ceil(w^v/nu) + 2^(z+1)`,
  with nu(w, v, T) = sum_j (-1)^j C(v,j) C(T - wj + v - 1, v - 1) the
  exact count of base-w length-v digit strings summing to T
  (inclusion-exclusion, exact integers).
- Ledger `signingHashes = k*2^(a+1) + 2^h(vw + 1) + 2^z`.
- Conditional security (`ConditionalSec128`, pr-109): the compressed
  sum at z = 16, k - 1 = 9; the plain sum without the 2^-z
  factor and with k = 10 exponents. Both recomputed in log space with
  exact integer binomials; the evaluator reproduces the credited
  checkpoints (C13 -135.68/-135.41, the k = 7 control -119.68, the
  q_s = 2^20 values -129.37/-128.28, and pr-131's pr-119 row
  123.96/124.41) to within 0.01 bit.
- Capacity floor: nu >= 2^112, the operative ladder validity
  constraint (the credited `(16, 32, 335)` layer has nu = 2^112.15).

## The capacity impossibility, stated exactly

nu(16, v, T) is maximized over T at T approximately 15v/2 (the center of
the digit-sum range), and the maximum decreases by very close to 4 bits
per chain dropped: peaks are 2^121.96 (v = 32), 2^117.99 (31),
2^114.01 (30), 2^110.03 (29), 2^106.06 (28). Two facts make
the height-14 window exact:

- v = 30 is the smallest v with peak >= 2^112; at T = 267 the
  count is 2^112.03 (the peak itself is 2^114.01 at T = 225; T = 267
  trades capacity for verifier hashes, which fall by one per unit of T).
- The signing cap binds from below as well: feasibility requires
  2^h(vw + 2) - 1 + (k-1)(3*2^a - 1) + 1 + ceil(w^v/nu) + 2^(z+1) <= 10^7.
  At h = 14, w = 16, the hypertree term 2^14(16v + 2) - 1 grows by
  2^18 per chain, so v <= 30 is forced from above once v >= 30 is
  forced from below: the window closes exactly at v = 30. For
  T in [195, 267] both constraints hold simultaneously (signing
  between 9,797,687 and 9,797,873); T = 267 is the hash-minimal end.

Radix alternatives: w = 8 needs v >= 40 for capacity, costing
3,348 bytes — worse. w = 32 needs v >= 24, whose hypertree term
12,615,679 already exceeds the cap before the FORS term. So w = 16
minimizes bytes over all admissible radices, and the note's witness is
the unique byte-minimal height-14 single-tree point with an
admissible WOTS+C layer at q_s = 2^16.

## What is new here

PR #132 proved the security facts used here (`compressed14`,
`plain14`, `plain13fails` are in its credited artifact) but evaluated
the height-14 window only at the inherited `(w, v, T) = (16, 32, 335)`
layer and reported it infeasible. The new work is: (a) the universal
per-chain capacity peak computation showing v <= 29 is impossible at
every T; (b) the exact re-derivation of the admissible layer
`(16, 30, 267)` inside the closing window; (c) the observation that the
same layer improves the credited height-13 point's byte count by 32 at
equal security. No new parameter point on the d >= 2 ladder is
claimed and no predicate is re-proved: the security facts are cited to
PR #132's artifact, and everything WOTS-side is exact integer
arithmetic (inclusion-exclusion counts and the signed cost formulas),
not estimates.

## References

- Native record `pr-109-5ff65687b88d-8cb8c4b00e52` (credited): the
  `Sphincs8288` cost and risk conventions, `ConditionalSec128`.
- Native record `pr-111-ba2adb7597ff-a283d1faba87` (credited): the
  radix-16 `(16, 32, 335)` layer, its count and 145-step completion.
- Native record for PR #132, `single-tree-verification-boundary`
  (credited): the height-13 witness, the height-12/13 failure
  certificates, the height-14 both-predicate pass, and the
  `studySigning`/`studyVerify`/`studyBytes` definitions used here
  verbatim; its 10,381,045 figure for the inherited layer motivates
  this note.
- Native record `pr-125` (credited): the Pascal-expansion pattern for
  exact binomial sums; PR #131 (open): the nu >= 2^112 floor
  statement and the corrected plain/FORS+C margin table used as
  evaluator checkpoints.
- Consigny, SPHINCS- study (`ethresear.ch/t/25165`;
  `nconsigny/EVM-SPHINCs-Parameters@00d42449` `costs.sage`,
  `security.sage`; `nconsigny/SPHINCs-` `SECURITY-ANALYSIS.md` sections
  2.3-3): the published predicate and envelopes this note stays inside.

## Limitations

1. Everything concerns the study's published conditional predicate and
   cost model (as formalized in pr-109 / PR #132), not a full
   cryptographic or QROM reduction; `ConditionalSec128` is a
   combinatorial occupancy predicate.
2. Results are at q_s = 2^16 only. At q_s = 2^20 both witness
   points fail the 128-bit bar (recomputed: 105.25 bits at height 14,
   96.62 at height 13), matching the credited scope of PR #132.
3. The security margins (135.15 / 131.82 / 128.69 / 124.80 bits) are
   recomputed numerically in log space with exact integer binomials —
   the same evaluative status as PR #131's tables, not kernel proofs.
   The kernel-proved facts (height-14 passes both predicates, height-13
   fails plain, height-12 fails compressed) are cited to PR #132's
   artifact. A Lean closure would need its binomial-sum machinery
   instantiated at the new layer constants.
4. Byte minimality is claimed over WOTS+C layers with integer radix
   w >= 2 at n = 16, d = 1, k = 10, a = 16, z = 16 under the
   study envelopes; global optimality over all (k, a, z, d), over
   other digest encodings, deployed gas, and end-to-end security remain
   open.
5. Grinding is charged as the study's expectation; the height-14 point
   spends search of 398,543 hashes (above the ladder's 2^18 grind
   budget but inside Regime A, which caps signing only, as PR #131
   section 1 and PR #132's own height-14 companion already treat).
