# `EIP-8288` Proof-Friendly Batch Crossover Under `EIP-7623` Across Credited `SPHINCS-` & `PORS+FP` 5-Tuples

Track `post-quantum-signatures`, Target 2 (`README.md` on `research`, L63–66) & `pr-135` Gas Floor Follow-Up.

## Summary & Mandatory 5-Tuple Table

`pr-135` (`sphincs-gas-floor-audit`) established that under `EIP-7623` calldata-floor pricing (`TotalGas = max(16 * B + round(36117.58 + 194.204 * H), 40 * B)`), the standalone `q_s = 2^16` gas floor is `136,356` gas (`3,364 B` / `239` hashes), strictly below `pr-132` (`148,750` gas) and `C7/C13` (`182,773` gas). Under `EIP-8288` block-level recursive STARK aggregation, each verified `(scheme, data_hash, pk)` claim adds `96` bytes (`3,840` gas under the `40 * B` `EIP-7623` floor) plus a shared block STARK proof of size `P_stark` bytes and verifier cost `V_agg` gas.

| Witness | Variant | `sig_bytes` | `verifier_hashes` | `eip7623_total_gas` | `signing_hashes` | `q_s` | `B*_bytes` (`100 KB`) | `B*_gas` (`2.3M`) | `B*_gas` (`4.3M`) |
|---|---|---:|---:|---:|---:|---|---:|---:|---:|
| `C7/C13` | `W+C_F+C` | 3,704 | 450 | 182,773 | 3,940,352 | `2^16` & `2^20` | 28 | 13 | 25 |
| `pr-111` | `W+C_F+C` | 3,288 | 436 | 173,399 | 2,164,736 | `2^16` | 32 | 14 | 26 |
| `pr-132` | `W+C_F+C` (`d=1`) | 3,204 | 316 | 148,750 | 6,170,357 | `2^16` | 33 | 16 | 30 |
| `pr-135` | `W+C_F+C` (gas-opt) | 3,364 | 239 | 136,356 | — | `2^16` | 31 | 18 | 33 |
| `pr-134` | `W+C_P+FP` (`PORS+FP`) | 2,920 | 369 | 154,499 | 9,352,009 | `2^16` | 36 | 16 | 29 |
| `pr-134` | `W+C_P+FP` (`PORS+FP`) | 3,096 | 384 | 160,228 | 9,470,293 | `2^20` | 34 | 15 | 28 |

**Key Takeaways:**
1. **Closed-form crossovers:** `B*_bytes(P_stark) = ceil(P_stark / (sig_bytes - 96))` and `B*_gas(V_agg) = ceil(V_agg / (TotalGas(sig) - 3,840))`.
2. **Gas optimization shifts the crossover higher:** Moving from `C7/C13` (`182,773` gas) to `pr-135`'s `136,356`-gas point shifts the `4.3M`-gas `EIP-8288` crossover from **`25` to `33` signatures/block** (`+32%`), while `pr-134` (`2,920 B`) pushes the `100 KB` byte crossover from **`28` to `36` signatures/block** (`+28.6%`).
3. **Asymptotic floor:** As batch size `B -> infinity`, amortized per-signature cost converges to `96` bytes (`97.0%–97.4%` calldata reduction) and `3,840` gas (`97.2%–97.9%` gas reduction).
4. **DAG error accounting:** For a binary recursive merge tree of depth `ceil(log2 B)` with per-node soundness error `eps_node` and per-signature error `eps_sig <= 2^-128`, total surviving-claim soundness error is `(B - 1) * eps_node + B * eps_sig` (assuming invalid-claim stripping preserves validity of remaining leaves).

---

## Verification Script

```python
import math

baselines = [
    ("C7/C13", 3704, 450, 182773, 3940352, "2^16 & 2^20"),
    ("pr-111", 3288, 436, 173399, 2164736, "2^16"),
    ("pr-132", 3204, 316, 148750, 6170357, "2^16"),
    ("pr-135", 3364, 239, 136356, None, "2^16"),
    ("pr-134 (2^16)", 2920, 369, 154499, 9352009, "2^16"),
    ("pr-134 (2^20)", 3096, 384, 160228, 9470293, "2^20"),
]

for name, b, h, gas, sh, qs in baselines:
    if sh is not None:
        calc_gas = max(16 * b + round(36117.58 + 194.204 * h), 40 * b)
        assert calc_gas == gas, (name, calc_gas, gas)
    b100 = math.ceil(100000 / (b - 96))
    g23 = math.ceil(2300000 / (gas - 3840))
    g43 = math.ceil(4300000 / (gas - 3840))
    print(f"{name}: B*_bytes(100KB)={b100}, B*_gas(2.3M)={g23}, B*_gas(4.3M)={g43}")
```

---

## Limitations

- Non-formal research note; `V_agg` and `P_stark` are parameterized over representative recursive STARK proof sizes rather than derived from a Lean 4 formalization of a specific STARK verifier.
- Does not construct or lower-bound new single-signature `SPHINCS-` parameterizations.
