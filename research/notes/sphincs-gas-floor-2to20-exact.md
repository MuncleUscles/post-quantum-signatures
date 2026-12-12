# Research note: the exact compressed-predicate EIP-7623 gas floor at q_s = 2^20

Date: 2026-12-07. Track: `post-quantum-signatures`.
Question: the track README's flagship names a calibrated EIP-7623 gas
target, and pr-135's float sweep proposed 155,364 gas at q_s = 2^20 for
the compressed (k-1)-tree x 2^-z FORS+C predicate — but with a log-space
approximation and an unpublished script, so the floor was not certified.
What is the exact floor, and is pr-135's candidate the true minimum?

## Claim in one paragraph

Yes. Under the study's own published cost model, recomputed with exact
integer/rational arithmetic and validated against the credited anchors,
the compressed-predicate EIP-7623 gas floor at q_s = 2^20 is **155,364
gas**, attained at (h,d,k,a,z,w,l,T) = (24,2,7,18,18,6,50,174): 3,848
bytes, 297 verifier hashes, signing 7,994,811. The minimum size is
**3,272 bytes** at (24,2,7,18,18,16,32,335), gas 172,948. The full
(bytes, gas) Pareto frontier has 11 points, all in one family
(h,d,k,a,z) = (24,2,7,18,18) with w falling 16 -> 6. No feasible tuple
beats 155,364: the exact sweep over the whole Regime A box plus
outside-box exclusion lemmas finds zero. This certifies pr-135's
float-sweep candidate and closes the 2^20 compressed gas floor — the
2^16 floor (134,547, pr-156) is already closed and is not claimed here.

## Model and validation

Everything is computed with the EF SPHINCS- study's own model
(nconsigny/EVM-SPHINCs-Parameters @ `00d42449`, `costs.sage` and
`security.sage`), reimplemented in Python 3 (standard library only; Sage
was not run), using the track's credited definitions (pr-109):

- Tuple (n,h,d,k,a,z,w,l,T,q_s), SPHINCS- = WOTS+C + FORS+C, n = 16,
  general z >= a (pr-135 fixed z = a; the 2^16 winner pr-142 uses
  z = 20 > a = 17, so general z is required).
- sigBytes = 32 + 16(k-1)(a+1) + d((l + h/d)*16 + 4), d | h.
- verifierHashes H = 2 + ((k-1) + (k-1)a + 1) + d((w-1)l - T + 2) + h
  (track/ops convention: this equals `costs.sage`'s `ops` in
  `estimate_contract_verify_gas` and reproduces C13's H = 450;
  `compute_verification_time` counts one message hash fewer, so
  H_sage = H - 1 — pr-285 reports 299 where its gas uses 300).
- nu(w,l,T): exact integer count of l-digit base-w vectors with digit
  sum exactly T (inclusion-exclusion, as `costs.sage` `compute_nu`).
  Capacity: nu >= 2^112.
- ConditionalSec128 (compressed): S = sum_r C(q_s,r)(2^-h)^r
  (1-2^-h)^(q_s-r) * 2^-z * (1-(1-2^-a)^r)^(k-1) <= 2^-128.
  Decided by exact rational arithmetic only (see below); S depends on z
  only through the factor 2^-z.
- Envelopes (Regime A): H <= 450; signing_hashes <= 10^7 (`costs.sage`
  `compute_signing_time` for W+C_F+C, generalised to z >= a:
  d*[2^(h/d)(lw+1) + (2^(h/d)-1)] + d*ceil(w^l/nu) + (k-1)(3*2^a-1)+1
  + 2^(z+1)); w^l/nu <= 2^18; 2^a <= 2^18 (a <= 18). There is NO
  separate 2^z <= 2^18 envelope: z = 20 is accepted in credited pr-142 /
  pr-156 / pr-311 records; z is bounded by the signing cap (z <= 22).
- Gas (README flagship): TotalGas = max(16B + round(36117.58 +
  194.204*H), 40B), `round` exact round-half-even on Fractions.

Validation against credited anchors is exact (B/H/gas/signing):

| Point | Tuple (h,d,k,a,z,w,l,T) | B | H | Gas | Signing |
|---|---|---|---|---|---|
| C13 | (24,2,8,16,16,8,43,151) | 3,704 | 450 | 182,773 | 4,341,828 |
| pr-111 | (20,2,8,16,16,16,32,335) | 3,288 | 436 | 173,399 | 2,678,260 |
| pr-119 | (26,2,7,17,17,24,34,660) | 3,272 | 385 | 163,238 | 32,302,947,228,447 |
| pr-132 | (13,1,10,16,16,16,32,335) | 3,204 | 316 | 148,750 | 6,170,357 |
| pr-142 | (13,1,9,17,20,6,50,181) | 3,348 | 231 | 134,547 | 9,813,885 |
| pr-285 plain | (24,2,8,16,16,7,46,201) | 3,800 | 300 | 155,179 | 9,202,786 |

pr-119's costs.sage signing (32,302,947,228,447) is far above the 10^7
cap, so under the costs.sage convention it is not a Regime A witness at
all (its B/H/security are unaffected; the README lists its signing as
"-"). pr-111's published signing 2,164,736 does not reproduce under
costs.sage (2,678,260; difference 513,524) — cap verdict unaffected.

## Exact security decision (the fix over pr-135)

pr-135 evaluated S in log2 space (a controlled approximation). Here S is
decided by exact integer/rational arithmetic, two independent tools:

- **(A) Stirling-moment upper bound** (exact Fraction): g(r) =
  (1-(1-2^-a)^r)^(k-1) <= (r*2^-a)^(k-1) (Bernoulli), so
  S*2^128 <= U := 2^(128-z-a(k-1)) * E[R^(k-1)], R ~ Bin(q_s, 2^-h),
  with E[R^m] = sum_j S2(m,j)*(q_s)_j*2^(-hj) exactly. U <= 1
  certifies PASS; it overestimates S by under 0.1% on the deciding mass.
- **(B) j-sum interval evaluation** (exact integer intervals):
  expanding (1-(1-2^-a)^r)^(k-1) and summing the binomial in r gives
  V = S*2^128*2^z = 2^128 * sum_j (-1)^j C(k-1,j)(1-2^-h*u_j)^q_s,
  u_j = 1-(1-2^-a)^j; each factor is evaluated by 20 repeated squarings
  at scale 2^512 (rigorous floor/ceil, relative error ~2^-492). The
  alternating j-sum cancels ~2^106 at the boundary; total absolute error
  <= 2^-333, negligible against the decision threshold 2^22. (B) agrees
  with an exact-Fraction window evaluator on all 20 cross-check cases,
  including h = 12 (mean 256), where a direct expansion of
  (1-2^-h)^q_s suffers catastrophic cancellation (raw terms reach 2^364
  while p_0 ~ 2^-369). A fixed-point r-window evaluator was also built
  and then superseded: g(r) can be ~2^-240, below any fixed scale.

Spot checks at q_s = 2^20 (exact S*2^128 intervals): C13 PASS, U = 0.388;
(24,7,18,18) PASS, U = 0.826; same at z = 20 PASS, U = 0.207;
pr-111 FAIL [876.821, 876.821]; pr-132 FAIL, lo = 2.789e9;
pr-142 FAIL, lo = 3.303e8. Of the credited points only C13 still passes
at 2^20.

## Sweep and box justification

For each (w,l), T is the largest value with nu >= 2^112 and w^l/nu <=
2^18; that T also minimises gas (H decreases in T, B does not depend on
T). The (w,l) table has 8,426 entries (w in [2,256],
l in [l_min(w), l_max(w)]), with l_max from a corrected crude gas bound
(Lemma L0: B >= 16l+260, H >= 19+s, s >= max(s_min(l), exact-integer
Hoeffding lower bound); full-range scan to l = 450). The sweep covers
h in [12,90], d | h, 1 <= d <= 6, h/d <= 15 (66 (h,d) pairs), k in
[2,111], a in [1,18], z in [a,22]: 556,116 cells, 17,245 survive the
per-cell F_max prune, 2,816,710 (k,a) evaluations, **0 feasible tuples
with gas < 155,364**, 0 UNDECIDED. The security table has 43,687
(h,k,a) combos (Stirling 19,157 / j-sum 24,530 / certified-infeasible
23,257 / UNDECIDED 0), built in 390.2 s; the sweep itself took 1.9 s.

Outside the box, every direction is excluded exactly: h/d <= 15
(signing >= 2^(h/d)*l*w, l*w >= 243, 2^16*243 > 10^7); d <= 6 (min
crude gas 229,865 at d = 7 > 155,364); w >= 257 (binomial lemma
nu(T) <= C(s+l-1,l-1) with s = (w-1)l-T forces s >= s_req(l), minimum
1,033 at l = 16, hence H > 450 for l in [16,429]; l >= 430 excluded by
the gas bound); k <= 111 covers F = (k-1)(a+1) <= 220, and any k > 111
has F >= 220, hence gas >= 34,474 + 36,117 + 450*220 = 169,591 >
155,364. a <= 18 is definitional (Regime A envelope 2^a <= 2^18).

## Result: floor, minimum size, frontier

Gas floor G* = 155,364, attainer (24,2,7,18,18,6,50,174):
(B,H,gas,signing,q_s) = (3848, 297, 155364, 7994811, 1048576);
nu = 5815967528628702081167602716149750 >= 2^112,
ceil(6^50/nu) = 138977 <= 2^18, security PASS with exact S*2^128 <=
549163656000357298473143100472819697/664613997892457936451903530140172288
= 0.8262896323908275. Gas is 155,364 under both the truncated README
constants and the full-precision costs.sage constants, and the attainer
has z = 18, so the floor is the same under the conservative z <= 18
reading. Minimum size N* = 3,272 B at (24,2,7,18,18,16,32,335):
(3272, 435, 172948, 9571829, 1048576); a separate sweep (291,251 cells,
53,922,575 evaluations, 25.2 s) proves no feasible tuple has B < 3,272.

Pareto frontier (B, gas) — all 11 points independently re-verified with
the direct model functions (B, H, gas, signing, nu, ceil ratio all MATCH):

| B | gas | H | (h,d,k,a,z,w,l,T) | signing |
|---|---|---|---|---|
| 3,272 | 172,948 | 435 | (24,2,7,18,18,16,32,335) | 9,571,829 |
| 3,304 | 169,965 | 417 | (24,2,7,18,18,15,33,326) | 9,549,435 |
| 3,336 | 167,758 | 403 | (24,2,7,18,18,14,34,313) | 9,476,179 |
| 3,368 | 165,939 | 391 | (24,2,7,18,18,13,35,297) | 9,304,731 |
| 3,400 | 164,121 | 379 | (24,2,7,18,18,12,36,279) | 9,070,383 |
| 3,464 | 162,814 | 367 | (24,2,7,18,18,11,38,269) | 9,148,905 |
| 3,496 | 160,608 | 353 | (24,2,7,18,18,10,39,247) | 8,773,077 |
| 3,560 | 158,524 | 337 | (24,2,7,18,18,9,41,232) | 8,787,655 |
| 3,624 | 157,606 | 327 | (24,2,7,18,18,8,43,210) | 8,311,633 |
| 3,720 | 156,423 | 313 | (24,2,7,18,18,7,46,192) | 8,125,325 |
| 3,848 | 155,364 | 297 | (24,2,7,18,18,6,50,174) | 7,994,811 |

All 11 share (h,d,k,a,z) = (24,2,7,18,18) — the whole frontier is one
family, w falling 16 -> 6. The 9 interior points are exactly pr-135's
float frontier values, now certified by exact arithmetic. (Frontier
sweep: 21,109 cells, 3,793,401 evaluations, 754 feasible points, 312
distinct (B, gas) pairs.) Full-precision gas differs only at
(3464, 162814) -> 162,815 (H = 367).

## Precision flags (new vs pr-135)

1. pr-111's published signing 2,164,736 does not reproduce under
   costs.sage (2,678,260; difference 513,524). Cap verdict unaffected.
2. The README flagship gas formula (truncated constants) and costs.sage
   (full precision) differ by 1 gas at many H (e.g. 29, 78, 127, 176,
   220, 225, 230, ...); exact-half `round()` cases occur iff
   H = 230 (mod 250). The floor value is invariant; one frontier point
   differs by 1 gas (above).
3. pr-119's grinding figure 261,119 does not reproduce (pr-135's flag,
   confirmed): exact w^l/nu = 16,151,465,602,450 for (24,34,660), and
   its costs.sage signing is 32,302,947,228,447, above the cap.
4. Two errors in this work's first table build, both fixed before the
   final sweep: the crude gas bound assumed F >= 9 (B >= 16l+372) although
   the sweep allows F >= 2, and l_max was scanned upward, stopping at the
   first crossing although the bound is non-monotone in l (it dips at
   l ~ 22-34 for large w). The corrected bound (B >= 16l+260, H >= 19+s,
   full-range scan) grew the table from 5,165 to 8,426 entries. The
   floor result is unchanged, but the first sweep's coverage was not
   airtight; the final sweep uses the corrected table.
5. The draft claim s_min(21)+2 > 450 is FALSE (s_min(21) = 393). The
   w >= 257 exclusion does not use it; it uses the binomial bound above.

## Prior art and limitations

pr-135 (MERGED note) is the float-sweep predecessor: its 2^20 candidate
155,364 and frontier values are confirmed here exactly; its 2^16
candidate 136,356 is SUPERSEDED by pr-156 (2^16 floor closed at
134,547, witness pr-142) and is not claimed. pr-285 (OPEN, plain k-tree
predicate, 155,179) is a different predicate and is untouched. pr-311
(OPEN) gives FORS+C-only verifier-hash minima (198 at 2^16, 218 at
2^20), a different quantity. pr-284 (w = 2^b byte floor), pr-294
(PORS+FP replay) and pr-314 (query ceiling) are not duplicated.

This is a computation inside the study's own predicate and calibrated
cost model, not a Lean proof and not a cryptographic security theorem.
ConditionalSec128 is a combinatorial predicate, and the gas figures are
the study's calibrated ASM arithmetic, not EVM execution traces.
Signing counts follow the costs.sage model, which differs from the
credited Lean-model signing figures (C13: 4,341,828 here vs 3,940,352
credited); the cap is checked under costs.sage only, which is the larger
of the two wherever both are known. Reproduction: `python3 verify.py
anchors` (all PASS), `python3 excl.py 155364` (all PASS),
`python3 sweep.py sweep` and `python3 sweep.py minb`.
