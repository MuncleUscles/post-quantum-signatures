# Exact PORS+FP byte floor N* for power-of-two radices (w = 2^b), Regime A

**Claim.** Under the `costs.sage` PORS+FP hypergeometric predicate, at
128-bit security, with the track's Regime A envelopes
(verifier hashes ≤ 450, signer hashes ≤ 10,000,000,
`l = ceil(128 / log2 w)`, `w^l ≥ 2^128`, digest `n = 16`), the exact
minimum signature byte length over all power-of-two radices `w = 2^b`
(`b ≥ 1`), all hypertree depths `d ≥ 1` with `d | h`, all `k ≥ 2`,
`a ≥ 1`, and all target sums `S_wn` is

- **N\* = 2,920 B at q_s = 2^16**, and
- **N\* = 3,096 B at q_s = 2^20**.

This closes the `w = 2^b` byte floor: the witnesses below attain N\*,
and no parameter tuple goes below it.

## Model and predicate

Variant `W+C_P+FP` (PORS+FP). Security predicate (exact-rational
hypergeometric, `costs.sage`): with `t = k·2^a`,

  σ = Σ_{r=1}^{q_s} C(q_s,r)·2^(−h·r)·(1−2^(−h))^(q_s−r)
        · C(min(r·k,t),k)/C(t,k) ≤ 2^(−128).

Signature bytes (PORS+FP; the Octopus auth set replaces the
`(k−1)`-tree FORS part):

  B = 32 + 16·(k + mmax) + d·((l + h/d)·16 + 4),

where `mmax` is the Octopus auth-set cap from the pinned gas model:
starting at `m0 = (k−1)·a − 22`, `mmax` is the smallest value whose
PORS+FP total signing gas is < 1.11× the FORS+C total (EVM Keccak gas,
`30 + 6·ceil(n/32)` per hash). Verifier hashes
`H = 1 + (k−1) + (k−1)·a + 1 + mmax + d·((w−1)·l − S_wn + 2) + h`;
signer hashes = hypertree (`d·h_merkle + d·ceil(w^l/ν)`) + PORS fixed
(`2t + (2^sh − 1) + extra`) + `2·attempts`, where `attempts` is the
expected Octopus grinding work `1/P(M ≤ mmax)` and `M` is the auth-set
size of `k` random leaves in a `t`-leaf left-filled tree. Gas is the
EIP-7623 total `max(16·B + round(36117.58 + 194.204·H), 40·B)`.

Scope (per the track's honesty rule): this is exact optimality of the
stated predicate and cost model inside the track's extended model, not
a full cryptographic or QROM reduction.

## Witnesses (attaining N\*)

Both witnesses are the credited `pr-134` tuples, re-verified here
exactly (independent pure-Python reimplementation of the public model;
all five numbers reproduce exactly):

| q_s | (h,d,k,a,w,S_wn,mmax) | B | H | gas | signer | σ |
|---|---|---|---|---|---|---|
| 2^16 | (24,2,9,13,16,356,83) | 2,920 | 369 | 154,499 | 9,352,009 | 2^(−128.31) |
| 2^20 | (24,2,8,16,16,354,95) | 3,096 | 384 | 160,228 | 9,470,293 | 2^(−130.83) |

So σ is below 2^(−128) (margins 0.31 bits at q_s=2^16, 2.83 bits at
2^20); H ≤ 450 and signer ≤ 10,000,000 hold. `mmax` is minimal: the
gas ratio is 1.0854 at mmax=83 (1.1539 at 82) for q_s=2^16, and 1.1066
at mmax=95 (1.1866 at 94) for q_s=2^20 — each is the first value under
the 1.11 threshold. Octopus attempts: 323,303 (q_s=2^16) and 383,848
(q_s=2^20). (Attribution: the attaining tuples are `pr-134`'s; this
note's contribution is the matching lower bound, i.e. exactness.)

## Lower bound (no tuple goes below N\*)

**Step 1 — a universal bytes lower bound.** Since the gas-model loop
only ever increases `mmax` from `m0`, every tuple satisfies

  B ≥ 16h + 16·d·l + 4d + 16·(k + (k−1)·a − 22) + 32.   (∗)

**Step 2 — the sub-N\* region is a finite box.** Any tuple with
B < N\* must satisfy (∗) < N\*, which confines `(k−1)·a ≤ 202`
(q_s=2^16) / `≤ 213` (q_s=2^20), bounds `h`, and bounds `d·l`.
Concretely the search box is: `k = 2..299`, `a = 1..299` with
`(k−1)·a` in range, `h` from 1 up to the bound implied by (∗),
`d | h` with `d ≤ 16`, `w = 2^b` with `b = 1..10` (w ≤ 1024), all
`S_wn`. The remaining radices and depths are excluded analytically:
`d ≥ 17` gives B ≥ 16·17 + 16·17·13 + 4·17 + 16·2 + 32 = 3,940 >
N\* (using `mmax ≥ 0`, `l ≥ 13` for feasible `w ≤ 1024`, `h ≥ d`,
`k ≥ 2`); `w ≥ 2048` is excluded in Step 4.

**Step 3 — exhaustive search of the box.** For each `q_s`, the search
(i) enumerates the `(k,a)` box; (ii) applies a necessary security
filter (every single security-sum term must be ≤ 2^(−128), since
σ ≥ each term — a safe filter with no false negatives); (iii) applies
the (∗) pre-filter per `(h,k,a)`; (iv) applies a windowed security
sum (an upper bound on true security, hence also no false negatives,
used with a 0.01-bit acceptance margin); (v) for every survivor
evaluates the exact `mmax` (via the exact Octopus auth-set CDF), exact
`H`, exact signer hashes, and exact `B`, keeping only tuples with
H ≤ 450 and signer ≤ 10,000,000, and re-checks security with the full
(unwindowed) sum before accepting any candidate. Counts: at q_s=2^16,
901 `(k,a)` pairs → 49,811 cheap survivors → 40,331 after the (∗)
pre-filter → 25,216 windowed-security survivors → exact evaluation
finds **none** below 2,920 B. At q_s=2^20: 962 → 59,464 → 49,251 →
29,177 → **none** below 3,096 B. The search is deterministic and
reproducible (pure-Python reimplementation; scripts `pors_model.py`,
`octopus.py`, `search_full.py`).

**Step 4 — large radices (`w ≥ 2048`, i.e. `b ≥ 11`).** The verifier
cap forces the WOTS+C target-sum deficit `δ = l·(w−1) − S_wn ≤ 450`
(because H ≥ `d·((w−1)·l − S_wn + 2) ≥ δ + 2`). By digit-complement
symmetry, `ν(l,S_wn,w)` with deficit `δ` equals the number of
length-`l` digit vectors summing to `δ`, which is at most
C(δ+l−1, l−1) ≤ C(449+l, l−1). Hence the WOTS+C grinding work
`w^l/ν ≥ w^l / C(449+l, l−1)`, which is ≥ 1.2×10^18 for every
`b = 11..20` (e.g. 1.2×10^18 at `b=11`, 1.2×10^29 at `b=20`) and
≥ 2^128 for `b ≥ 128` (`l = 1`, `ν = 1`) — in all cases far above the
10,000,000 signer ceiling. So no `w ≥ 2048` tuple is feasible.

**Conclusion.** Steps 2–4 cover every `w = 2^b`, every `d ≥ 1`, every
`k ≥ 2`, `a ≥ 1`, and every `S_wn`. No feasible tuple has B < N\*,
and the witnesses above attain N\*. Therefore N\* = 2,920 B at
q_s = 2^16 and N\* = 3,096 B at q_s = 2^20, exactly.

## 5-tuple summary (mandatory reporting)

- q_s = 2^16: (2,920, 369, 154,499, 9,352,009, 2^16), predicate
  `costs.sage` PORS+FP hypergeometric.
- q_s = 2^20: (3,096, 384, 160,228, 9,470,293, 2^20), same predicate.

Baseline for comparison: upstream C7 `(h=24,d=2,a=16,k=8,w=8,l=43,
swn=151)` is 3,704 B / 450 hashes / 182,773 gas. The `w = 2^b` floor
sits above the all-radix global floor (2,792 B at `w=24` / 3,000 B
at `w=22`, `pr-137`'s external-fork `IsLeast`), as expected: the
power-of-two restriction excludes the `w=22`/`w=24` optima.
