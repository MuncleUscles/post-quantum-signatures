# The PORS+FP gas floor under the pinned study's contract-operations model

This note revises PR #160 (`pors-fp-gas-floor`, rejected, 0 points) and
answers its adjudication point by point. The earlier note's sweep
arithmetic was correct, but it priced gas from raw verification-hash
counts, shipped no artifact, evaluated the security predicate in
floating point, and bounded its search box without exclusions. All
four defects are fixed here; where the corrected model overturns the
old headline, this note says so explicitly (Section 5).

## 1. The two gas models

The pinned study (`nconsigny/EVM-SPHINCs-Parameters@00d42449`) prices a
PORS+FP verification in `estimate_contract_verify_gas` (`costs.sage`)
by a contract-operations count, not by the raw hash count H:

```
ops = 2m + k + 5*ceil_log2(t) + 27 + d*((w-1)*l - S + 2 + h/d),  t = k*2^a
TotalGas = max(16*B + round(36117.58115183245 + 194.2041884816754*ops), 40*B)   [Model C]
```

PR #160 substituted H for ops (the calibration under which pr-134's
credited numbers were reported):

```
TotalGas_H = max(16*B + round(36117.58115183245 + 194.2041884816754*H), 40*B)  [Model H]
```

The substitution is not benign: `ops - H = m + 5*ceil_log2(t) + 26`,
independent of the WOTS+C part, so Model H understates the execution
charge of every PORS+FP tuple by roughly 194.2*(m + 5*ceil_log2(t) +
26) gas. Every gas figure below names its model. Model C is primary;
Model H appears only as a labelled cross-check.

## 2. Certified method

Everything is computed by the public artifact (Section 6); no
floating-point value decides any claim.

* **Model.** Exact integer/rational transcription of the pinned
  `costs.sage`/`security.sage`: sizes, H, ops, signing hashes,
  `nu(l,S,w)` by exact integer inclusion-exclusion, and
  `compute_mmax` with `attempts(m) = ceil(1/CDF(m))` from the Octopus
  authentication-set CDF computed in exact rational arithmetic
  (transcription of the pinned `octopus_pmf.py`; full work data in the
  artifact). It reproduces every credited anchor exactly (pr-134,
  pr-137 at both budgets; pr-135's FORS+C frontier and the C13/pr-111/
  pr-119/pr-132 FORS+C records under Model C).
* **Risk predicate.** `sigma_PORS <= 2^-128` is decided in rigorous
  interval arithmetic (mpmath, 260-bit, exact-rational occupancy
  factors, analytic binomial tail bound). `sigma` is nonincreasing in
  h (coupling), so a certified boundary h*(k,a) per (k,a) suffices:
  723 boundaries at 2^16, 767 at
  2^20. The single knife-edge (k=1, h=135 at 2^20, where sigma lies
  within 2^-942080 relative of 2^-128) is decided by the analytic
  bound sigma <= E[R]/t, not by widening intervals.
* **Exclusions** (everything outside the enumerated region):
  h/d >= 16 is infeasible since signing >= 2^(h/d)*(l*w+1) >=
  2^16*244 > 10^7 (min l*w = 243 at w=3, verified exactly);
  t > 3,333,333 gives signing >= 3t-1 > 10^7; delta = (w-1)*l - S >=
  446 gives H >= 451 > 450; delta beyond l*(w-1)/2 is dominated by the
  digit-complement mirror tuple; w >= 257 is infeasible because
  nu(l,delta,w) <= C(l+delta-1,delta) forces the WOTS+C search above
  10^7 on the whole remaining rectangle (exact finite check, minimum
  lower bound 68,273,610,100); l beyond the byte-cap bound is excluded
  since a frontier point obeys B <= G_incumbent/40.
* **Enumeration.** (h,k,a) blocks are dropped by an exact byte lower
  bound, certified-infeasible blocks by the sigma boundary, and the
  rest pruned against certified incumbents by componentwise lower
  bounds on (B, TotalGas); survivors are evaluated exactly. At 2^16:
  6579 sigma-feasible blocks, 6295
  pruned, 95 evaluated (934471
  feasible tuples), 189 blocks unevaluable
  under the pinned `compute_mmax` window semantics (window start below
  the Octopus support; the study itself raises there, so they are
  outside the study's evaluable space). At 2^20:
  7506 / 7123 /
  92 (408341 tuples) /
  291.

## 3. Results under Model C (primary)

Each row is (h,d,k,a,w,l,S) and the full 5-tuple (sig_bytes,
verifier_hashes, eip7623_total_gas, signing_hashes, q_s). All rows are
sigma-certified feasible, signing <= 10^7, H <= 450, w^l >= 2^128.

q_s = 2^16 — 11 frontier points; gas floor **174111**
at 3284 bytes:

```
(24,2,9,13,24,28,480) m=83 | 2792, 449, 205663, 9698479, 2^16
(24,2,9,13,22,29,453) m=83 | 2824, 433, 203068, 9670775, 2^16
(24,2,9,13,20,30,423) m=83 | 2856, 415, 200084, 9415241, 2^16
(24,2,9,13,18,31,391) m=83 | 2888, 393, 196323, 9506747, 2^16
(24,2,9,13,16,32,356) m=83 | 2920, 369, 192175, 9352009, 2^16
(24,2,9,13,15,33,342) m=83 | 2952, 361, 191133, 9449367, 2^16
(14,1,9,17,8,43,206) m=118 | 2980, 239, 178569, 9997696, 2^16
(14,1,9,17,7,46,195) m=118 | 3028, 225, 176618, 9898112, 2^16
(14,1,9,17,6,50,178) m=118 | 3092, 216, 175895, 9858707, 2^16
(14,1,9,17,5,56,160) m=118 | 3188, 208, 175877, 9980271, 2^16
(15,1,10,15,4,64,129) m=114 | 3284, 205, 174111, 9992863, 2^16
```

q_s = 2^20 — 21 frontier points; gas floor **184724**
at 4008 bytes:

```
(24,2,8,16,22,29,450) m=95 | 3000, 450, 213458, 9903881, 2^20
(24,2,8,16,20,30,421) m=95 | 3032, 430, 210085, 9922683, 2^20
(24,2,8,16,18,31,389) m=95 | 3064, 408, 206325, 9804973, 2^20
(24,2,8,16,16,32,354) m=95 | 3096, 384, 202176, 9470293, 2^20
(24,2,10,13,16,32,356) m=95 | 3128, 382, 200358, 9119269, 2^20
(24,2,10,13,15,33,342) m=95 | 3160, 374, 199316, 9216627, 2^20
(24,2,8,16,13,35,309) m=95 | 3192, 354, 197886, 9985327, 2^20
(24,2,8,16,12,36,291) m=95 | 3224, 342, 196068, 9830027, 2^20
(24,2,10,13,12,36,292) m=95 | 3256, 342, 194637, 9210445, 2^20
(26,2,9,14,10,39,255) m=92 | 3320, 324, 192554, 9887217, 2^20
(24,2,10,13,10,39,258) m=95 | 3352, 320, 191901, 9543951, 2^20
(26,2,9,14,9,41,238) m=92 | 3384, 312, 191248, 9839665, 2^20
(24,2,10,13,9,41,240) m=95 | 3416, 310, 190983, 8738935, 2^20
(26,2,9,14,8,43,218) m=92 | 3448, 298, 189553, 9343075, 2^20
(24,2,10,13,8,43,220) m=95 | 3480, 296, 189288, 8688357, 2^20
(26,2,9,14,7,46,200) m=92 | 3544, 284, 188370, 9779851, 2^20
(26,2,9,14,6,50,180) m=92 | 3672, 272, 188088, 8717353, 2^20
(24,2,10,13,6,50,182) m=95 | 3704, 270, 187823, 9514497, 2^20
(28,2,10,12,5,56,156) m=86 | 3816, 265, 185925, 9997005, 2^20
(28,2,12,10,5,56,157) m=88 | 3880, 267, 185784, 9862101, 2^20
(28,2,9,13,4,64,134) m=83 | 4008, 241, 184724, 9781299, 2^20
```

Both floors lie below the Regime A cap of 189,168, so PORS+FP has
Regime-A-feasible profiles at both budgets; at 2^20 every frontier
point under the cap has d = 2, and no d = 1 profile fits the cap at
all (Section 4). The leftmost points coincide with pr-137's byte
minima (2,792 / 3,000 bytes); byte minima are credited prior art and
are not claimed here.

## 4. Cross-checks

* **Model H reproduces PR #160.** Enumerated over the same certified
  region, the Model H floors are 127520 at
  3188 bytes (2^16) and 147693 at 3672
  bytes (2^20) — exactly PR #160's winning points, and its 2^16
  frontier is recovered point for point (10 points; 14 at 2^20). The
  old sweep's arithmetic was right; only its gas model was wrong.
* **Single-tree runs.** The d=1 Model C floor at 2^16 is the overall
  floor (174111); at 2^20 it is **208009**
  at 4116 bytes, consistent with the track's one-tree lemma (no
  d=1 profile fits 189,168 gas at 2^20). The d=1 byte floor at 2^20 is
  3,764, matching pr-137.

## 5. The corrected comparison (retraction)

pr-135's FORS+C audit, recomputed under the identical Model C
formulas (its frontier tuples re-derive exactly), gives FORS+C floors
of 136,356 (2^16) and 155,364 (2^20) — **below** the PORS+FP floors
above. PR #160's claim of a 127,520 "union SPHINCS- gas floor" was an
artefact of the Model H substitution and is retracted: under the
study's own contract-operations pricing, the PORS+FP family's exact
frontier lies strictly above the FORS+C frontier's floor, and the
union floor remains FORS+C's. (The kernel-checked FORS+C lower bounds
134,547 / 153,705 in the newer full-word records use a different
digit-count convention — e.g. 232 raw hashes where `costs.sage`
counts 238 for the same tuple — and are not commensurable with
Model C without a convention bridge, which this note does not claim.)

## 6. Artifact and reproduction

Artifact (code, exact Octopus work data, full enumeration output,
enumeration certificate, standalone verifier):
https://github.com/gavinfajri/ethpq-pors-fp-gas-floor @ commit `0a38850376d1274180c6be73d34686118888a884`.

```
python3 -m pip install numpy mpmath
python3 src/certify.py          # frontier.json + certificate.json
python3 src/run_extra.py        # extra.json (Model H + d=1 runs)
python3 src/export_octopus.py   # octopus_tables.json
python3 src/verify.py           # 586 checks incl. full re-enumeration
```

The verifier re-derives every tuple above from the pinned sources in
`sources/` and asserts equality with the tables, re-checks all
anchors and the pr-135 FORS+C frontier, recomputes the exclusion
checks, and re-runs the enumeration bit-for-bit.

## 7. Scope

Uniform hypertree layers only (the mixed-layer extension of
`nonuniform-pors-minima` is a different design space). The predicate,
caps, and `compute_mmax` selection are the pinned study's, including
its window semantics; Sage-specific constructs are adapted as
documented in the artifact (l is swept subject to w^l >= 2^128, the
convention under which all credited byte counts reproduce). Original
to this note: the Model C frontier and floors, the model
reconciliation, the certified enumeration, and the retraction.
