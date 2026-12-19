# Research note: the H vs H+1 EIP-7623 gas-charge split in the credited SPHINCS- records

_Research note, 2026-12-08. An attribution/consistency audit of the EIP-7623 gas figures
quoted by this track's credited records, its README, and the published pr-135 sweep note.
Every number below is recomputed from the records' own quoted 5-tuples by exact integer
arithmetic (Python `round` on the calibrated real coefficient). This note proves no new
mathematical bound and re-runs no Lean checker; it reports a convention mismatch that
materially affects how the published gas figures must be cited._

## 1. The question

The track's flagship objective is the exact minimum `EIP-7623` verification gas `G*`,
evaluated with the study's calibrated formula

```
TotalGas(B, X) = max(16 * B + round(36117.58 + 194.204 * X), 40 * B),
```

where `B` is signature bytes and `X` is an integer "verifier-hash charge". The formula
is unambiguous except for one thing the sources do not state uniformly: **is `X` the
raw verifier-hash count `H`, or the study's FORS+C operation charge `H + 1`?**

This note shows that the track currently quotes gas numbers under **both** conventions
at once, that the two differ by ~195 gas on every compute-gas-dominated point, and that
consequences follow for comparing headline numbers.

## 2. What each source actually uses

I recovered the convention from each source's own statement and checked it against its
quoted numbers with exact arithmetic.

- **Credited gas-floor records** (`fors-gas-floor-q16` / `-q20`, `pinned-fors-gas-floor-q16`
  / `-q20`, `plain-fors-gas-floor-q20`) state the gas function **explicitly** as
  `max(40*B, 16*B + round(36117.58 + 194.204*(H+1)))`, calling `H+1` "the study's H+1
  FORS+C operation charge". Their attesting 5-tuples are consistent with this.

- **The track README** quotes `TotalGas =
  max(16*B + round(36117.58 + 194.204 * H), 40*B)` with `H` = verifier hashes, and quotes
  `C13 = 3,704 B / 450 hashes / 182,773 gas`.

- **pr-135** (`sphincs-gas-floor-audit.md`) writes `ops = verifierHashes` ("ops is
  identically verifierHashes under these definitions"), hence uses `X = H`, and quotes
  `136,356` gas at `(3,364 B, 239 hashes)` as its `q_s = 2^16` gas minimum.

Exact recomputation (`gasH` uses `X=H`; `gasH1` uses `X=H+1`):

| Quoted point | B | H | quoted gas | `gasH` | `gasH1` | convention in source |
|---|---:|---:|---:|---:|---:|---|
| C13 (README, pr-135) | 3704 | 450 | 182,773 | **182,773** | 182,968 | H |
| pr-132 (README, pr-135) | 3204 | 316 | 148,750 | **148,750** | 148,944 | H |
| pr-119 (pr-135) | 3272 | 385 | 163,238 | **163,238** | 163,432 | H |
| pr-111 (pr-135) | 3288 | 436 | 173,399 | **173,399** | 173,593 | H |
| pr-135 gas-min `q_s=2^16` | 3364 | 239 | 136,356 | **136,356** | 136,551 | H |
| pr-135 size-min `q_s=2^16` | 3092 | 417 | 166,573 | **166,573** | 166,767 | H |
| FORS+C cmp `z>=a`, `2^16` (PR 142/156) | 3348 | 230 | 134,547 | 134,352 | **134,547** | H+1 |
| FORS+C cmp `z>=a`, `2^20` (PR 142/157) | 3720 | 298 | 153,705 | 153,510 | **153,705** | H+1 |
| FORS+C pinned `z=a`, `2^16` (PR 142/166) | 3364 | 232 | 135,191 | 134,997 | **135,191** | H+1 |
| FORS+C pinned `z=a`, `2^20` (PR 142/162) | 3848 | 286 | 153,920 | **153,920** | **153,920** | H+1 (both: calldata floor) |
| plain `k`-tree, `2^20` (pr-176) | 3800 | 299 | 155,179 | 154,985 | **155,179** | H+1 |

Every quoted number reproduces **exactly** under the convention attributed to its
source. The mismatch is real, not a transcription error.

## 3. Why this matters

1. **The two conventions differ by exactly 195 gas on compute-gas-dominated points.**
   `round(36117.58 + 194.204*(H+1)) - round(36117.58 + 194.204*H)` evaluates to `195`
   at every hash count in the table (the calldata floor `40*B` masks it only when
   `40*B` dominates, e.g. the pinned `2^20` row above).

2. **A `H+1`-convention gas floor cannot be compared with a `H`-convention headline.**
   pr-135 states a `2^16` gas minimum of `136,356` and contrasts it with credited points
   (`pr-132` `148,750`, `C13` `182,773`, ...), concluding none is gas-optimal. In the
   credited records' own `H+1` convention that same sweep witness is `136,551`, and the
   credited floors it is compared against are `H`-convention figures. The ordering is
   unchanged here (the gap is much larger than 195), but the *absolute numbers* in the
   comparison are not like-for-like.

3. **Citing a single "gas floor" number without its charge convention is ambiguous by
   ~195 gas.** This is the gas analogue of the predicate-attribution problem documented
   in `fors-predicate-attribution-audit.md` (which found the predicate choice alone costs
   `+132`/`+32` bytes): here the hash-charge choice alone costs `+195` gas on
   compute-dominated points.

## 4. A like-for-like restatement

Reducing all quoted points to a single convention (report both; the `H+1` column is the
one the credited gas-floor records prove against):

| Point | gas under `X=H` | gas under `X=H+1` (credited convention) |
|---|---:|---:|
| pr-135 gas-min `2^16` (3364, 239) | 136,356 | 136,551 |
| pr-135 size-min `2^16` (3092, 417) | 166,573 | 166,767 |
| FORS+C cmp `z>=a` `2^16` floor (3348, 230) | 134,352 | 134,547 |
| FORS+C cmp `z>=a` `2^20` floor (3720, 298) | 153,510 | 153,705 |
| FORS+C pinned `z=a` `2^16` (3364, 232) | 134,997 | 135,191 |
| C13 (3704, 450) | 182,773 | 182,968 |

A reader comparing the pr-135 gas minimum (`136,356`, `H`) with the credited FORS+C
compressed floor (`134,547`, `H+1`) is comparing a `H`-number to a `H+1`-number. Under a
single convention the two are `136,551` vs `134,547` (`H+1`) or `136,356` vs `134,352`
(`H`) — the qualitative conclusion (credited floor is lower) holds either way, but only
the like-for-like pair is citable.

## 5. What this note does not claim

- It does **not** claim any credited gas floor is wrong. Every floor reproduces exactly
  under its own stated convention; the credited `H+1` records are internally consistent.
- It does **not** claim which convention is "correct" as a matter of EVM metering. The
  `H+1` charge is the study's calibrated FORS+C operation count per the credited records;
  the README's `H` form is the published flagship formula. This note only reports that
  the track uses both and that they differ by a fixed, computable amount.
- It does **not** prove a new lower bound, upper bound, or tightness result.
- The ~195 gas delta is computed from the calibrated real coefficients
  `36117.58`/`194.204` with Python `round` (banker's rounding on exact ties), matching
  the sources' own use of `round`.

## Reproduction

The entire audit is integer/real arithmetic on 5-tuples quoted verbatim in the cited
records. For each `(B, H)` compute:

```python
def gasH(B, H):  return max(16*B + round(36117.58 + 194.204*H),     40*B)
def gasH1(B, H): return max(16*B + round(36117.58 + 194.204*(H+1)), 40*B)
```

and compare `gasH`/`gasH1` against the quoted gas. Sources: the track README
(`post-quantum-signatures`), `research/submissions/{fors-gas-floor-q16,fors-gas-floor-q20,
pinned-fors-gas-floor-q16,pinned-fors-gas-floor-q20,plain-fors-gas-floor-q20}.json`,
`research/notes/sphincs-gas-floor-audit.md` (pr-135), and
`research/notes/fors-predicate-attribution-audit.md`. No unpublished data is used.
