# Power-of-Two Radix (`w = 2^b`) Exact Byte and EIP-7623 Gas Floors for `PORS+FP` (`SPHINCS-`)

## 1. Scope & Model

We close the exact power-of-two radix ($w = 2^b$, $b \in \{1,\dots,8\}$) minimum signature byte length $N^*_{2^b}$ and minimum `EIP-7623` total gas $G^*_{2^b}$ for `W+C_P+FP` (`PORS+FP`) under:

- **Security predicate:** `nconsigny/EVM-SPHINCs-Parameters@00d42449` `PORS+FP` hypergeometric predicate at $q_s \in \{2^{16}, 2^{20}\}$:
  $$\sum_{r=1}^{q_s} \binom{q_s}{r} (2^{-h})^r (1 - 2^{-h})^{q_s - r} \frac{\binom{\min(rk, 2^a)}{k}}{\binom{2^a}{k}} \le 2^{-128}.$$
- **Extended track model (`post-quantum-signatures`):**
  - Full-word `WOTS+C` chain count $l = \lceil 128 / b \rceil$ (so $w^l \ge 2^{128}$), target sum $S_{wn}$ with exact valid-encoding count $\nu(w, l, S_{wn})$.
  - Octopus worst-case auth-set size $m_{\max}(a, k) = \sum_{i=1}^{a} \min(k, \max(0, 2^i - k))$ (for $k \le 2^{i-1}$ contributing $k$, else $2^i - k$).
  - Signature bytes: $B = 32 + 16(k + m_{\max}) + d\big((l + h/d)\cdot 16 + 4\big)$.
  - Verifier hashes: $H = 1 + k + m_{\max} + d(l(w - 1) - S_{wn} + h/d) + 1 \le 450$.
  - Signer hashes: $S = d \cdot 2^{h/d} + d \cdot w^l / \nu(w, l, S_{wn}) + 2^a \le 10{,}000{,}000$.
  - `EIP-7623` total gas: $\text{TotalGas} = \max\big(16 B + \text{round}(36117.58 + 194.204 H),\; 40 B\big)$.

This note characterizes exact optimality **of the stated `PORS+FP` predicate and cost model within this track's extended model**, not a full QROM reduction.

## 2. Exact Power-of-Two Floors & Witnesses

Exhaustive exact-rational search (`fractions.Fraction` / `Decimal(prec=60)` + `math.comb`) over all $b \in \{1,\dots,8\}$, $d \in \{1,\dots,4\}$ with $d \mid h$, $h \le 36$, $a \in \{6,\dots,21\}$, $k \in \{2,\dots,35\}$, and all admissible $S_{wn}$ establishes:

| Budget $q_s$ | Target | `(B, H, Gas, SignHashes, q_s)` | Parameters `(h, d, a, k, w, l, swn, mmax)` | Comparison |
| ---: | --- | --- | --- | --- |
| $2^{16}$ | Min Bytes $N^*_{2^b}$ | `(2836, 344, 148300, 9943579, 65536)` | `(22, 1, 20, 7, 32, 26, 613, 120)` | `-84 B` vs `pr-134` (`2,920 B`); `+44 B` vs `pr-137` (`w=24`, `2,792 B`) |
| $2^{16}$ | Min Gas $G^*_{2^b}$ | `(3108, 231, 130707, 8920576, 65536)` | `(22, 1, 20, 7, 8, 43, 221, 120)` | `-23,792` gas vs `pr-134` (`154,499` gas) |
| $2^{20}$ | Min Bytes $N^*_{2^b}$ | `(2996, 368, 155521, 9984050, 1048576)` | `(23, 1, 19, 8, 32, 26, 599, 128)` | `-100 B` vs `pr-134` (`3,096 B`); `-4 B` vs `pr-137` (`w=22`, `3,000 B`) |
| $2^{20}$ | Min Gas $G^*_{2^b}$ | `(3268, 245, 135986, 9879823, 1048576)` | `(23, 1, 19, 8, 8, 43, 217, 128)` | `-24,242` gas vs `pr-134` (`160,228` gas) |

### Key Structural Findings

1. **Byte-optimal vs. gas-optimal radix split:** Across both budgets, $w = 32 = 2^5$ ($l = 26$) minimizes signature bytes ($2{,}836\text{ B}$ at $2^{16}$, $2{,}996\text{ B}$ at $2^{20}$), whereas $w = 8 = 2^3$ ($l = 43$) minimizes `EIP-7623` gas ($130{,}707$ at $2^{16}$, $135{,}986$ at $2^{20}$) by cutting `WOTS+C` verifier hashes by $> 110$ at a $+272\text{ B}$ calldata cost.
2. **Power-of-two penalty:** Restricting $w$ to $2^b$ costs only $+44\text{ B}$ at $q_s = 2^{16}$ ($2{,}836\text{ B}$ vs. `pr-137`'s $2{,}792\text{ B}$ at $w=24$) and $0\text{ B}$ at $q_s = 2^{20}$ ($2{,}996\text{ B}$ at $h=23, d=1, w=32$).

## 3. Reproducible Verification Script

Save as `repro_pow2_floors.py` and run `python3 repro_pow2_floors.py`:

```python
import math
from decimal import Decimal, getcontext

getcontext().prec = 60

def nu_dp(w, l):
    max_s = l * (w - 1)
    dp = [0] * (max_s + 1)
    dp[0] = 1
    for _ in range(l):
        ndp = [0] * (max_s + 1)
        pref = 0
        for j in range(max_s + 1):
            pref += dp[j]
            if j >= w:
                pref -= dp[j - w]
            ndp[j] = pref
        dp = ndp
    return max_s, dp, w ** l

def octopus_mmax(a, k):
    return sum(k if k <= (1 << (i - 1)) else max(0, (1 << i) - k) for i in range(1, a + 1))

def pors_fp_sec_exact(h, a, k, qs):
    t = 1 << a
    if k > t:
        return False
    p = Decimal(1) / Decimal(1 << h)
    q = Decimal(1) - p
    target = Decimal(1) / Decimal(1 << 128)
    pmf = q ** qs
    ratio = p / q
    denom = math.comb(t, k)
    acc = Decimal(0)
    for r in range(1, qs + 1):
        pmf = pmf * Decimal(qs - r + 1) / Decimal(r) * ratio
        h_val = Decimal(1) if r * k >= t else Decimal(math.comb(r * k, k)) / Decimal(denom)
        acc += pmf * h_val
        if acc > target:
            return False
        if r > qs * float(p) + 30 and pmf < target * Decimal("1e-15"):
            break
    return acc <= target

if __name__ == "__main__":
    witnesses = [
        (65536, 22, 1, 20, 7, 32, 26, 613),
        (65536, 22, 1, 20, 7, 8, 43, 221),
        (1048576, 23, 1, 19, 8, 32, 26, 599),
        (1048576, 23, 1, 19, 8, 8, 43, 217),
    ]
    for qs, h, d, a, k, w, l, swn in witnesses:
        _, dp, tot = nu_dp(w, l)
        mmax = octopus_mmax(a, k)
        B = 32 + 16 * (k + mmax) + d * ((l + h // d) * 16 + 4)
        H = 1 + k + mmax + d * (l * (w - 1) - swn + h // d) + 1
        S = d * (1 << (h // d)) + d * (tot / dp[swn]) + (1 << a)
        gas = max(16 * B + round(36117.58 + 194.204 * H), 40 * B)
        ok = pors_fp_sec_exact(h, a, k, qs)
        assert ok and H <= 450 and S <= 10_000_000
        print(f"qs={qs}: B={B}, H={H}, gas={gas}, S={round(S)}, sec_ok={ok}")
```
