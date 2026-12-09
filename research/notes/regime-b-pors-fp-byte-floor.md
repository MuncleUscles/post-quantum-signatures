# Exact PORS+FP byte floor N\* under Regime B (signer ≤ 10M, no verifier cap)

**Claim.** Under the `costs.sage` PORS+FP hypergeometric predicate, at
128-bit security, with the track's Regime B envelopes (signer hashes
≤ 10,000,000, **no verifier-hash cap**, `l = ceil(128 / log2 w)`,
`w^l ≥ 2^128`, digest `n = 16`), the exact minimum signature byte
length over all integer radices `w ≥ 2`, all hypertree depths `d ≥ 1`
with `d | h`, all `k ≥ 2`, `a ≥ 1`, and all target sums `S_wn` is

- **N\* = 2,536 B at q_s = 2^16**, and
- **N\* = 2,732 B at q_s = 2^20**.

This closes the Regime B PORS+FP byte floor: the witnesses below attain
N\*, and no parameter tuple goes below it. Regime B is a distinct named
regime from Regime A (the credited `pow2-pors-fp-byte-floor.md` note,
2,920 / 3,096 B under the ≤ 450 verifier cap, power-of-two radices
only): different envelopes, different witnesses, different minimum.
Combined with the merged FORS+C Regime B floors (compressed 2,712 B at
q_s = 2^16 and 2,924 B at q_s = 2^20, `pr-384` / `pr-406`), the Regime B
union floor over FORS+C ∪ PORS+FP is also 2,536 / 2,732 B, attained by
the same PORS+FP witnesses.

## Model and predicate

Variant `W+C_P+FP` (PORS+FP). Security predicate (exact-rational
hypergeometric, `costs.sage`): with `t = k·2^a`,

  σ = Σ_{r=1}^{q_s} C(q_s,r)·2^(−h·r)·(1−2^(−h))^(q_s−r)
        · C(min(r·k,t),k)/C(t,k) ≤ 2^(−128).

Signature bytes (PORS+FP; the Octopus auth set replaces the
`(k−1)`-tree FORS part):

  B = 32 + 16·(k + mmax) + d·((l + h/d)·16 + 4),

where `mmax` is the Octopus auth-set cap from the pinned gas model:
starting at `m0 = (k−1)·a − 22`, `mmax` is the smallest value in
`[m0, m0+19]` whose PORS+FP total signing gas is < 1.11× the FORS+C
total (EVM Keccak gas, `30 + 6·ceil(n/32)` per hash). Verifier hashes
`H = 1 + (k + mmax) + d·((w−1)·l − S_wn + 2) + h`; signer hashes =
hypertree (`d·h_merkle + d·ceil(w^l/ν)`) + PORS fixed
(`2t + (2^sh − 1) + extra`) + `2·attempts`, where `attempts` is the
expected Octopus grinding work `1/P(M ≤ mmax)` and `M` is the auth-set
size of `k` random leaves in a `t`-leaf left-filled tree. Gas is the
EIP-7623 total `max(16·B + round(36117.58 + 194.204·H), 40·B)`.

Scope (per the track's honesty rule): this is exact optimality of the
stated predicate and cost model inside the track's extended model, not
a full cryptographic or QROM reduction.

## Witnesses (attaining N\*)

Both witnesses are the open `pr-145` tuples, re-verified here exactly
(independent pure-Python reimplementation of the public model; all five
numbers reproduce exactly):

| q_s | (h,d,k,a,w,S_wn,mmax) | B | H | gas | signer | σ |
|---|---|---|---|---|---|---|
| 2^16 | (18,2,9,15,566,5809,101) | 2,536 | 4,335 | 961,682 | 9,846,229 | 2^(−130.19) |
| 2^20 | (27,3,10,12,371,4161,86) | 2,732 | 4,297 | 951,612 | 9,990,836 | 2^(−128.41) |

So σ is below 2^(−128) (margins 2.19 bits at q_s=2^16, 0.41 bits at
2^20); signer ≤ 10,000,000 holds; there is no verifier cap to check
(the witnesses use 4,335 / 4,297 verifier hashes — far above the
Regime A cap of 450, which is exactly why the Regime B floor sits
below the Regime A floor). `mmax` is minimal in `[m0, m0+19]`: at
q_s=2^16 (`m0=98`) the gas ratio is 1.110016 at m=100 and 1.063454 at
m=101; at q_s=2^20 (`m0=86`) the ratio is already 1.031312 at m=86, so
`mmax = m0`. Octopus attempts: 248,666 (q_s=2^16) and 131,946
(q_s=2^20); `w^l/ν` is 173,969.97 (q_s=2^16) and 351,051.73
(q_s=2^20). Both witnesses use exactly `w = w_min(l)` (566 at `l=14`,
371 at `l=15`). (Attribution: the attaining tuples are `pr-145`'s;
this note's contribution is the matching lower bound, i.e. exactness.)

## Lower bound (no tuple goes below N\*)

**Step 1 — a universal bytes lower bound.** Since the gas-model loop
only ever increases `mmax` from `m0`, every tuple satisfies

  B ≥ 16h + 16·d·l + 4d + 16·(k + (k−1)·a − 22) + 32.   (∗)

**Step 2 — the sub-N\* region is a finite box.** Any tuple with
B < N\* must satisfy (∗) < N\*, which confines `(k−1)·a ≤ 176`
(q_s=2^16) / `≤ 188` (q_s=2^20), `k ≤ 89` / `≤ 95`, `h ≤ 174` /
`≤ 186`, and bounds `d·l`. Concretely the search box is: 770 `(k,a)`
pairs (q_s=2^16) / 834 (q_s=2^20), `h` from 1 up to the bound implied
by (∗), `d | h`, `l` from 1 up to the bound implied by (∗), all
`w ≥ 2` and all `S_wn` — the last two are covered by the Step 3
relaxation, uniformly in `w` and `S`, so no separate large-radix step
is needed (unlike Regime A, there is no verifier cap forcing a
deficit bound).

**Step 3 — exhaustive search of the box.** For each `q_s`, the search
(i) enumerates the `(k,a)` box; (ii) applies the security filter
(§ below); (iii) for every survivor `(h,k,a,d,l)` evaluates a
**c-relaxation**: `w` is collapsed to `w_min(l)` (the smallest radix
with that `l`), and `S_wn` is collapsed to the integer
`c = ceil(w^l/ν(S_wn))`, minimised over `c ≥ 1` with the exact
per-`m` gas-ratio thresholds (the `mmax` loop's ratio test solved
exactly for `c`, giving threshold intervals that partition
`c ≥ 0`). The relaxation is sound: for the true tuple's `mmax`
`m\*`, the relaxation's smallest feasible `c` at `m\*` has signer
`≤` the true signer — the gas/hash weights cancel exactly (raising
`w` by `Δw` raises the Merkle gas by `d·2^(h/d)·42·l·Δw`, which
lowers the `c`-threshold by exactly `2^(h/d)·l·Δw`, absorbed by the
signer-base increase of `d·2^(h/d)·l·Δw`) — so `m\*` is feasible in
the relaxation, the relaxed minimum `m` is `≤ m\*`, and the relaxed
`B` is `≤` the true `B`. A tuple is therefore excluded only if its
signer base already exceeds 10,000,000, or no `(m, c ≥ 1)` keeps the
signer under the cap, or its relaxed minimum `B` is `≥ N\*`. Tuples
with `(k−1)·a < 22` (`m0 < 0`, outside `compute_mmax`'s domain) are
handled by the same relaxation with the search starting at `m = 0`
(a conservative extension: the true model defines no `mmax` there,
so excluding them under the extension excludes them under the model).
Counts: at q_s=2^16, 770 `(k,a)` pairs → 27,296 secure `(h,k,a)` →
1,134,511 `(h,k,a,d,l)` evaluated → **none** below 2,536 B (excluded:
1,134,496 by signer base > 10,000,000; 5 by no feasible `(m,c)`; 10
with relaxed minimum `B ≥ 2,536`, including the witness geometry at
exactly 2,536). At q_s=2^20: 834 → 33,370 → 1,563,435 →
**none** below 2,732 B (excluded: 1,563,424 by signer base; 2 by no
feasible `(m,c)`; 9 with relaxed minimum `B ≥ 2,732`). The
`(k−1)·a < 22` tuples number 77,685 (q_s=2^16) / 115,081 (q_s=2^20)
and are all excluded. The search is deterministic and reproducible
(pure-Python reimplementation; scripts `pors_model.py`,
`search_regime_b2.py`, `verify_search.py`, `resolve_borderline.py`).

**Security filter.** σ is classified by a float log-sum-exp over the
exact peak of the security sum (hypergeometric factor from exact
integer `math.comb`, so no `lgamma` cancellation at large `t`), with
a 0.05-bit guard band: anything within 0.05 bits of 128 falls back to
the exact 60-digit Decimal recurrence. The binary search over
`h ≥ 21` uses that σ decreases in `h` (Binom(`q_s`, 2^(−h)) shifts
down as `h` grows; the hypergeometric factor is non-decreasing in
`r`). Validation: the float verdict agrees with Decimal on 300
random in-box samples (0 disagreements; float bits inside Decimal's
rigorous `[bits_lo, bits]` interval); 28 Decimal fallbacks per `q_s`,
all resolved; 4 borderline `q_s=2^20`, `h ≤ 2` cases (where
Decimal's `r ≤ 200000` loop cap is hit) resolved by an independent
Decimal peak-walk — all four insecure; security monotonicity in `h`
verified on 40 random `(k,a)` × 8 `h` values (0 violations); the
`(k,a)` box counts re-derived independently (770 / 834).

**Step 4 — the union floor.** The FORS+C half is cited, not
re-proved: merged `pr-384` (uniform layers) and `pr-406`
(mixed layers) prove Regime B FORS+C IsLeast minima of 2,712 B at
q_s=2^16 and 2,924 B at q_s=2^20 (compressed; plain 2,776 / 2,972 —
the mixed-layer minima of `pr-406`, tighter at q_s=2^20 than
`pr-384`'s uniform 2,952 / 3,004), with no verifier cap and signer
≤ 10,000,000. Since 2,712 > 2,536 and 2,924 > 2,732, the Regime B
union floor over FORS+C ∪ PORS+FP is **2,536 B at q_s=2^16 and
2,732 B at q_s=2^20**, attained by the PORS+FP witnesses above. (Open `pr-145`
states the same union floor via a Lean companion; this note supplies
the PORS+FP half as an independent exact-rational search, and cites
the merged Lean theorems for the FORS+C half.)

**Conclusion.** Steps 2–4 cover every `w ≥ 2`, every `d ≥ 1`, every
`k ≥ 2`, `a ≥ 1`, and every `S_wn`. No feasible PORS+FP tuple has
B < N\*, and the witnesses above attain N\*. Therefore N\* = 2,536 B
at q_s = 2^16 and N\* = 2,732 B at q_s = 2^20, exactly, under Regime
B; and the Regime B union floor is the same pair.

## 5-tuple summary (mandatory reporting)

- q_s = 2^16: (2,536, 4,335, 961,682, 9,846,229, 2^16), predicate
  `costs.sage` PORS+FP hypergeometric.
- q_s = 2^20: (2,732, 4,297, 951,612, 9,990,836, 2^20), same predicate.

Baseline for comparison: upstream C7 `(h=24,d=2,a=16,k=8,w=8,l=43,
swn=151)` is 3,704 B / 450 hashes / 182,773 gas. The Regime A
PORS+FP floor is 2,920 / 3,096 B (credited `pr-204` note, power-of-two
radices, ≤ 450 verifier hashes); the Regime B floor sits below it
because Regime B drops the verifier cap and the witnesses spend
4,335 / 4,297 verifier hashes. The `d ≥ 3` capped PORS+FP floor
2,792 / 3,000 B (merged `pr-387`, ≤ 450 cap) is consistent: the
q_s=2^20 witness has `d=3` but `H=4,297 > 450`.
