# Research note: exact-arithmetic certification of pr-135's SPHINCS- gas and size floors

Date: 2026-12-06. Track: `post-quantum-signatures`.
Subject: pr-135 (merged, PASdeco), "The EIP-7623 gas floor of SPHINCS-".

## Predicate and box (stated explicitly)

Everything here is under the **compressed `(k - 1)`-tree x `2^-z` FORS+C
predicate** of `nconsigny/SPHINCs-@213a5539`, `SECURITY-ANALYSIS.md` §3
`C13-X-f1` — not the plain `k`-tree predicate of `costs.sage` L784-786.
`z = a` is pinned, as in every credited tuple. The box is pr-135's:
`h` in [12,40], `d | h`, `d <= 6`, `k` in [2,16], `a` in [8,24],
`w` in [3,64] U {256}, `l` in [`ceil(128/log2 w)`, +18], `T` = largest
value with `nu >= 2^112` and `w^l/nu <= 2^18`. Envelopes:
ConditionalSec128, verifier hashes `<= 450`, signing hashes `<= 10^7`,
`w^l/nu <= 2^18` and `2^a <= 2^18` separately. This is a theorem about
that predicate and box, not a security reduction and not the universal
floor (see §5).

## Method: exact integer and rational arithmetic (reproducible)

pr-135 used Python floats with an unpublished sweep script. This note
re-derives the sweep with no floats in any security or cost claim:

- `nu(w,l,T)`: exact integer count of `l`-digit base-`w` vectors with
  digit sum exactly `T`, by inclusion-exclusion (Python big integers),
  as `costs.sage` `compute_nu`.
- `sigBytes = 32 + 16(k-1)(a+1) + d((l + h/d)*16 + 4)` and
  `verifierHashes = 3 + (k-1)(a+1) + d((w-1)l - T + 2) + h`: exact
  integers. `ops` is identically `verifierHashes`, so
  `TotalGas = max(16*B + round(36117.58 + 194.204*H), 40*B)`.
- Gas constants as exact rationals: the full-precision
  `costs.sage` fit `INTERCEPT = 36117.58115183245` and
  `PER_OP = 194.2041884816754` (not the README's rounded
  `36117.58` / `194.204`). Both give identical integers on every point
  checked here.
- ConditionalSec128: `log2 S` in log2 space with exact integer
  binomials and 60-digit logs; the omitted tail is below `2^-680`
  relative to the peak. `S` is the compressed-predicate sum
  (see pr-135's note for the formula).
- `signing_hashes = d*hm + d*ceil(w^l/nu) + (k-1)(3*2^a - 1) + 1
  + 2^(a+1)`, `hm = 2^(h/d)(l*w+1) + (2^(h/d)-1)`, using the tuple's
  `l` (track ceil convention, not `costs.sage`'s floor `compute_wots_l`).
- Re-sweep: the same ranges, `T_max` rule and envelopes as pr-135,
  exact integers for `nu`/`B`/`H`/gas/signing, log-space security
  (boundary points re-checked exactly). Scripts: `verify_pr135.py`,
  `sweep_pr135.py` (Python 3.12, numpy, mpmath; no Sage).

## Verification: every pr-135 figure reproduces exactly

Anchors (all exact; `log2 S` shown at `2^16` / `2^20`):

| Point | Tuple (h,d,k,a,w,l,T) | B | H | Gas | Signing | log2 S |
|---|---|---|---|---|---|---|
| C13 | (24,2,8,16,8,43,151) | 3704 | 450 | 182773 | 4341828* | -135.68 / -129.37 |
| pr-111 | (20,2,8,16,16,32,335) | 3288 | 436 | 173399 | — | -129.37 / -118.22 |
| pr-119 | (26,2,7,17,24,34,660) | 3272 | 385 | 163238 | — | -128.96 / -124.41 |
| pr-132 | (13,1,10,16,16,32,335) | 3204 | 316 | 148750 | 6170357 | -128.69 / -96.62 |

\* C13 signing is the `costs.sage` figure (4,341,828), not the track
Lean model's 3,940,352. pr-119's `nu` log2 is 112.012 (at the capacity
edge) with `w^l/nu = 1.6e13`, confirming pr-135's precision flag.

Targets (all exact):

| Target | Tuple (h,d,k,a,w,l,T) | B | H | Gas | Signing | log2 S |
|---|---|---|---|---|---|---|
| q16 gas floor | (14,1,9,17,6,50,174) | 3364 | 239 | 136356 | 8494809 | -131.40 |
| q16 size floor | (13,1,10,16,36,25,629) | 3092 | 417 | 166573 | 9437785 | -128.69 |
| q20 gas floor | (24,2,7,18,6,50,174) | 3848 | 297 | 155364 | 7994811 | -128.28 |
| q20 size floor | (24,2,7,18,16,32,335) | 3272 | 435 | 172948 | 9571829 | -128.28 |

## Correction: the 3,092-byte point has 417 verifier hashes, not 436

`H = 3 + 9*17 + ((36-1)*25 - 629 + 2) + 13 = 417`, computed exactly.
Four tuples attain `B = 3092` at `q_s = 2^16` (all `(13,1,10,16,*,25,*)`):
`w=35` (`T=603`, `H=418`), `w=36` (`T=629`, `H=417`), `w=37` (`T=653`,
`H=418`), `w=38` (`T=671`, `H=425`). pr-135's `w=36` tuple has the
lowest hash count (417) and the lowest gas (166,573) among them. The
436 figure is pr-111's hash count, misattributed to this point in the
track guide. The 417 figure is therefore certified, not merely asserted.

## Lower-bound argument

Re-sweep (same box): **117,109 feasible tuples at `2^16` and 71,189 at
`2^20` — identical counts to pr-135**, which independently confirms the
sweep reproduces pr-135's. The gas minima are unique at both counts
(next best: 136,807 at `2^16`; 156,265 at `2^20`), and the size minima
are unique (next: 3,108 at `2^16`; 3,304 at `2^20`). No feasible tuple
in this box beats 136,356 gas / 3,092 bytes at `2^16`, or 155,364 gas /
3,272 bytes at `2^20`. That exhaustiveness over the stated box is the
lower-bound argument for pr-135's candidates.

## Relation to the universal floor (formal bounds)

The kernel-checked lower bounds live in the wider track box
(`w^l >= 2^128`, `nu > 0`, `z >= a`): pr-156 proves no gas below
134,547 at `2^16`; pr-166 proves no gas below 135,191 at `2^16` with
`z = a` pinned; pr-157 proves 153,705 at `2^20`; pr-162 proves 153,920
at `2^20` with `z = a` pinned; pr-183/pr-187 prove the size floor is
3,044 bytes at `2^16`. Those bounds also bound pr-135's box from
below (it is a subset), so the exact floors inside pr-135's box are
pinned to intervals: gas at `2^16` in **[135,191, 136,356]**; gas at
`2^20` in **[153,920, 155,364]**; size at `2^16` in **[3,044, 3,092]**.

Why the gap: the attaining witnesses for the universal bounds sit
outside pr-135's box. PR 142's `2^16` record uses `T = 180` at
`(w,l) = (6,50)`, where `nu` has log2 108.85, below the `2^112`
capacity floor (pr-135's `T_max` there is 174, log2 112.16). pr-187's
3,044-byte witness uses `z = 20 > a = 17` and `nu` log2 111.99, also
below `2^112`. So pr-135's minima are correct in its box, and the
universal floor is lower because the wider box admits those points.
Closing the remaining gap in pr-135's box is a formal task, not
attempted here.

## What is original vs pr-135

From pr-135: the sweep ranges, `T_max` rule, envelopes, candidate
tuples, Pareto structure, and the pr-119 precision flag (confirmed).
Original here: exact integer/rational arithmetic replacing floats
with an unpublished script; the corrected 417-hash count with the
proof it is minimal among the 3,092-byte tuples; the reproducible
method and scripts; the lower-bound argument (exhaustive re-sweep
plus the floor intervals against the formal bounds); and the explicit
box/predicate scoping that explains the 135,191 vs 136,356 gap.

## Sources

pr-135 (PR #135, merged, PASdeco, `sphincs-gas-floor-audit.md` +
`.json`); `nconsigny/SPHINCs-@213a5539` `SECURITY-ANALYSIS.md` §3;
`nconsigny/EVM-SPHINCs-Parameters@00d42449` `costs.sage`,
`security.sage`; pr-111, pr-119, pr-132, C13 (anchors); pr-142
(witnesses); pr-156, pr-166, pr-157, pr-162, pr-183, pr-187 (formal
lower bounds); track README / AGENTS.md (box and predicate statement).

## Limitations

A computation inside the study's predicate and calibrated cost model,
not a Lean proof and not a cryptographic security theorem. The gas
figures are the study's calibrated arithmetic (ASM fit), not EVM
execution traces. The sweep is bounded to pr-135's ranges; points
outside them (`d > 6`, `l` more than 18 above the minimum, `w = 2`)
are not covered. The lower bound inside the box is exhaustive over
the stated ranges, not a universal theorem. The exact floor inside
pr-135's box remains an interval (see §5), not a closed value.
Signing counts follow the `costs.sage` model, which differs from the
credited Lean-model signing figures where noted.
