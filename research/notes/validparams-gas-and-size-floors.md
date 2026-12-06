# The SPHINCS- floors inside `ValidParams`: 3,112 bytes and 151,763 gas

The track's quantitative ladders report a gas witness of 136,356 at 3,364 bytes and 239 verifier hashes for `q_s = 2^16`, and a proved all-radix signature-size floor of 2,792 bytes. Both live in a box wider than the one the track's own Lean statement uses. The credited formalization at `pr-109` defines

```lean
def ValidParams (p : SphincsMinusParams) : Prop := ... Nat.le (nat_lit 2) p.3 ∧ ...
```

where `p.3` is `layers`. Single-tree parameter sets have `layers = 1`, so they are outside `ValidParams` and cannot be witnesses for a theorem stated over it. The gas witness has exactly that shape: its tuple is `(nBytes = 16, h = 14, layers = 1, k = 9, a = 17, z = 17, w = 6, l = 50, S = 174)`. This note measures the floors inside the formal box.

## Method

Everything is the pinned model, reimplemented and cross-checked rather than trusted:

- `sigBytes`, `verifierHashes`, `signingHashes`, `rawEvmGas`, `ValidParams`, `ConditionalSec128` — ported from the `pr-109` bundle `sphincs-minus-and-8288-aggregation`;
- `EIP-7623 TotalGas = max(16B + round(36117.58 + 194.204H), 40B)` — the README's model, matching `costs.sage:110-165` at `00d42449`;
- `WOTS+C` chain count `l = ceil(128 / log2 w)` for every integer radix `w`, and the number of valid constant-sum encodings `nu(w, l, S)` by inclusion–exclusion, exactly as in `costs.sage`'s `compute_nu`.

The grinding budget is the written one: `w^l / nu(w, l, S) <= 2^18` **trials**, with no factor of `l`. An earlier revision of this note multiplied the threshold by `l`. That was a misreading of the rule: it made the filter stricter than the written cap and inflated both minima. It is not used anywhere below, and the counterexamples raised in review on this PR were correct.

Three checks against published numbers, all exact:

| anchor | expected | this model |
|---|---|---|
| `C13` | 3,704 B, 450 hashes | 3,704 B, 450 hashes |
| `pr-111` tuple family (radix 16, height 20) | 3,288 B, 436 hashes | reproduced by the same formulas |
| `pr-135` gas witness `(16,14,1,9,17,17,6,50,174)` | 3,364 B, 239 hashes, 136,356 gas | 3,364 B, 239 hashes, 136,356 gas |

The search covers every integer radix `w ∈ [2, 64]` with `w^l >= 2^128`, `h ∈ [10, 32]`, `d ∈ [2, 6]` with `d | h`, `k ∈ [2, 16]`, `a ∈ [4, 30]`, `z ∈ [a, 23]`, and the largest target sum `S` whose grinding `w^l / nu(w, l, S)` fits in `2^18` trials. Admissible means: `ValidParams`, `ConditionalSec128` at `q_s = 2^16`, `signingHashes <= 10,000,000`, `verifierHashes <= 450`. 82,953 tuples pass.

## Results inside `ValidParams`

- **Gas floor: 151,763** at `(nBytes, h, d, k, a, z, w, l, S) = (16, 22, 2, 7, 17, 21, 6, 50, 174)`, which is 3,720 B and 289 verifier hashes.
- **Size floor: 3,112 B** at `(16, 22, 2, 7, 17, 21, 18, 31, 374)`, which is 443 hashes and 171,942 gas.
- The two optima differ, as they do at `d = 1`: the cheapest signature to verify is not the shortest one.

For comparison, on the same model, the outside-the-box points are 136,356 gas (`d = 1`) and 2,792 bytes (all-radix, `d >= 1`). Inside the box, the cheapest admissible signature costs 15,407 more gas and the shortest costs 320 more bytes than the corresponding outside-the-box optimum. The gap is the price of hypertree depth: every extra layer pays `d * (16 * h/d + 4)` bytes and `d * 2` hashes for the layer counters and the extra authentication path, and a single tree avoids both.

## What this does and does not establish

It establishes the floors of the model inside an explicit finite box, verified against three published anchors, and answers the question a reader of the ladder will ask: which published number survives `ValidParams`. The 136,356-gas witness does not, and neither does the 2,792-byte witness, which is stated over all `d >= 1`.

It does not prove an impossibility over all integers. The floors above are minima over the stated grid; a tuple outside the grid (larger `k`, larger `h`, or a radix above 64) is not excluded here and would need either a wider sweep or the kernel proof the track asks for. It also does not model `PORS+FP`, so the `2,920 B` witness of `pr-134` is untouched.

## Reproduction

The script below is the one that produced every number above. It needs only the Python standard library.

```python
import math
from math import ceil, comb, log2

N, QBI = 16, 16

def wots_l(w):            return ceil(128 / log2(w))

def wots_cnt(w, l, T):    # nu(w, l, S) by inclusion-exclusion
    total = 0
    for j in range(l + 1):
        n = (T + l) - j * w - 1
        if n >= l - 1 >= 0:
            total += (-1) ** j * comb(l, j) * comb(n, l - 1)
    return max(total, 0)

def max_swn(l, w, need):
    top, mid = l * (w - 1), l * (w - 1) // 2
    lo, hi = 0, mid
    while lo < hi:
        m = (lo + hi) // 2
        if wots_cnt(w, l, m) >= need: hi = m
        else: lo = m + 1
    return None if wots_cnt(w, l, lo) < need else top - lo

def log_fterm(h, a, k, q, r):
    qr = q - r
    log_c = (math.lgamma(q + 1) - math.lgamma(r + 1) - math.lgamma(qr + 1)) / math.log(2)
    gap = 1.0 - (1.0 - 2.0 ** (-a)) ** r
    if gap <= 0: return None
    return log_c + qr * (h + math.log2(1 - 2.0 ** (-h))) + (k - 1) * (a * qr + a * r + math.log2(gap))

def sec_ok(h, a, k, z):
    q = 2 ** QBI
    terms = [t for t in (log_fterm(h, a, k, q, r) for r in range(1, min(q, 2048) + 1)) if t is not None]
    if not terms: return False
    top = max(terms)
    total = top + log2(sum(2.0 ** (t - top) for t in terms if top - t < 400))
    return 8 * N + total <= z + h * q + a * q * (k - 1)

def sigb(h, d, k, a, l):  return N + ((k - 1) * (a + 1) + 1) * N + d * (N * (l + h // d) + 4)
def verh(h, d, k, a, l, w, s): return 2 + ((k - 1) * (a + 1) + 1) + d * ((l * (w - 1) - s) + h // d + 2)
def signh(h, d, k, a, z, w, l): return k * 2 * 2 ** a + d * 2 ** (h // d) * (w * l + 1) + 2 ** z
def gas(b, hv): return max(16 * b + round(36117.58 + 194.204 * hv), 40 * b)

rows, cache = [], {}
for w in range(2, 65):
    l = wots_l(w)
    if w ** l < 2 ** 128: continue
    # written budget: w^l / nu <= 2^18 trials, no factor of l
    s = max_swn(l, w, max(2 ** 112, (w ** l) // (1 << 18)))
    if s is None: continue
    for h in range(10, 33):
        for d in range(2, 7):
            if h % d: continue
            for a in range(4, 31):
                for k in range(2, 17):
                    for z in range(a, min(23, a + 10) + 1):
                        key = (h, a, k, z)
                        if key not in cache: cache[key] = sec_ok(h, a, k, z)
                        if not cache[key]: continue
                        if signh(h, d, k, a, z, w, l) > 10_000_000: continue
                        hv = verh(h, d, k, a, l, w, s)
                        if hv > 450: continue
                        b = sigb(h, d, k, a, l)
                        rows.append((gas(b, hv), b, hv, (h, d, k, a, z, w, l, s)))
rows.sort()
print(len(rows), rows[0])
print(min(rows, key=lambda r: r[1]))
```
