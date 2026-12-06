# Exact Signing-Latency Tails and Sub-10M Deadline Reversals Across the Credited `SPHINCS-` `FORS+C` Frontier

**Track:** `post-quantum-signatures` (`SPHINCS-` `FORS+C` + `WOTS+C` signer-work vs. size/gas tradeoffs, non-formal `research-note`)
**Audited credited frontier (`research@3bfef62`):** Upstream `C7` baseline (`3,704 B`), `PR #111` (`3,288 B`), `PR #132` (`3,204 B`), `PR #142` (`153,705` uniform gas floor at `q_s = 2^20`), `PR #187` (`3,044 B` exact `q_s = 2^16` byte floor & `3,256 B` `q_s = 2^20` witness), `PR #197` (`3,224 B` mixed-layer witness), and `PR #201` (`153,060` and `152,725` mixed-layer gas champions at `q_s = 2^20`).

## 1. Executive Summary

The `post-quantum-signatures` ledger certifies all `SPHINCS-` `FORS+C` size and gas floors under an **expected** signing-work ceiling of `10,000,000` Keccak hashes (`2.0 s` at `costs.sage:67`'s `5,000,000` Keccaks/s). While `split-height-hard-signer-budget` analyzed two `2,984 B` `PORS+FP` profiles, the nine credited `FORS+C` frontier champions (including the newly merged uniform and mixed-layer byte/gas records `PR #187`, `PR #197`, and `PR #201`) have never been audited under exact discrete grinding tails or `q_s`-lifetime worst-case deadlines.

Deriving closed-form, numerically stable discrete survival formulas for `S = Det + 2*G_0 + sum_{i=1}^d G_i` (`d in {1, 2}`, verified to `< 10^-45` against brute-force discrete convolution and evaluated at 60-digit precision) establishes four concrete results:

1. **Sharp `z <= 16` vs. `z >= 19` overrun phase transition.** The three `z in {15, 16}` profiles (`C7`, `PR #111`, `PR #132`) satisfy `P(S > 10^7) <= 8.73e-14` (`std <= 143.8k` hashes) and keep even their `1 - 1/q_s` lifetime worst-case signature strictly below `10M` (`2.58M-7.51M` hashes). By contrast, **every** newly certified `z in {19, 20}` frontier optimum (`PR #187` q16/q20, `PR #142`, `PR #197`, `PR #201`) violates the `10M`-hash cap on **`32.59%-38.49%` of all signatures**, with `p99` at `15.71M-19.90M` (`3.14-3.98 s`) and `1 - 1/q_s` lifetime worst-case latency reaching **`28.27M-40.75M` hashes (`5.65-8.15 s`, `> 4x` the 2.0 s cap)**.
2. **Sub-10M Pareto reversal A (`PR #197` 3,224 B mixed strictly dominates `PR #187` 3,256 B uniform).** Although `PR #187` (`9,555,062` mean) is `420,036` hashes faster in expectation than `PR #197` (`9,975,098` mean), `PR #197` allocates `7.36M` deterministic tree hashes and only `2.61M` random grinding (`std = 2.13M`), whereas `PR #187` allocates `3.84M` deterministic and `5.71M` heavy-tailed grinding (`std = 3.31M`). Consequently, for **every hard budget `T >= 9,954,972`** (45,028 hashes *below* `10M`), `PR #197` has strictly lower overrun probability, beating `PR #187` by `2.33M` hashes at `p99` (`17.57M` vs. `19.90M`) and `3.76M` hashes at `1 - 2^-20` (`36.98M` vs. `40.75M`), while also being `32 B` smaller and `901` gas cheaper.
3. **Sub-10M reversal B (`PR #197` 3,224 B vs. `PR #201` 153,060 / 152,725 mixed gas).** Despite being `266k` hashes slower in expectation than both `PR #201` mixed-layer gas champions (`9.71M` mean, `std = 2.98M-3.06M`), `PR #197` overtakes `PR #201 (153,060)` at `T >= 9,782,396` and `PR #201 (152,725)` at `T >= 9,757,084`, beating `PR #201 (152,725)` by `1.76M` hashes at `p99` and `2.44M` at `1 - 2^-20`.
4. **Hidden latency cost of mixed-layer gas shaving (`PR #142` vs. `PR #201`) and `q_s = 2^16` byte shaving (`PR #132` vs. `PR #187`).** Shaving `980` gas (`0.64%`, `153,705 -> 152,725`) raises `z` from `19` to `20`, inflating `std` by `+52.7%` (`2.00M -> 3.06M`), `p99` by `+3.62M` (`+23.1%`), and `1 - 2^-20` lifetime latency by `+11.16M` (`+39.5%`, `+2.23 s`). At `q_s = 2^16`, shaving `160 B` / `2,948` gas (`PR #132` `3,204 B` -> `PR #187` `3,044 B`) inflates `P(> 10M)` from `8.73e-14` to `36.713%` and lifetime worst-case latency `4.15x` (`7.51M -> 31.16M`).

## 2. Exact Discrete Survival Model & Convolution Verification

Under the pinned `fors` / `forsM` signer cost model (`PR #183`, `PR #187`, `PR #197`, `PR #201`), signing one message executes:
- Deterministic tree/FORS build hashes: `Det = sum_{i=1}^d (2^{u_i}(l_i w_i + 2) - 1) + (k - 1)(3 * 2^a - 1) + 1`.
- Independent geometric `FORS+C` grinding `G_0 ~ Geom(p_0)` on `{1, 2, ...}` with `p_0 = 2^{-z}` at `2` hashes per attempt (`2 * G_0`, matching the `2 * 2^z` term in `forsM`).
- Independent geometric `WOTS+C` grinding `G_i ~ Geom(p_i)` on `{1, 2, ...}` for each hypertree layer `i = 1..d`, with exact full-word acceptance rate `p_i = nu(w_i, l_i, S_i) / w_i^{l_i}`, where `nu(w, l, S) = [x^S](1 + x + ... + x^{w-1})^l`, at `1` hash per attempt.

The exact total signing hash count is `S = Det + 2*G_0 + sum_{i=1}^d G_i` with exact mean `Det + 2/p_0 + sum 1/p_i` and exact variance `Var(S) = 4(1 - p_0)/p_0^2 + sum (1 - p_i)/p_i^2`. Setting `M = T - Det` and `q_j = 1 - p_j`, conditioning on `G_0 = g_0` gives closed-form exact finite sums (zero continuous approximation):
- **Single-tree (`d = 1`, `M >= 3`, `K = floor((M - 1)/2)`):**
  `P(2*G_0 + G_1 > M) = q_0^K + p_0 * q_1^{M - 2K} * (q_1^{2K} - q_0^K) / (q_1^2 - q_0)`.
- **Two-layer (`d = 2`, `M >= 4`, `K = floor((M - 2)/2)`):**
  - Distinct layer rates (`p_1 != p_2`, using `P(G_1 + G_2 > t) = (p_1 q_2^t - p_2 q_1^t)/(p_1 - p_2)`):
    `P(2*G_0 + G_1 + G_2 > M) = q_0^K + (p_1 * S(M, q_0, q_2, K) - p_2 * S(M, q_0, q_1, K)) / (p_1 - p_2)` where `S(M, q_0, q, K) = p_0 * q^{M - 2K} * (q^{2K} - q_0^K) / (q^2 - q_0)`.
  - Equal layer rates (`p_1 = p_2`, using `P(G_1 + G_2 > t) = q_1^t + t * p_1 * q_1^{t-1}`):
    exact closed form via the weighted geometric sum `sum_{i=0}^{K-1} i * q_0^{K-1-i} * (q_1^2)^i`.

Both `d = 1` and `d = 2` formulas (`p_1 = p_2` and `p_1 != p_2`) were cross-checked against brute-force discrete convolution on exact rational test cases (`M = 1..24`), agreeing to `< 10^-45`.

## 3. Complete Credited `FORS+C` Frontier Tail Table (60-Digit Exact Arithmetic)

All credited `FORS+C` sets below use the compressed `(k - 1)`-tree `x 2^-z` `FORS+C` predicate (`SECURITY-ANALYSIS.md` / `pr-109` / `pr-183` / `pr-197`; `C7` is the upstream `nconsigny/SPHINCs-` baseline). Mandatory 5-tuples `(sig_bytes, verifier_hashes, eip7623_total_gas, signing_hashes, q_s)` are listed alongside exact deterministic cost `Det`, standard deviation `std(S)`, `10M`-hash overrun probability `P(S > 10^7)`, and exact hard-cap quantiles (`p95`, `p99`, `p99.9`, and the `1 - 1/q_s` single-key lifetime worst-case threshold):

| Credited profile (`5-tuple`, predicate) | `z` | `Det` | `E[S]` (ledger) | `std(S)` | `P(S > 10M)` | `p95` | `p99` | `p99.9` | `1 - 1/q_s` tail |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `C7` `(3704, 450, 182773, 4341828, 2^16/2^20)` | 16 | 4,210,680 | 4,341,828 | 131,071 | `6.57e-20` | 4,603,410 | 4,814,361 | 5,116,163 | 5,664,381 (`q16`) |
| `PR #111` `(3288, 436, 173399, 1882388*, 2^16)` | 15 | 1,740,792 | 1,882,388 | 84,777 | `1.05e-54` | 2,044,209 | 2,153,962 | 2,306,717 | 2,581,353 |
| `PR #132` `(3204, 316, 148750, 6170357, 2^16)` | 16 | 5,980,151 | 6,170,357 | 143,793 | `8.73e-14` | 6,450,688 | 6,662,285 | 6,964,186 | 7,512,410 |
| `PR #187` `(3044, 314, 145802, 9989400, 2^16)` | 20 | 7,733,240 | 9,989,400 | 2,103,170 | **36.713%** | 14,181,102 | 17,556,337 | 22,385,205 | 31,156,748 |
| `PR #142` `(3720, 299, 153705, 9455908, 2^20)` | 19 | 5,996,536 | 9,455,908 | 2,001,368 | **32.592%** | 13,265,001 | 15,711,310 | 18,991,236 | 28,271,756 |
| `PR #187` `(3256, 442, 174052, 9555062, 2^20)` | 20 | 3,842,040 | 9,555,062 | 3,306,856 | **37.260%** | 15,848,847 | 19,895,328 | 25,326,948 | 40,745,456 |
| `PR #197` `(3224, 440, 173151, 9975098, 2^20)` | 20 | 7,364,600 | 9,975,098 | 2,128,381 | **36.947%** | 14,194,750 | 17,569,984 | 22,398,853 | 36,984,933 |
| `PR #201` `(3704, 297, 153060, 9708685, 2^20)` | 20 | 4,669,432 | 9,708,685 | 2,977,777 | **38.240%** | 15,390,457 | 19,143,756 | 24,263,473 | 39,147,406 |
| `PR #201` `(3768, 290, 152725, 9708741, 2^20)` | 20 | 4,489,208 | 9,708,741 | 3,055,205 | **38.486%** | 15,530,607 | 19,334,871 | 24,497,745 | 39,428,257 |

*(Note: `PR #111` evaluated under the same `fors` / `forsM` formula gives `1,882,388` hashes vs. `2,164,736` in `pr-111`'s earlier integer formula; all `PR #132`, `PR #142`, `PR #187`, `PR #197`, and `PR #201` means reproduce their kernel-checked `fors`/`forsM` ledger integers identically.)*

## 4. Sub-10M Deadline Reversals & Variance Mechanism

Why do expected-work rankings flip *before* `10,000,000` hashes? Because total signing work splits into zero-variance tree construction `Det` plus heavy-tailed geometric grinding `G = 2*G_0 + sum G_i` whose standard deviation scales with `sqrt((2*2^z)^2 + sum (1/p_i)^2)`:

1. **Reversal A (`PR #197` 3,224 B mixed vs. `PR #187` 3,256 B uniform, `q_s = 2^20`):** `PR #187` has `420,036` lower expected hashes (`9.56M` vs. `9.98M`), yet `PR #197` has `1.18M` lower standard deviation (`2.13M` vs. `3.31M`, because `PR #187` spends `2 x 1.81M` hashes in two slow WOTS+C layers vs. `PR #197`'s `513k` combined WOTS+C grinding). Binary search on the exact discrete survival functions pinpoints the **unique crossover at `T* = 9,954,972`**:
   - At `T = 9,954,971`: `P(S_197 > T) = 37.747957% > 37.747956% = P(S_187 > T)`.
   - At `T = 9,954,972` and every `T >= 9,954,972` (including `10M`, `p95`, `p99`, `p99.9`, `1 - 2^-20`): `PR #197` strictly wins, cutting `p99` by `2.33M` (`-0.47 s`) and lifetime worst-case by `3.76M` (`-0.75 s`) while also cutting `32 B` and `901` gas.
2. **Reversal B (`PR #197` 3,224 B vs. `PR #201` 153,060 / 152,725 mixed gas, `q_s = 2^20`):** `PR #197` (`9,975,098` mean) is `266k` slower in expectation than both `PR #201` mixed-gas optima (`9,708,685` / `9,708,741`), yet overtakes `PR #201 (153,060)` for every `T >= 9,782,396` (`40.9801%` tail) and `PR #201 (152,725)` for every `T >= 9,757,084` (`41.4767%` tail), saving `1.76M` hashes at `p99` and `2.44M` at `1 - 2^-20`.
3. **Gas/size-shaving tail tax:** Moving from `PR #142` (`z = 19`, `153,705` gas) to `PR #201` (`z = 20`, `152,725` gas) saves `980` gas (`0.64%`) at the price of `+5.89` pp `10M` overrun, `+3.62M` `p99` (`+23.1%`), and `+11.16M` lifetime tail (`+39.5%`, `+2.23 s` at 5M/s). Moving from `PR #132` (`z = 16`, `3,204 B`) to `PR #187` (`z = 20`, `3,044 B`) saves `160 B` / `2,948` gas at the price of jumping `P(> 10M)` from `8.73e-14` to `36.713%` and `1 - 2^-16` lifetime tail `4.15x` (`7.51M -> 31.16M`, `1.50 s -> 6.23 s`).

## 5. Reproducibility & Limitations

All exact word counts `nu(w, l, S)`, discrete survival formulas, brute-force convolution oracle checks (`< 10^-45`), standard deviations, quantiles, and exact crossover budgets `T*` reproduce in `< 1 s` in Python 3 (`decimal.Decimal` at 60-digit precision, standard library only). **Limitations:** Non-formal research note (no Lean 4.36 proof); assumes independent uniform full-word WOTS+C trials and independent `2^{-z}` FORS+C trials under the pinned `fors`/`forsM` hash-count equations (not wall-clock hardware benchmarks or a cryptographic/QROM reduction). Distinct from `split-height-hard-signer-budget` (which treated two `2,984 B` `PORS+FP` sets): this note audits the full nine-point credited `FORS+C` frontier, its `z <= 16` vs. `z >= 19` phase transition, `q_s`-lifetime worst-case tails, and three sub-10M crossover reversals.
