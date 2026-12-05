# The PORS+FP bytes–verifier-hashes Pareto frontier at both query budgets

## What this note does

This note maps, exactly, the full signature-bytes versus verifier-hashes
Pareto frontier for the study's `W+C_P+FP` (PORS+FP) variant of SPHINCS- on
the post-quantum-signatures track, at both canonical query budgets
(`q_s = 2^16` and `q_s = 2^20`), under the track's dual hash caps
(signing `<= 10,000,000` expected hashes, verifier `<= 450` hashes) and the
`>= 128`-bit clipped hypergeometric-binomial security predicate. It verifies the known points, then reports the complete frontier and the
new points on it.

## Headline results

1. **The Goal 4 verifier-hash rung at 360 is cleared at both budgets.**
   The pr-127 audit left `verifierHashes <= 360` open. It is now cleared:
   - `q_s = 2^16`: **351 verifier hashes at 2,984 signature bytes**
     (`h=24, d=2, k=9, a=13, w=14, l=34, swn=327, mmax=83`;
     signing `9,858,133`).
   - `q_s = 2^20`: **342 verifier hashes at 3,224 signature bytes**
     (`h=24, d=2, k=8, a=16, w=12, l=36, swn=291, mmax=95`;
     signing `9,830,027`).
2. **The low-verifier-hash extreme is 227 hashes (`q_s = 2^16`) and 240
   hashes (`q_s = 2^20`).**
   - `q_s = 2^16`: **227 hashes at 3,944 bytes**
     (`h=24, d=2, k=9, a=13, w=4, l=64, swn=139, mmax=83`;
     signing `9,878,497`).
   - `q_s = 2^20`: **240 hashes at 4,120 bytes**
     (`h=26, d=2, k=9, a=14, w=4, l=64, swn=138, mmax=92`;
     signing `9,112,597`).
3. **The byte records are confirmed as the minima of the searched space.**
   No point in the searched space beats **2,792 bytes** at `q_s = 2^16`
   (PR #137) or **3,000 bytes** at `q_s = 2^20` (PR #137). The search
   therefore supports, from the other side, the floor claims in PR #137
   (which proves single-tree lower bounds of 2,804 / 3,012 bytes).
4. **The frontier is a smooth one-parameter tradeoff.** At each budget it
   is (almost entirely) a single `(h, k, a)` shape with the WOTS+C radix `w`
   as the dial: large `w` gives few bytes and many verifier hashes, small `w`
   the reverse. The tables below are the complete frontier, not a sample.

## Model (pinned)

All quantities use the study's model at
`nconsigny/EVM-SPHINCs-Parameters@00d42449` (`costs.sage`, `security.sage`,
`octopus_pmf.py`), as formalised on the track (pr-109 `Sphincs8288` model)
and as used by PR #134 (whose Lean artifact `PorsCosts.costs` this note's
arithmetic matches term for term). `n = 16` bytes, randomness `32` bytes,
counter `4` bytes.

- WOTS+C chain count: `l = ceil(128 / log2 w)`.
- Valid-encoding count `nu(l, swn, w)` (exact integer inclusion-exclusion):
  the number of length-`l` vectors over `{0..w-1}` summing to `swn`.
- Signature bytes (PORS+FP):
  `sigBytes = 32 + d*((h/d)*16 + l*16 + 4) + (k+mmax)*16`.
- Verifier hashes:
  `verifierHashes = 1 + (k+mmax) + d*((w-1)*l - swn + 2) + h`.
- Expected signing hashes:
  `signingHashes = d*merklePerLayer + d*ceil(w^l/nu) + (3*t - 1)
  + 2*ceil(2^octopusWork)`, where `t = k*2^a`,
  `merklePerLayer = 2^(h/d)*(l + l*(w-1) + 1) + (2^(h/d) - 1)`,
  and `octopusWork` is the Octopus interleave-table log2 grinding work at
  `mmax` (expected attempts `2^octopusWork`).
- Security (PORS+FP clipped predicate, `security.sage`):
  `sigma = sum_r Binom(q_s, r; 2^-h) * C(min(r*k, t), k) / C(t, k)`,
  bits `= -log2(max(2^-128, sigma))`, required `>= 128`. The `2^-128`
  term is the hash-preimage floor; this note reports the *margin* above
  128 instead.
- Octopus threshold `mmax` follows the study's `compute_mmax` rule
  (smallest `mmax` whose PORS+FP total expected time is within `1.11x` of
  the FORS+C total), as used by both credited PORS+FP submissions
  (PR #134, PR #137). At the byte-record point the rule's `mmax` is already
  the smallest feasible one under the signing cap (`mmax = 82` there costs
  `10,220,309` signing hashes, over the cap).

## Validation: the known points reproduce exactly

The independent Python reimplementation reproduces every number of the
two credited PORS+FP points (PR #134) and the two open record points
(PR #137) to the integer:

| point | sigBytes | verifierHashes | signingHashes | security margin |
|---|---|---|---|---|
| PR #134, `q=2^16` (`24,2,9,13,w=16,swn=356,mmax=83`) | 2,920 | 369 | 9,352,009 | 0.309 bits |
| PR #134, `q=2^20` (`24,2,8,16,w=16,swn=354,mmax=95`) | 3,096 | 384 | 9,470,293 | 2.826 bits |
| PR #137, `q=2^16` (`24,2,9,13,w=24,swn=480,mmax=83`) | 2,792 | 449 | 9,698,479 | 0.309 bits |
| PR #137, `q=2^20` (`24,2,8,16,w=22,swn=450,mmax=95`) | 3,000 | 450 | 9,903,881 | 2.826 bits |

(All four reproduce exactly; the PR #134 signing figures are those in its
submission record.)

## Search space

Exhaustive over `h` in `16..28`, `d` a divisor of `h`, `k` in `6..12`,
`a` in `11..18`, `w` in
`{4,5,6,7,8,9,10,12,14,16,18,20,21,22,23,24,25,26,28,30,32,36,40,48,56,64,96,128,192,256}`,
with `swn` the largest value whose expected signing hashes stay within
the `10,000,000` cap, `mmax` by the study's rule, and the security predicate
and both caps enforced. 394 `(h,k,a)` shapes pass security at `q_s = 2^16`;
2,932 points are feasible there. The frontier below is the Pareto set.

## The frontier at `q_s = 2^16` (65,536 queries)

Columns: bytes, verifier hashes, signing hashes, security margin above
128 bits, then `(h, d, k, a, w, l, swn, mmax)`.

| bytes | vh | signing | margin | parameters |
|---|---|---|---|---|
| 2,792 | 449 | 9,698,479 | 0.309 | 24, 2, 9, 13, 24, 28, 480, 83 |
| 2,824 | 433 | 9,670,775 | 0.309 | 24, 2, 9, 13, 22, 29, 453, 83 |
| 2,856 | 415 | 9,415,241 | 0.309 | 24, 2, 9, 13, 20, 30, 423, 83 |
| 2,888 | 393 | 9,506,747 | 0.309 | 24, 2, 9, 13, 18, 31, 391, 83 |
| 2,920 | 369 | 9,352,009 | 0.309 | 24, 2, 9, 13, 16, 32, 356, 83 |
| 2,984 | 351 | 9,858,133 | 0.309 | 24, 2, 9, 13, 14, 34, 327, 83 |
| 3,048 | 329 | 9,443,185 | 0.309 | 24, 2, 9, 13, 12, 36, 292, 83 |
| 3,144 | 307 | 9,776,691 | 0.309 | 24, 2, 9, 13, 10, 39, 258, 83 |
| 3,208 | 297 | 8,971,675 | 0.309 | 24, 2, 9, 13, 9, 41, 240, 83 |
| 3,272 | 283 | 8,921,097 | 0.309 | 24, 2, 9, 13, 8, 43, 220, 83 |
| 3,368 | 271 | 8,563,253 | 0.309 | 24, 2, 9, 13, 7, 46, 201, 83 |
| 3,496 | 257 | 9,747,237 | 0.309 | 24, 2, 9, 13, 6, 50, 182, 83 |
| 3,672 | 256 | 9,858,663 | 0.849 | 28, 2, 10, 11, 5, 56, 156, 77 |
| 3,688 | 245 | 8,696,763 | 0.309 | 24, 2, 9, 13, 5, 56, 162, 83 |
| 3,928 | 232 | 9,997,941 | 0.849 | 28, 2, 10, 11, 4, 64, 136, 77 |
| 3,944 | 227 | 9,878,497 | 0.309 | 24, 2, 9, 13, 4, 64, 139, 83 |

Reading: the 360-hash rung is first cleared at 2,984 bytes / 351 hashes
(`w=14`). The curve is the `w` dial on the single shape `(24,2,9,13)`
(plus two `(28,2,10,11)` points at the low-hash tail).

## The frontier at `q_s = 2^20` (1,048,576 queries)

| bytes | vh | signing | margin | parameters |
|---|---|---|---|---|
| 3,000 | 450 | 9,903,881 | 2.826 | 24, 2, 8, 16, 22, 29, 450, 95 |
| 3,032 | 430 | 9,922,683 | 2.826 | 24, 2, 8, 16, 20, 30, 421, 95 |
| 3,064 | 408 | 9,804,973 | 2.826 | 24, 2, 8, 16, 18, 31, 389, 95 |
| 3,096 | 384 | 9,470,293 | 2.826 | 24, 2, 8, 16, 16, 32, 354, 95 |
| 3,128 | 382 | 9,119,269 | 2.407 | 24, 2, 10, 13, 16, 32, 356, 95 |
| 3,160 | 366 | 9,568,267 | 2.826 | 24, 2, 8, 16, 14, 34, 325, 95 |
| 3,192 | 364 | 9,625,393 | 2.407 | 24, 2, 10, 13, 14, 34, 327, 95 |
| 3,224 | 342 | 9,830,027 | 2.826 | 24, 2, 8, 16, 12, 36, 291, 95 |
| 3,304 | 335 | 9,932,627 | 1.821 | 24, 2, 7, 18, 10, 39, 249, 95 |
| 3,320 | 320 | 9,843,181 | 2.826 | 24, 2, 8, 16, 10, 39, 257, 95 |
| 3,384 | 312 | 9,839,665 | 4.885 | 26, 2, 9, 14, 9, 41, 238, 92 |
| 3,400 | 311 | 8,774,849 | 2.826 | 24, 2, 8, 16, 9, 41, 239, 96 |
| 3,416 | 310 | 8,738,935 | 2.407 | 24, 2, 10, 13, 9, 41, 240, 95 |
| 3,448 | 298 | 9,343,075 | 4.885 | 26, 2, 9, 14, 8, 43, 218, 92 |
| 3,464 | 297 | 8,564,461 | 2.826 | 24, 2, 8, 16, 8, 43, 219, 96 |
| 3,480 | 296 | 8,688,357 | 2.407 | 24, 2, 10, 13, 8, 43, 220, 95 |
| 3,544 | 284 | 9,779,851 | 4.885 | 26, 2, 9, 14, 7, 46, 200, 92 |
| 3,656 | 275 | 9,919,695 | 1.821 | 24, 2, 7, 18, 6, 50, 178, 95 |
| 3,672 | 272 | 8,717,353 | 4.885 | 26, 2, 9, 14, 6, 50, 180, 92 |
| 3,688 | 271 | 8,672,235 | 2.826 | 24, 2, 8, 16, 6, 50, 181, 96 |
| 3,704 | 270 | 9,514,497 | 2.407 | 24, 2, 10, 13, 6, 50, 182, 95 |
| 3,816 | 265 | 9,997,005 | 2.650 | 28, 2, 10, 12, 5, 56, 156, 86 |
| 3,848 | 261 | 9,870,033 | 1.821 | 24, 2, 7, 18, 5, 56, 159, 95 |
| 3,864 | 258 | 9,036,419 | 4.885 | 26, 2, 9, 14, 5, 56, 161, 92 |
| 4,008 | 241 | 9,781,299 | 0.309 | 28, 2, 9, 13, 4, 64, 134, 83 |
| 4,120 | 240 | 9,112,597 | 4.885 | 26, 2, 9, 14, 4, 64, 138, 92 |

Reading: the 360-hash rung is first cleared at 3,224 bytes / 342 hashes
(`w=12`). The low-hash tail reaches 240 hashes at 4,120 bytes.

## Why this is not a recombination

The track rejects single points that merely recombine credited pieces
(pr-124's 3,208/431 point earned 0). This note submits no single point:
its claim is the *frontier itself* — a global, exhaustive statement over
a stated search space — plus the verification of the records and the
binding constraints. No prior submission states the frontier, the 360-rung
clearances, or the low-hash extremes; the individual frontier points are
the evidence for the global claim, not the claim. The note also records
the exact tradeoff mechanism (the `w` dial at fixed `(h,k,a)`), which no
prior submission states.

## Where the frontier binds

- At the low-byte end the *signing* cap binds: at every frontier point the
  target sum `swn` sits at the largest value the signing cap allows, so
  every frontier point sits at 85% or more of the 10,000,000 signing-hash
  cap (the gap is the granularity of the WOTS+C grinding cost, which jumps
  in discrete steps as `swn` rises). The byte record is set by the shape
  `(24,2,9,13)` / `(24,2,8,16)` whose security margin is only 0.309 /
  2.826 bits — the security predicate, not the caps, stops smaller
  `(h,k,a)` shapes.
- At the low-hash end the *verifier* structure binds: verifier hashes
  fall as `w` falls, but bytes rise as `l = ceil(128/log2 w)` rises, so
  the curve is the price of verifier cheapness in bytes.
- The security margin is thinnest (0.309 bits) on the `(24,2,9,13)`
  shape at `q_s = 2^16` — the same margin the credited record points
  carry. A reviewer using exact integer arithmetic should confirm the
  margin; this note's sums are floating-point log-space evaluations.

## Limitations

Everything here is a statement about the SPHINCS- study's published
predicate and cost model (`costs.sage` / `security.sage` /
`octopus_pmf.py`, as formalised in pr-109 and used by PR #134), not a
full cryptographic or QROM reduction. The security sums are numerical
(floating-point log-space, summed to `r = 60` with a negligible tail),
independently reproduced against the four known points to the integer
but not kernel-checked; only the PR #134 points are kernel-proved. The
`mmax` values follow the study's `compute_mmax` rule, as in both
credited PORS+FP submissions; this note does not explore free-`mmax`
optimisation (at the byte-record point the rule's `mmax` is already the
smallest feasible one under the signing cap). Gas figures are calibrated
arithmetic, not measured EVM execution. The search space is the stated
box (`h` 16..28, `k` 6..12, `a` 11..18, 30 radix values, `d | h`);
points outside it (e.g. `d >= 3` layers at larger `h`, or non-integer
radices) are not covered. The single-tree (`d = 1`) regime is separate
work (PR #133, PR #137's floor) and is not part of this frontier.
