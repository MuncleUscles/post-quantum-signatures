# High-Precision Audit of FORS+C Predicate Divergence and EIP-7623 Calldata-Floor Crossover

## Scope & Mandatory Predicate Statement
This non-formal research note evaluates **both** upstream `FORS+C` security predicates at 60-digit decimal precision (`Python Decimal`, avoiding float64 underflow) across canonical `W+C_F+C` (`SPHINCS-`) baselines and discovered boundary tuples at **`q_s = 2^16`** and **`q_s = 2^20`**:
1. **Plain `k`-tree predicate** (`nconsigny/EVM-SPHINCs-Parameters@00d42449`, `costs.sage` L784-786).
2. **Compressed `(k - 1)-tree * 2^-z` predicate** (`nconsigny/SPHINCs-@213a5539`, `docs/SECURITY-ANALYSIS.md` §3).

## Exact EIP-7623 Calldata-Floor Crossover
Under `TotalGas = max(16 * B + round(36117.58 + 194.204 * H), 40 * B)`, the calldata floor `40 * B` dominates whenever:
`H <= (24 * B - 36117.58) / 194.204` (approx. `0.12358 * B - 185.98`).
Below `H*`, reducing verifier hashes `H` saves **0 EVM gas**; only shrinking `sig_bytes` (`B`) lowers `TotalGas`.

## Audited 5-Tuples & Predicate Divergence (3 Divergences Found)
| Tuple | q_s | 5-Tuple `(B, H, Gas, S, q_s)` | Plain `k`-tree (bits) | Compressed `(k-1)*2^-z` (bits) | Diverges? | EIP-7623 Regime (`H*`) |
| --- | --- | --- | --- | --- | --- | --- |
| `C7_baseline` | `2^16` | `(3704, 450, 182773, 3940352, 2^16)` | 135.4 (PASS) | 135.68 (PASS) | **no** | `standard_plus_compute` (`H*=271.8`) |
| `C7_baseline` | `2^20` | `(3704, 450, 182773, 3940352, 2^20)` | 128.28 (PASS) | 129.37 (PASS) | **no** | `standard_plus_compute` (`H*=271.8`) |
| `C13_oct2026` | `2^16` | `(3688, 450, 182517, 4341828, 2^16)` | 137.96 (PASS) | 138.41 (PASS) | **no** | `standard_plus_compute` (`H*=269.8`) |
| `C13_oct2026` | `2^20` | `(3688, 450, 182517, 4341828, 2^20)` | 129.62 (PASS) | 131.05 (PASS) | **no** | `standard_plus_compute` (`H*=269.8`) |
| `Div_h13_a14_k12` | `2^16` | `(3572, 320, 155415, 6200000, 2^16)` | 124.85 (FAIL) | 128.85 (PASS) | **YES** | `standard_plus_compute` (`H*=255.5`) |
| `Div_h13_a14_k12` | `2^20` | `(3572, 320, 155415, 6200000, 2^20)` | 83.37 (FAIL) | 90.48 (FAIL) | **no** | `standard_plus_compute` (`H*=255.5`) |
| `Div_h13_a15_k11` | `2^16` | `(3492, 320, 154135, 6200000, 2^16)` | 125.85 (FAIL) | 129.8 (PASS) | **YES** | `standard_plus_compute` (`H*=245.6`) |
| `Div_h13_a15_k11` | `2^20` | `(3492, 320, 154135, 6200000, 2^20)` | 87.44 (FAIL) | 94.54 (FAIL) | **no** | `standard_plus_compute` (`H*=245.6`) |
| `Div_h13_a16_k10` | `2^16` | `(3380, 320, 152343, 6200000, 2^16)` | 124.8 (FAIL) | 128.69 (PASS) | **YES** | `standard_plus_compute` (`H*=231.7`) |
| `Div_h13_a16_k10` | `2^20` | `(3380, 320, 152343, 6200000, 2^20)` | 89.53 (FAIL) | 96.62 (FAIL) | **no** | `standard_plus_compute` (`H*=231.7`) |

## Key Findings
- **Predicate non-interchangeability:** Across the audited boundary tuples, the compressed `(k - 1)-tree * 2^-z` predicate is strictly more permissive than the plain `k`-tree predicate by `~log2(r)` bits per collision multiplicity `r`, producing **3** explicit pass/fail divergences.
- **Gas-floor guidance:** The linear threshold `H* = (24 * B - 36117.58) / 194.204` partitions the parameter space into compute-bound (`H > H*`) and calldata-floor-bound (`H <= H*`) regimes.

## Limitations
Non-formal computational research note (`kind: "research-note"`). Evaluates the stated upstream `FORS+C` predicates and `costs.sage` gas model at 60-digit decimal precision; no Lean 4 theorem is claimed.
