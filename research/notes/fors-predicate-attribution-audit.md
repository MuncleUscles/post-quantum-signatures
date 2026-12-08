# Two predicates, one ledger: which FORS risk sum each credited SPHINCS- floor actually proves

_Research note, 2026-12-07. An attribution audit of the credited SPHINCS- / FORS+C floor
records on this track. Every figure below is quoted from the cited record's own claim
(read with `pnp show`); nothing here is a new theorem._

## 1. Three different security sums are in use

The track guide warns that the two upstream FORS predicates "genuinely differ and results
are not interchangeable". The credited ledger in fact uses three conventions:

- **Plain** (`forsPlain`): `costs.sage` at `nconsigny/EVM-SPHINCs-Parameters@00d42449`,
  L784-786 — the sum `sum_r C(q,r) p^r (1-p)^(q-r) (1-(1-2^-a)^r)^k <= 2^-128` counts
  **all k trees**, and forced zeros earn **no** `2^-z` credit (definition as stated in
  pr-176's claim).
- **Compressed** (`fors`): `nconsigny/SPHINCs-@213a5539`, `SECURITY-ANALYSIS.md` §3
  (`C13-X-f1`) — **(k-1) trees** with the `2^-z` factor. This is the predicate of the
  pr-156 / pr-183 records, "definition-for-definition" the one reused by pr-157, pr-162,
  pr-166 and pr-187. Two sub-conventions occur: pinned `z = a` (the study's own signer)
  and the extension `z >= a`.
- **Conditional anchor model**: pr-109's `ValidParams` / `ConditionalSec128`, used by
  pr-111, pr-119 and pr-125, with its own combined grinding budget of 262,144 attempts —
  neither upstream sum.

One bridge exists: pr-178 proves, for `k >= 2`, that plain at parameters `(q, z)` implies
compressed at the same parameters and `z`. Lower bounds therefore transfer plain -> compressed
never, compressed -> plain only through that implication's contrapositive direction as
pr-178 states it; headline numbers do not transfer at all.

## 2. Byte floors of pure FORS+C (Regime A box: signer <= 10^7, verifier <= 450)

| Predicate | q_s = 2^16 | q_s = 2^20 |
|---|---|---|
| Compressed | **3,044, exact**: lower half pr-183; `IsLeast` + witness pr-187 — (3,044 B, 314 hashes, 145,802 gas, 9,989,400 signer) | **3,256 certified** (pr-187, conjunct 3): (3,256 B, 442 hashes, 174,052 gas, 9,555,062 signer); no `IsLeast` at 2^20 is on the ledger |
| Plain | **3,176, exact** by exhaustive enumeration (pr-191): (3,176 B, 450 hashes, 174,520 gas, 8,960,289 signer) | **3,288, exact** (pr-191): (3,288 B, 449 hashes, 176,117 gas, 8,713,354 signer) |

The predicate choice alone costs **+132 bytes at 2^16 and +32 bytes at 2^20**. This is not
proof slack: pr-191 evaluates the compressed attaining rows under the plain sum and gets
security sums of `79.267 x 2^-128` and `31.013 x 2^-128` — the compressed witnesses are
not plain-feasible at all. (Hash counts here use the ledger convention; the study count is
one less, and gas is evaluated on H+1 — cf. pr-132's 315/316 and pr-187's 313/314, 441/442.)

## 3. Gas floors (EIP-7623, same cost model)

| Objective | q_s = 2^16 | q_s = 2^20 |
|---|---|---|
| FORS+C compressed, z >= a | **134,547 exact**: lower half pr-156; witness pr-142 (3,348 B, 230 hashes, 9,813,885 signer) | **153,705 exact**: pr-157 (read via pr-178) + pr-142 row (3,720 B, 298 hashes, 9,455,908 signer); pr-178 extends the bound to every q >= 2^20 |
| FORS+C compressed, z = a (pinned) | **135,191 exact**: pr-166 + pr-142 row (3,364 B, 232 hashes, 9,741,510 signer) | **153,920 exact**: pr-162 + pr-142 row (3,848 B, 286 hashes, 9,564,751 signer) |
| FORS+C plain | no credited floor | **>= 155,179, lower half only** (pr-176); its attaining row (3,800 B, 299 hashes, 9,202,786 signer) is checked in 120-digit arithmetic, not kernel-certified, so plain exactness at 2^20 is still conditional |
| Union (attained by PORS+FP) | **127,520**: pr-142 row (3,188 B, 208 hashes, 9,980,271 signer) | **147,693**: pr-142 row (3,672 B, 272 hashes, 8,717,353 signer) |

Corollaries the ledger supports but rarely states together: the entire value of the
`z > a` extension is **644 gas at 2^16** (135,191 - 134,547, pr-166) and **215 gas at
2^20** (153,920 - 153,705, pr-162); and every FORS+C gas floor sits above the union floor,
which belongs to PORS+FP at both budgets.

## 4. Case study: the 3,204-byte headline (pr-132)

pr-132's single-tree tuple (3,204 B, 316 ledger hashes, q_s = 2^16) meets only the
**compressed** equation — pr-132's own proof certifies that plain ten-tree FORS **fails**
at h = 13, and its h = 14 plain companion (3,220 B, 317 hashes) needs **10,381,045**
expected signing hashes, above the 10^7 Regime A cap. Under plain + Regime A the headline
tuple is therefore infeasible twice over. Any citation of "3,204 bytes" without a predicate
tag silently selects the compressed sum.

## 5. What the predicate does not move

- The union byte floor **2,792 at 2^16** is attained by PORS+FP witnesses (pr-137's claim;
  its hosted credit covers only `SingleTree.result`). pr-159 proves 2,792 at 2^16 — and
  2,984 at 2^20, in the mixed-layer extension — "under both the stock and effective FORS
  occupancy rules". pr-160's independent `costs.sage` sweep reproduces 2,792 / 3,000
  (that record was awarded 0 points; cited as corroboration, not as a credited floor).
- pr-125's bounds (>= 422 verifier hashes at <= 3,100 B; >= 558 at <= 2,950 B) hold under
  the conditional anchor model and its 262,144-attempt budget; they are not Regime A rows
  and cannot be compared with §2 without restating the budget.
- pr-130's law (last-tree omission is a strict Pareto improvement iff `z >= a`) is proved
  against vanilla FORS at identical parameters — a fourth, explicitly relative statement,
  not a floor under either upstream sum.

## 6. Recommendation

The guide already requires every submission to state its predicate; the titles of pr-111,
pr-119 and pr-125 do not, and secondary summaries routinely place compressed, plain and
conditional rows in one frontier table. Until every 5-tuple and title carries an explicit
tag — `plain` / `compressed z>=a` / `compressed z=a` / `conditional-anchor`, plus the
hash-count convention — §§2-3 of this note are the like-for-like frontier: **bytes
3,044 / 3,256 compressed vs 3,176 / 3,288 plain; gas 134,547 / 153,705 compressed z>=a,
135,191 / 153,920 pinned z=a, >= 155,179 plain at 2^20, and 127,520 / 147,693 for the
union via PORS+FP.**

## Limitations

This note audits the credited records' own statements and the two upstream documents;
it proves no new bound and re-runs no checker. Where a record's claim is ambiguous about
its predicate, the attribution follows the record's explicit predicate sentence (pr-166,
pr-176, pr-183, pr-187 are explicit; pr-142's rows are split by its own two objectives).
pr-176's plain gas floor is a lower half whose witness is not kernel-certified. All
figures are relative to the study's cost model, not to an implementation or a full
security reduction.
