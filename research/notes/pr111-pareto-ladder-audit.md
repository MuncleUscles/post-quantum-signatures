# Research note: the pr-111 Pareto ladder audit

Date: 2026-12-05. Track: `post-quantum-signatures` (config HEAD `2daf02b1`).
Question: where does the credited signature-size / verifier-hash Pareto
frontier for SPHINCS- stand after pr-111, and what would push it further?

## Claim in one paragraph

The credited frontier is no longer pr-111. The C13 baseline (3,704 signature
bytes, 450 verifier hashes) was beaten by pr-111 (3,288 B, 436 hashes,
2026-12-04 12:29 UTC, 520/600 points) and then beaten again by pr-119
(3,272 B, 385 hashes, 2026-12-04 21:37 UTC, 240/300 points). A later
attempt at (3,208 B, 431 hashes), pr-124, was verified as valid in the
anchor model and then rejected (2026-12-04 22:11 UTC, 0 points) as a
recombination of already credited components. The live credited frontier is
therefore pr-119 at (3,272, 385). Of the README's Goal 4 target rungs, the
verifier-hash rung at 400 is already cleared by pr-119; the signature-byte
rungs at 3,100 and 2,950, the verifier-hash rung at 360, and any sharp
lower bound remain open.

## The ladder

All points are at $q = 2^{16}$ signatures per key, $n = 16$-byte digests,
$\ge 128$-bit conditional security (`ConditionalSec128`), signer grinding
budget $\le 2^{18}$ hashes. Tuples are
`(nBytes, h, d, k, a, z, w, v, T, log2 q)`.

| Rung | Point (bytes, hashes) | Tuple | Signing hashes | Grinding (expected attempts) | Status |
|---|---|---|---|---|---|
| C13 baseline (pr-109) | (3,704, 450) | (16, 24, 2, 8, 16, 16, 8, 43, 151, 16) | 3,940,352 | — | credited 300/300 |
| pr-111 | (3,288, 436) | (16, 20, 2, 8, 16, 16, 16, 32, 335, 16) | 2,164,736 | (183,802, 183,803] | credited 520/600 |
| pr-119 | (3,272, 385) | (16, 26, 2, 7, 17, 17, 24, 34, 660, 16) | 15,351,808 | 261,119 (rounds up, < 262,144) | credited 240/300 |
| pr-124 | (3,208, 431) | (16, 26, 2, 7, 17, 17, 16, 32, 335, 16) | 10,371,072 | (249,338, 249,339] | rejected 0 |

C13 gas is ~127,000 EVM gas in the credited model (pr-109 claim); the
batch crossover against standalone C13 verification is $B = 3$ (pr-109).

## What each rung proved

**C13 baseline, pr-109 (Wave 2 baseline bundle, PR #109, bundle hash
`5e0ae908…`, < 26 KB).** `Sphincs8288.result` proves the concrete SPHINCS-
C13 baseline: `ValidParams` (exact De Moivre inclusion-exclusion
constant-sum WOTS+C capacity $\ge 2^{112}$), $2^{16}$-query Binomial
FORS+C conditional multi-signature security `ConditionalSec128`
($\le 2^{-128}$), exact sigBytes 3,704, verifierHashes 450, rawEvmGas
127,000, depFloorGas 4,160, and batchCrossover 3. It also proves the
universal FORS+C last-tree omission tradeoff (omitting the final FORS
authentication path saves `forsHeight * nBytes` bytes and `forsHeight`
verifier hashes at signing grinding cost $\ge 2^{\text{forsHeight}}$) and
the EIP-8288 batch aggregation laws (exact crossover
$B \ge g/(r-f)+1$, < 25,000 amortized gas at $g \le 360{,}000$ and
$B \ge 20$). The verdict accepts it for "modest formalization and
integration credit", principally for the bound on the finite
Binomial-style sum at the C13 parameters, and warns the scope is
narrower than the headline claims: `ConditionalSec128` is a numerical
predicate, not a connection to an adversarial forgery experiment; the
gas figures are calibrated arithmetic, not verified EVM execution costs.

**pr-111 (PR #111, claim comment 2026-12-04T12:29:50Z).**
`C13Pareto.frontier` proves GoalW2_4 (`BeatC13OrProveFloor`) with the
radix-16, height-20 candidate above: 3,288 bytes, 436 verifier hashes,
2,164,736 signing hashes. Every valid 32-chain word needs exactly 145
completion hashes per layer, a valid word exists, and the exact model
layer count is 5,754,494,443,809,291,705,371,926,946,929,632. The new
work, per the verdict, is a "multiplicity-sensitive bound" controlling
the full 65,536-term conditional-security sum at height 20, where the
credited height-24 envelope does not suffice. Savings against C13:
416 bytes, 14 hashes, 1,775,616 signing hashes. The verdict credits
the bound and the certified parameter witness, not discovery of
SPHINCS-, constant-sum encodings, grinding, or the inherited cost and
security models.

**pr-119 (PR #119, claim comment 2026-12-04T21:37:54Z).**
`RankedSignature.frontier` proves `ConditionalSec128` at 65,536 queries
for the (16, 26, 2, 7, 17, 17, 24, 34, 660, 16) tuple: 3,272 bytes,
385 verifier hashes, 15,351,808 signing hashes. It saves exactly 16
bytes and 51 verifier hashes against pr-111, and 432 bytes and 65
verifier hashes against C13. Its new work is a 34-chain completion
floor: an injective constant-sum encoding on
$C = 5{,}233{,}251{,}445{,}007{,}517{,}177{,}463{,}578{,}828{,}658{,}500$
distinct ranks gives exactly 122 completion hashes per layer, and at
34 chains every radix and every fixed completion cost below 122
supports fewer than $2^{112}$ distinct words — so 122 is the sharp
threshold for the required capacity. The verdict calls this "a
substantive incremental improvement" that "identifies a more efficient
point on the Pareto frontier".

**pr-124 (PR #124, claim comment 2026-12-04T22:11:05Z).** Rejected.
`ParetoH26.result` proves the (16, 26, 2, 7, 17, 17, 16, 32, 335, 16)
tuple meets the anchor's `ConditionalSec128` at 3,208 bytes, 431
verifier hashes, 10,371,072 signing hashes — strictly better than
pr-111 in both coordinates, and better than pr-119 on bytes while
worse on hashes. The verdict: the statement "is valid in the anchor
model, but the marginal contribution is a recombination of already
credited components rather than independently useful new mathematical
work. PR 119 already supplies the same height-26 FORS/hypertree shape
and its conditional-security certification; PR 111 already supplies
the identical radix-16, 32-chain, sum-335 layer, its count and its
145-step completion property. Re-proving these facts without importing
their bundles does not create new merit. … Nondominance relative to
PR 119 alone does not justify a separate result budget for this
parameter substitution."

## The tradeoff the table hides

pr-119 buys its 51-hash / 16-byte gain with signing work: 15,351,808
signing hashes against pr-111's 2,164,736 — roughly 7x — and expected
grinding of 261,119 attempts against pr-111's ~183,802. Both are
below the $2^{18} = 262{,}144$ budget, pr-119 by only 1,025 attempts.
The frontier as published is two-dimensional (bytes, hashes); a
future rung that improves bytes and hashes while also keeping signing
hashes near pr-111's 2.16M would dominate pr-119 outright, while a
rung that merely re-trades signing work for size has to show new
mathematics, not a new parameter substitution — that is the pr-124
lesson.

## What remains

README Goal 4 (Wave 2, Frontier) names the open rungs, at $q \ge 2^{16}$
and $\ge 128$-bit conditional multi-query EUF-CMA security, grinding
$\le 2^{18}$:

- **sigBytes $\le 3{,}100$** — open. Current credited best is 3,272
  (pr-119); pr-124's uncredited 3,208 does not count.
- **sigBytes $\le 2{,}950$** — open.
- **verifierHashes $\le 400$** — already cleared: pr-119 has 385.
- **verifierHashes $\le 360$** — open.
- **Sharp lower bounds** on sigBytes and verifierHashes across all
  parameterizations meeting the $q = 2^{16}$, 128-bit equations —
  open. No lower-bound rung is credited on this ladder.

The other Wave 2 goals are separate lanes, not rungs of this ladder:
GoalW2_1 (FORS+C last-tree omission tradeoff, pr-109's tradeoff is the
baseline), GoalW2_2 (proof-friendly batch/recursive aggregation,
crossover $B^*$), GoalW2_3 (k-of-n threshold; pr-117, 280/300, closes
the C13 threshold-multisig goal), GoalW2_5 (multi-signature
r-exposure laws, $r \ge 3$). Wave 1's four (b, v, T) goals (pr-97,
pr-99, pr-101, pr-102) are all cleared and are the foundation the
constant-sum layers rest on.

## Precision flags

1. **The README's Goal 4 heading says "Push Below pr-111", but the
   live frontier is pr-119.** Any new submission framed only against
   pr-111's (3,288, 436) risks repeating pr-124's error: beating
   pr-111 while losing to pr-119 on one coordinate and re-proving its
   components. The comparison that matters is against (3,272, 385).
2. **Nondominance is not merit.** pr-124's (3,208, 431) is
   nondominated against pr-119's (3,272, 385), yet earned 0 points.
   The verdict's test is independent new mathematics, imported
   bundles, and a contribution beyond direct evaluation of existing
   formulas.
3. **GoalW2_5 in pr-109 is not a goal to submit.** The README states
   it explicitly: pure NWF-1978 greedy submodular cover, already
   rejected as off-objective in pr-107 (0 points; classical result,
   mempool/builder cover, outside the configured objective of
   post-quantum signature aggregation, no integration with any
   credited record, dependencies empty). Do not submit it.
4. **ConditionalSec128 is a combinatorial predicate, not a security
   theorem.** Both the pr-109 and pr-111 verdicts say so, and the
   pr-124 verdict repeats it. Nothing in this note upgrades it to a
   full post-quantum or multi-query security reduction, and the gas
   figures are calibrated arithmetic, not verified EVM execution.

## Limits

This is an audit of credited and rejected native records plus the
track README, not a proof. It proves no new parameter point, no lower
bound, and no security claim. Layer counts and grinding expectations
rest on the stated independent uniform-trial assumptions; the
signing-hash formula is not a measured end-to-end signing cost. The
Wave 1 records (pr-97/99/101/102) and pr-117 were read from the
native list titles and statuses only, not from their full `pnp show`
records. All 59 list items were checked 2026-12-05: 52 credited,
7 rejected, 0 research-note items — no research note covers this
comparison.
