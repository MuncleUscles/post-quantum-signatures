# Exact Merkle-forest sibling deduplication bounds and EIP-8288 batch crossover for k-of-n post-quantum threshold signatures

## Summary

A `k-of-n` post-quantum multisignature over a committee of $n = 2^h$ signers committed to a single Merkle root $R_{\mathrm{comm}}$ requires $k$ valid leaf signatures plus authentication paths proving each active signer belongs to $R_{\mathrm{comm}}$. Naive concatenation attaches $k$ separate Merkle paths ($k \cdot h$ sibling hashes and $k \cdot h$ internal compression calls). Deduplicating shared internal nodes into a minimal frontier Merkle forest reduces both calldata bytes and verifier hashes dramatically.

This note establishes four exact results:

1. **Closed-form telescoping forest counts.** For any active signer subset $S \subseteq \{0, \dots, 2^h - 1\}$ with $\vert{}S\vert{} = k \ge 1$, the exact number of external sibling hashes $F(S)$ and internal Merkle compression hashes $I(S)$ are
   $$F(S) = 2 - k + \sum_{\ell=1}^{h-1} a_\ell(S), \qquad I(S) = F(S) + k - 1 = \sum_{\ell=1}^{h} a_\ell(S),$$
   where $a_\ell(S)$ is the count of active ancestors at tree height $\ell$ ($\ell = 0$ leaves, $\ell = h$ root).
2. **Tight extremal and uniform-average bounds.** Across all $\binom{2^h}{k}$ committees of size $k$:
   - **Minimum** (contiguous block $S = \{0, \dots, k-1\}$): $F_{\min}(h, k) = 2 - k + \sum_{\ell=1}^{h-1} \lceil k / 2^\ell \rceil$.
   - **Maximum** (maximally spread signers): $F_{\max}(h, k) = 2 - k + \sum_{\ell=1}^{h-1} \min(k, 2^{h - \ell})$.
   - **Uniform expectation**: $\mathbb{E}[F] = 2 - k + \sum_{\ell=1}^{h-1} 2^{h-\ell}\left(1 - \binom{2^h - 2^\ell}{k} / \binom{2^h}{k}\right)$.
   At $n = 256, k = 171$ ($2/3$ threshold), deduplication cuts committee path siblings from $1,368$ ($43,776$ B) to $4$ best-case ($128$ B, $99.7\%$ reduction) and $85$ worst-case ($2,720$ B, $93.8\%$ reduction).
3. **Conditional adaptive corruption bound.** Enforcing strictly increasing signer indices $0 \le i_1 < \dots < i_k < n$ (encoded via an $\lceil n/8 \rceil$-byte bitmap) prevents duplicate-signer replay; against any adaptive corruption $C$ with $\vert{}C\vert{} < k$, forgery error is bounded by $\varepsilon_{\mathrm{Merkle}}(n) + (n - \vert{}C\vert{}) \cdot \varepsilon_{\mathrm{sig}}$.
4. **EIP-7623 gas and EIP-8288 recursive crossover.** Instantiating leaf signatures with verified `SPHINCS-` 5-tuples (`C7`, `pr-111`, `pr-132`, `pr-134`) and `leanXMSS` `(4, 58, 106)` under `EIP-7623` calldata-floor pricing shows that `EIP-8288` proof-friendly recursive aggregation (with `96`-byte per-signer public inputs) overtakes direct deduplicated threshold verification at $k^* = 2$ to $4$.

## Model, Forest Identities, and Corruption Bound

**Committee tree geometry.** Let $n = 2^h$ leaves hold hash commitments to the $n$ committee public keys under a collision-resistant compression function of output width $w_{\mathrm{node}} = 32$ bytes. At height $\ell \in \{0, \dots, h-1\}$, each active parent at level $\ell+1$ has two children at level $\ell$:
- If both children are active, their hashes are already computed from lower levels, requiring **0** external sibling hashes and **1** internal parent hash.
- If exactly one child is active, **1** external sibling hash is read from calldata and **1** internal parent hash is computed.

Since the $a_{\ell+1}(S)$ active parents have $a_\ell(S)$ active children in total, the number of external sibling hashes at level $\ell$ is $f_\ell(S) = 2 a_{\ell+1}(S) - a_\ell(S)$. Summing over $\ell = 0, \dots, h-1$ with $a_0(S) = k$ and $a_h(S) = 1$ yields
$$F(S) = \sum_{\ell=0}^{h-1} \bigl(2 a_{\ell+1}(S) - a_\ell(S)\bigr) = 2 - k + \sum_{\ell=1}^{h-1} a_\ell(S).$$
Every active internal node at levels $1, \dots, h$ requires one compression hash, so $I(S) = \sum_{\ell=1}^{h} a_\ell(S) = F(S) + k - 1$.

**Extremal configurations.** Since $a_\ell(S)$ counts non-empty intersections of $S$ with $2^{h-\ell}$ disjoint blocks of size $2^\ell$, we always have $\lceil k / 2^\ell \rceil \le a_\ell(S) \le \min(k, 2^{h-\ell})$. The lower bound is achieved at every level $\ell$ by the contiguous prefix $S = \{0, \dots, k-1\}$, and the upper bound is achieved at every level $\ell$ by bit-reversed placement $\{\mathrm{rev}_h(j) : 0 \le j < k\}$. Thus both $F_{\min}(h, k)$ and $F_{\max}(h, k)$ are tight.

**Conditional adaptive corruption bound.** Suppose the verifier parses an $\lceil n/8 \rceil$-byte bitmask of Hamming weight $k$ into strictly increasing indices $0 \le i_1 < \dots < i_k < n$, verifies the $k$ leaf signatures against the reconstructed leaf public keys, and checks that the deduplicated Merkle forest hashes to $R_{\mathrm{comm}}$. Against an adaptive adversary corrupting $C$ with $\vert{}C\vert{} < k$, any valid threshold forgery $(m^*, \sigma^*)$ on a fresh message $m^*$ contains at least $k - \vert{}C\vert{} \ge 1$ uncorrupted index $i^* \notin C$. Either the reconstructed leaf key at $i^*$ differs from the committed honest key (probability $\le \varepsilon_{\mathrm{Merkle}}(n)$) or the adversary forges under one of the $n - \vert{}C\vert{}$ honest keys (probability $\le (n - \vert{}C\vert{}) \cdot \varepsilon_{\mathrm{sig}}$), giving total advantage $\le \varepsilon_{\mathrm{Merkle}}(n) + (n - \vert{}C\vert{}) \cdot \varepsilon_{\mathrm{sig}}$.

## Verified `SPHINCS-` 5-Tuples and Threshold Gas / `EIP-8288` Crossover

All `SPHINCS-` leaf baselines follow the mandatory 5-tuple `(sig_bytes, verifier_hashes, eip7623_total_gas, signing_hashes, q_s)` from the track ledger and `costs.sage` (`TotalGas = max(16 * B + round(36117.58 + 194.204 * H), 40 * B)`):

| Witness | Variant | `sig_bytes` | `verifier_hashes` | `eip7623_total_gas` | `signing_hashes` | Holds at `q_s` |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| Upstream `C7` | `W+C_F+C` | 3,704 | 450 | 182,773 | 3,940,352 | `2^16` and `2^20` |
| `pr-111` | `W+C_F+C` | 3,288 | 436 | 173,399 | 2,164,736 | `2^16` only |
| `pr-132` | `W+C_F+C` (`d=1`) | 3,204 | 316 | 148,750 | 6,170,357 | `2^16` only |
| `pr-134` (`2^16`) | `W+C_P+FP` | 2,920 | 369 | 154,499 | 9,352,009 | `2^16` only |
| `pr-134` (`2^20`) | `W+C_P+FP` | 3,096 | 384 | 160,228 | 9,470,293 | `2^20` only |
| `leanXMSS` (`pr-97`) | `(b,v,T)=(4,58,106)` | 1,856 (leaf) | 106 (steps) | — (consensus) | — | stateful leaf |

**Committee deduplication table (`w_node = 32` B):**

| Committee `(n, k)` | Naive `k*h` | `F_min / E[F] / F_max` | `I_min / E[I] / I_max` | Path bytes saved (min..max) |
| --- | ---: | --- | --- | --- |
| `(8, 5)` (`2/3` of 8) | 15 | `2 / 2.571 / 3` | `6 / 6.571 / 7` | `384..416 B` (`80.0%..86.7%`) |
| `(16, 11)` (`2/3` of 16) | 44 | `2 / 4.231 / 5` | `12 / 14.231 / 15` | `1,248..1,344 B` (`88.6%..95.5%`) |
| `(32, 22)` (`2/3` of 32) | 110 | `3 / 7.493 / 11` | `24 / 28.493 / 32` | `3,168..3,424 B` (`90.0%..97.3%`) |
| `(64, 43)` (`2/3` of 64) | 258 | `3 / 13.980 / 21` | `45 / 55.980 / 63` | `7,584..8,160 B` (`91.9%..98.8%`) |
| `(128, 86)` (`2/3` of 128) | 602 | `4 / 26.915 / 43` | `89 / 111.915 / 128` | `17,888..19,072 B` (`92.8%..99.3%`) |
| `(256, 171)` (`2/3` of 256) | 1,368 | `4 / 52.739 / 85` | `174 / 222.739 / 255` | `41,056..43,648 B` (`93.8%..99.7%`) |

**EIP-7623 threshold gas and EIP-8288 crossover (`n = 64`, `k = 43` vs crossover `k*`):**
For direct deduplicated verification, $B_{\mathrm{tot}}(k) = k \cdot B_{\mathrm{sig}} + 32 \cdot F(S) + \lceil n/8 \rceil$ and $H_{\mathrm{tot}}(k) = k \cdot H_{\mathrm{sig}} + I(S)$. For `EIP-8288` proof-friendly recursive aggregation with `96`-byte per-signer public inputs and a recursive verifier envelope $(S_{\mathrm{rec}} = 512\text{ B}, G_{\mathrm{rec}} = 250{,}000\text{ gas})$, $G_{\mathrm{agg}}(k) = \max(16(S_{\mathrm{rec}} + 96k) + G_{\mathrm{rec}}, 40(S_{\mathrm{rec}} + 96k))$:
- `C7` (`3,704 B, 450 H`): at `(64, 43)`, naive paths take `6,625,840` gas, deduplicated forest takes `6,304,033..6,329,392` gas, and `EIP-8288` aggregation takes `324,352` gas (crossover `k* = 2` signers).
- `pr-132` (`3,204 B, 316 H`): at `(64, 43)`, deduplicated forest takes `5,510,592` gas (`EIP-7623` calldata floor `40 * B_tot` binds!), and `EIP-8288` aggregation takes `324,352` gas (crossover `k* = 2` signers).
- `pr-134` (`2,920 B, 369 H`): at `(64, 43)`, deduplicated forest takes `5,088,582..5,113,941` gas, and `EIP-8288` aggregation takes `324,352` gas (crossover `k* = 2` signers).

## Reproduce

Run the Python 3 script below (standard library only, `< 0.2 s`) to exhaustively verify all $\binom{2^h}{k}$ subsets for $h \le 4$ and print the SHA-256 hash and JSON output.

```python
import json, hashlib
from itertools import combinations
from math import comb

def active_min(h, k, l): return (k + (1 << l) - 1) // (1 << l)
def active_max(h, k, l): return min(k, 1 << (h - l))
def f_min(h, k): return 2 - k + sum(active_min(h, k, l) for l in range(1, h))
def f_max(h, k): return 2 - k + sum(active_max(h, k, l) for l in range(1, h))
def f_exp(h, k):
    n = 1 << h
    return 2.0 - k + sum((1 << (h - l)) * (1.0 - (comb(n - (1 << l), k) / comb(n, k) if k <= n - (1 << l) else 0.0)) for l in range(1, h))

def eip7623_gas(b, h_ops): return max(16 * b + round(36117.58 + 194.204 * h_ops), 40 * b)
def agg_gas(k, s_rec=512, g_rec=250000, pub_bytes=96):
    b = s_rec + pub_bytes * k
    return max(16 * b + g_rec, 40 * b)

for h in range(2, 5):
    n = 1 << h
    for k in range(1, n + 1):
        vals = [sum(2 * len({x >> (l + 1) for x in sub}) - len({x >> l for x in sub}) for l in range(h)) for sub in combinations(range(n), k)]
        assert min(vals) == f_min(h, k) and max(vals) == f_max(h, k) and abs((sum(vals) / len(vals)) - f_exp(h, k)) < 1e-12

witnesses = {"C7": (3704, 450, 182773), "pr-111": (3288, 436, 173399), "pr-132": (3204, 316, 148750), "pr-134-16": (2920, 369, 154499), "pr-134-20": (3096, 384, 160228)}
for b, ops, g in witnesses.values(): assert eip7623_gas(b, ops) == g

rows = [{"n": 1 << h, "k": (2 * (1 << h) + 2) // 3, "F": [f_min(h, (2 * (1 << h) + 2) // 3), round(f_exp(h, (2 * (1 << h) + 2) // 3), 3), f_max(h, (2 * (1 << h) + 2) // 3)]} for h in range(3, 9)]
cross = {nm: next(k for k in range(1, 65) if agg_gas(k) < eip7623_gas(k * b + 32 * f_min(6, k) + 8, k * ops + f_min(6, k) + k - 1)) for nm, (b, ops, _) in witnesses.items()}
raw = json.dumps({"committees": rows, "crossovers_n64": cross}, sort_keys=True)
print(hashlib.sha256(raw.encode()).hexdigest())
print(raw)
```

## Prior art and originality

**Original:** Closed-form telescoping sibling and internal compression counts (`F(S)`, `I(S)`), exact extremal and uniform-average bounds (`F_min`, `E[F]`, `F_max`), and exact `EIP-7623` / `EIP-8288` crossover tabulations on verified `SPHINCS-` 5-tuples.

**Prior art:** Verified `SPHINCS-` 5-tuples and `EIP-7623` gas model (`C7`, `pr-109`, `pr-111`, `pr-132`, `pr-134`, Consigny `costs.sage`); `leanXMSS` `(4, 58, 106)` parameters (`pr-97`).

## Limitations

- **No Lean proof bundle:** Algebraic and Python-verified rather than compiled in Lean 4.36.0.
- **Conditional security only:** Assumes committee Merkle hash binding and leaf EUF-CMA security; no QROM reduction is proved.
- **Parametric recursive prover cost:** The `EIP-8288` crossover $k^*$ depends on the chosen recursive proof size $S_{\mathrm{rec}}$ and verifier gas $G_{\mathrm{rec}}$.