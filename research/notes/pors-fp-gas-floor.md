# Research note: the SPHINCS- gas floor belongs to PORS+FP

Date: 2026-12-06. Track: `post-quantum-signatures` (config HEAD `0e5ab496`).
Question: pr-135's gas audit swept only the FORS+C family (with two
FORS+C-specific caps) and found the SPHINCS- EIP-7623 TotalGas floor there:
136,356 at $q_s = 2^{16}$ and 155,364 at $q_s = 2^{20}$. The other family in
the study, WOTS+C + PORS+FP (W+C_P+FP), was priced by pr-134 and pr-137 in
bytes and verifier hashes only — never in gas. What is the PORS+FP gas
floor, and does the union SPHINCS- gas floor move?

## Claim in one paragraph

Yes. Under the study's own published cost model, recomputed exactly over
the swept PORS+FP space below, the minimum TotalGas is **127,520** at
$q_s = 2^{16}$ — tuple $(h,d,k,a,w,l,S) = (14,1,9,17,5,56,160)$ with Sage
threshold $m = 118$: 5-tuple (sig_bytes 3,188, verifier_hashes 208,
eip7623_total_gas 127,520, signing_hashes 9,980,271, $q_s = 2^{16}$) — and
**147,693** at $q_s = 2^{20}$ — tuple $(26,2,9,14,6,50,180)$, $m = 92$:
(3,672, 272, 147,693, 8,717,353, $2^{20}$). Both beat pr-135's FORS+C
floors, so the union SPHINCS- gas floor drops by 8,836 gas at $2^{16}$ and
7,671 at $2^{20}$. The note also gives the full PORS+FP (bytes, gas) Pareto
frontiers at both signature counts, and its sweep independently reproduces
pr-137's PORS+FP byte floors (2,792 / 3,000 bytes) and $d=1$ byte minima
(2,980 / 3,764) as its own byte minima — a cross-check of the model, not
the headline.

## Model and conventions

Everything uses the EF SPHINCS- study's model (nconsigny/
EVM-SPHINCs-Parameters @ `00d42449`, `costs.sage` / `security.sage`),
reimplemented in Python 3 (standard library + numpy; Sage not run), with
the credited PORS+FP conventions of pr-134 / pr-137:

- Tuple $(h, d, k, a, w, l, S)$ with $d \mid h$, $n = 16$, $t = k \cdot 2^a$.
  The Octopus threshold $m$ is **not** a free parameter: it is the value
  selected by the pinned `compute_mmax` (smallest $m \in [(k-1)a - 22,
  (k-1)a - 3]$ whose PORS+FP expected total time is $< 1.11\times$ the
  FORS+C total time, else the window end). This is the convention pr-134
  states ("the pinned Sage functions select Octopus thresholds 83 and 95").
- $\text{sigBytes} = 32 + 16(k+m) + d(16l + 16h/d + 4)$.
- $\text{verifierHashes} \; H = 1 + (k+m) + d((w-1)l - S + 2) + h$ — the
  direct verification-hash count of `compute_verification_time`, which is
  the count pr-134 credits. Gas is priced from $(B, H)$ by the flagship
  formula $\text{TotalGas} = \max(16B + \text{round}(36117.58115183245 +
  194.2041884816754 \cdot H), 40B)$. One flag: `costs.sage`'s own
  `estimate_contract_verify_gas` uses a different ops proxy for PORS+FP
  ($2m + k + 5\lceil\log_2 t\rceil + 27$ in place of $k + m$); at pr-134's
  tuples that proxy gives 563 / 587 ops and gas 192,174 / 197,829, **not**
  the credited 154,499 / 160,228. The credited convention is the $(B,H)$
  pricing above; this note follows it throughout.
- $\nu(w, l, S)$: exact integer count of $l$-digit base-$w$ vectors with
  digit sum exactly $S$ (inclusion–exclusion, as `compute_nu`). There is
  **no** $\nu \ge 2^{112}$ condition on this family: that condition is
  FORS+C's `ValidParams`; pr-137's credited 2,792-byte witness has
  $\nu = 2^{107.72}$. By digit-complement symmetry only
  $\delta = l(w-1) - S$ matters, so the sweep enumerates
  $\delta \in [0, \lfloor l(w-1)/2 \rfloor]$.
- Signing hashes (`compute_signing_time`, W+C_P+FP):
  $d[2^{h/d}(lw+1) + (2^{h/d}-1)] + d\lceil w^l/\nu \rceil + (3t - 1) +
  2\lceil 2^{\text{log2work}(t,k,m)} \rceil$, with the Octopus work table
  of `octopus_pmf.py` (largest table entry $\le m$ off-grid, as
  `log2_exp_work_from_mmax`).
- Feasibility: $\sigma_{\text{PORS}}(q_s, h, k, a) \le 2^{-128}$ (the
  clipped hypergeometric form of `security.sage`: with
  $r \sim \text{Binomial}(q_s, 2^{-h})$, $\sum_r \Pr[r] \cdot
  \binom{\min(rk, t)}{k} / \binom{t}{k}$, evaluated by windowed logsumexp;
  every reported tuple re-checked with a high-precision evaluator),
  $H \le 450$, signing_hashes $\le 10^7$, $w^l \ge 2^{128}$.

Validation is exact against every credited PORS+FP anchor:

| Source | Tuple $(h,d,k,a,w,l,S)$, $m$ | Bytes | $H$ | TotalGas | Signing | $\log_2 \sigma$ |
|---|---|---|---|---|---|---|
| pr-134 | (24,2,9,13,16,32,356), 83 | 2,920 | 369 | 154,499 | 9,352,009 | −128.31 @ $2^{16}$ |
| pr-134 | (24,2,8,16,16,32,354), 95 | 3,096 | 384 | 160,228 | 9,470,293 | −130.83 @ $2^{20}$ |
| pr-137 | (24,2,9,13,24,28,480), 83 | 2,792 | 449 | 167,987 | 9,698,479 | −128.31 @ $2^{16}$ |
| pr-137 | (24,2,8,16,22,29,450), 95 | 3,000 | 450 | 171,509 | 9,903,881 | −130.83 @ $2^{20}$ |

The sweep's own byte minima come out at exactly pr-137's floors (2,792 /
3,000) and $d = 1$ minima (2,980 / 3,764), with the same witnesses at
$2^{16}$ and at $d = 1$ for $2^{20}$ ((14,1,13,16,12,36,281), $m = 170$:
(3,764, 315, 157,516, 9,967,629, $2^{20}$)).

## Results

Gas minima (5-tuples as in the claim paragraph). Two structural remarks.
First, the $2^{16}$ optimum sits exactly at the EIP-7623 kink:
$16 \cdot 3188 + \text{round}(36117.58 + 194.204 \cdot 208) = 127{,}520 =
40 \cdot 3188$ — execution gas and the calldata floor coincide. Second,
each frontier is two chains: from the byte floor, lowering $w$ at the
byte-optimal $(h, k, a)$ trades bytes for hashes slowly; then a different
$(h, k, a)$ family with much smaller $H$ takes over (at $2^{16}$ gas drops
153,457 → 130,212 between 2,952 and 2,980 bytes). The gas-optimal points
use small radix ($w = 5, 6$) and many digits — long chains are cheap in
verifier hashes per byte — and the $2^{16}$ optimum is a single tree
($d = 1$) whose signing count (9,980,271) nearly touches the $10^7$ cap:
the floor is signing-bound, not hash-bound.

Pareto frontier at $q_s = 2^{16}$ (tuple $(h,d,k,a)$, $(w,l,S)$, $m$;
then $B$, $H$, gas, signing):

| $(h,d,k,a)$ | $(w,l,S)$ | $m$ | $B$ | $H$ | Gas | Signing |
|---|---|---|---|---|---|---|
| (24,2,9,13) | (24,28,480) | 83 | 2,792 | 449 | 167,987 | 9,698,479 |
| (24,2,9,13) | (22,29,453) | 83 | 2,824 | 433 | 165,392 | 9,670,775 |
| (24,2,9,13) | (20,30,423) | 83 | 2,856 | 415 | 162,408 | 9,415,241 |
| (24,2,9,13) | (18,31,391) | 83 | 2,888 | 393 | 158,648 | 9,506,747 |
| (24,2,9,13) | (16,32,356) | 83 | 2,920 | 369 | 154,499 | 9,352,009 |
| (24,2,9,13) | (15,33,342) | 83 | 2,952 | 361 | 153,457 | 9,449,367 |
| (14,1,9,17) | (8,43,206) | 118 | 2,980 | 239 | 130,212 | 9,997,696 |
| (14,1,9,17) | (7,46,195) | 118 | 3,028 | 225 | 128,262 | 9,898,112 |
| (14,1,9,17) | (6,50,178) | 118 | 3,092 | 216 | 127,538 | 9,858,707 |
| (14,1,9,17) | (5,56,160) | 118 | 3,188 | 208 | 127,520 | 9,980,271 |

Pareto frontier at $q_s = 2^{20}$:

| $(h,d,k,a)$ | $(w,l,S)$ | $m$ | $B$ | $H$ | Gas | Signing |
|---|---|---|---|---|---|---|
| (24,2,8,16) | (22,29,450) | 95 | 3,000 | 450 | 171,509 | 9,903,881 |
| (24,2,8,16) | (20,30,421) | 95 | 3,032 | 430 | 168,137 | 9,922,683 |
| (24,2,8,16) | (18,31,389) | 95 | 3,064 | 408 | 164,377 | 9,804,973 |
| (24,2,8,16) | (16,32,354) | 95 | 3,096 | 384 | 160,228 | 9,470,293 |
| (24,2,8,16) | (15,33,340) | 95 | 3,128 | 376 | 159,186 | 9,430,709 |
| (24,2,8,16) | (14,34,325) | 95 | 3,160 | 366 | 157,756 | 9,568,267 |
| (24,2,8,16) | (13,35,309) | 95 | 3,192 | 354 | 155,938 | 9,985,327 |
| (24,2,8,16) | (12,36,291) | 95 | 3,224 | 342 | 154,119 | 9,830,027 |
| (24,2,8,16) | (11,38,278) | 95 | 3,288 | 336 | 153,978 | 9,852,403 |
| (24,2,8,16) | (10,39,257) | 95 | 3,320 | 320 | 151,383 | 9,843,181 |
| (26,2,9,14) | (9,41,238) | 92 | 3,384 | 312 | 150,853 | 9,839,665 |
| (26,2,9,14) | (8,43,218) | 92 | 3,448 | 298 | 149,158 | 9,343,075 |
| (26,2,9,14) | (7,46,200) | 92 | 3,544 | 284 | 147,976 | 9,779,851 |
| (26,2,9,14) | (6,50,180) | 92 | 3,672 | 272 | 147,693 | 8,717,353 |

## Method and scope

Swept box: $h \in [8, 48]$, $k \in [1, 40]$, $a \in [1, 26]$, all
$d \mid h$; $w \in [2, 64]$; $l \in [\lceil 128 / \log_2 w \rceil,
\lceil 128 / \log_2 w \rceil + 64]$; $\delta \in [0, \min(\lfloor
l(w-1)/2 \rfloor, 448)]$ ($\delta > 448$ violates $H \le 450$). Layer
height $h/d \ge 16$ is impossible under the signing cap alone (the Merkle
part is $\ge 2^{h/d} \cdot 244 > 10^7$, since $lw \ge 243$ when
$w^l \ge 2^{128}$), so restricting to $h/d \le 15$ loses nothing. The
sweep evaluates 201,666 WOTS+C cost profiles against 14,001
($2^{16}$) / 12,405 ($2^{20}$) security-feasible $(h, k, a)$ triples —
2,592,694 / 2,558,026 feasible tuples — with rigorous lower-bound pruning
($m \ge (k-1)a - 22$ and the cheapest admissible WOTS profile per
$(d, h/d)$) that only discards $(h, k, a)$ blocks already dominated in
both objectives; the $d = 1$ minima were computed in a separate unpruned
pass. All reported optima are interior to the box except in $l$, where
every headline tuple sits at the minimal digit count $l = \lceil 128 /
\log_2 w \rceil$.

## Limitations

This is an exact computation inside the study's published predicate and
calibrated gas model, not a Lean proof and not a cryptographic security
theorem. The numbers inherit the credited conventions, two of which are
load-bearing and stated above: $m$ is the Sage `compute_mmax` selection
(with a *free* $m$ the byte floor would fall below pr-137's 2,792, so the
convention is part of the result), and gas is priced from the
verification-hash count $H$ as pr-134 credits it, not from the
`costs.sage` contract-ops proxy, which disagrees with the credited gas at
the same tuples. Exactness is claimed over the swept box of the Method
section.
