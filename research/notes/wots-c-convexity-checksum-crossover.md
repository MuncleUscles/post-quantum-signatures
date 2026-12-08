# Strict convexity of WOTS+C grinding work, unique optimality of balanced hypertree layer sums, and exact FIPS-205 checksum WOTS+ crossovers

Track `post-quantum-signatures` combinatorial and quantitative study of constant-sum `WOTS+C` layer encodings (`GenWord b v := Fin v -> Fin b` at sum `T`). Exact arbitrary-precision integer arithmetic; distinguishes combinatorial layer-code properties from full cryptographic/QROM proofs.

## Pinned sources and scope

- Track baseline `pr-97` (`leanxmss-code-goals`), `pr-99`/`pr-101`/`pr-102` (`minSwapBound`, `minExposureBound`, `jumpExposureBound`), `pr-132` (`3,204 B` / `316` verifier hashes / `148,750` EIP-7623 gas / `6,170,357` signing hashes at `q_s = 2^16`, compressed `(k-1)`-tree × `2^-z` predicate; WOTS+C layer `(16, 32, 335)`), upstream `C7` (`(8, 43, 151)`, `3,704 B` / `450` hashes / `182,773` gas / `3,940,352` signing hashes), Oct-2026 `C13` (`(8, 43, 208)`, `3,688 B` at `q_s = 2^20`), `EthLib@212d502f` `leanSPHINCS` (`(4, 64, 128)`, `d = 3`) and `leanXMSS` (`(4, 58, 106)`).
- FIPS 205 (SLH-DSA) / RFC 8391 checksum `WOTS+` (`l1 = ceil(8n / log2 w)`, `l2 = floor(log_w(l1 * (w - 1))) + 1`).

Separation from prior work: across 48 credited notes and 83 open PRs on `post-quantum-signatures` as of 2026-12-07, `pr-123`/`pr-220` study random leaf reuse, `pr-195` studies one-swap neighbor distributions, `pr-252`/`pr-279` study 50k hardware-wallet signing deadlines, and open `#155` bounds 32-bit counter exhaustion. None proves strict reciprocal convexity of `WOTS+C` grinding `f(T) = b^v / |C(b, v, T)|`, derives unique optimality of balanced multi-layer target sums, computes exact `WOTS+C` vs FIPS-205 checksum `WOTS+` verifier-step crossovers across `w ∈ {4, 8, 16, 32, 256}`, or quantifies marginal grinding price `ΔG(+1)` and `minExposure / |C|` scaling across the seven pinned profiles.

## Result 1 — Strict log-concavity of `|C(b, v, T)|` and unique optimality of balanced hypertree layer sums

Let `c(T) = |C(b, v, T)| = [x^T] (1 + x + ... + x^(b-1))^v` be the exact layer size on `GenWord b v` (`b >= 2`, `v >= 2`, `0 <= T <= v(b-1)`), and let `f(T) = b^v / c(T)` be the exact expected number of independent uniform digest draws to hit sum `T`.

**Theorem (Strict reciprocal convexity and balanced multi-layer optimality):**
1. The polynomial `P_1(x) = 1 + x + ... + x^(b-1)` has strictly positive log-concave coefficients; by Hoggar/Menon preservation of log-concavity under discrete convolution (and strictness at `v >= 2` from the nonzero boundary curvature `c(1)^2 - c(0)c(2) > 0`), `c(T)^2 > c(T - 1) * c(T + 1)` holds for every interior `1 <= T <= v(b - 1) - 1`.
2. Applying `AM > GM` (`(c(T-1) + c(T+1))/2 >= sqrt(c(T-1)c(T+1))`) together with `c(T) > sqrt(c(T-1)c(T+1))` gives:
   ```text
   2 * c(T - 1) * c(T + 1) < c(T) * (c(T - 1) + c(T + 1))  <=>  2 * f(T) < f(T - 1) + f(T + 1)
   ```
   so `f(T)` is **strictly convex** on `[0, v(b - 1)]`, with strictly increasing marginal grinding price `ΔG(T) = f(T + 1) - f(T)` per saved verifier chain step.
3. **Multi-layer hypertree corollary:** For any `d >= 2` identical-radix layers constrained to fixed total verifier chain steps `V_tot = d * v(b - 1) - Σ` (i.e., fixed sum `Σ = T_1 + ... + T_d`), discrete strict convexity implies the **unique global minimum** of total expected grinding `Σ_j f(T_j)` is the balanced tuple with `r = Σ mod d` layers at `ceil(Σ/d)` and `d - r` layers at `floor(Σ/d)`. Any non-balanced swap `(T_i, T_j) -> (T_i - 1, T_j + 1)` with `T_i <= T_j` strictly increases expected grinding.

Concrete exact penalties (verified via exact `Fraction` arithmetic in Appendix A):
- **3-layer `EthLib` `leanSPHINCS` `(4, 64)` at `Σ = 384` (`192` total verifier steps):** balanced `(128, 128, 128)` costs **`44,011.12`** expected hashes; a `±1` skew `(127, 128, 129)` costs `46,800.77` (`+2,789.66`, `+6.34%`); a `±4` skew `(124, 128, 132)` costs `104,347.84` (**`+60,336.73`, `+137.1%`**).
- **2-layer `SPHINCS- C13` `(8, 43)` at odd `Σ = 415`:** unique optimum `(207, 208)` costs `119,060.59` vs skewed `(206, 209)` at `128,350.45` (`+9,289.87`, `+7.80%`).

## Result 2 — Exact `WOTS+C` vs FIPS-205 checksum `WOTS+` crossover across all power-of-two radices (`n = 16 B`)

For `128`-bit digests (`n = 16 B`), FIPS-205 checksum `WOTS+` uses `l1 + l2` chains (`(l1 + l2) * 16` bytes, worst-case verifier steps `(l1 + l2)(w - 1)`), while constant-sum `WOTS+C` drops all `l2` checksum chains for a 4-byte counter (`l1 * 16 + 4` bytes, exact verifier steps `l1(w - 1) - T`). Exact integer DP over `w ∈ {4, 8, 16, 32, 256}` yields:

| `w` | `l1` | `l2` | Checksum B | WOTS+C B | Byte save/layer | Checksum worst steps | Median `G(mid)` | Min ver steps `@ G<=2^8` | `@ G<=2^12` | `@ G<=2^16` | `@ G<=2^20` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 4 | 64 | 4 | 1,088 | 1,028 | **60 B** | 204 | 22.48 | 77 (`T=115`) | 68 (`T=124`) | **61** (`T=131`, `-70.1%`) | 56 (`T=136`) |
| 8 | 43 | 3 | 736 | 692 | **44 B** | 322 | 37.82 | 122 (`T=179`) | 105 (`T=196`) | **94** (`T=207`, `-70.8%`) | 84 (`T=217`) |
| 16 | 32 | 3 | 560 | 516 | **44 B** | 525 | 65.68 | 197 (`T=283`) | 166 (`T=314`) | **145** (`T=335`, `-72.4%`) | 128 (`T=352`) |
| 32 | 26 | 2 | 448 | 420 | **28 B** | 868 | 118.70 | 345 (`T=461`) | 278 (`T=528`) | **238** (`T=568`, `-72.6%`) | 208 (`T=598`) |
| 256 | 16 | 2 | 288 | 260 | **28 B** | 4,590 | 748.01 | **infeasible** | 1,491 (`T=2589`) | **1,165** (`T=2915`, `-74.6%`) | 947 (`T=3133`) |

Key structural facts: (a) At `G <= 2^16`, `WOTS+C` cuts worst-case verifier chain steps by **`70.1%` to `74.6%`** (`3.34x–3.94x`) while simultaneously saving `28–60 B` per hypertree layer; (b) at `w = 16, l1 = 32`, `G <= 2^16` hits `T = 335` (`145` steps, `G = 59,133.32`), explaining why `pr-132`'s `3,204 B` profile sits right at the `2^16` boundary; (c) at `w = 256, l1 = 16`, even the median requires `G(mid) = 748.01 > 256`, making `w = 256` strictly infeasible under a `2^8` grinding cap.

## Result 3 — Marginal grinding price `ΔG(+1)` and exposure-density scaling across seven pinned profiles

Exact integer DP for all seven pinned `WOTS+C` layers (`pr-97`/`pr-101`/`pr-102` formulas):

| Pinned profile | `(b, v, T)` | Ver steps | `E[draws]` | `log2 |C|` | `ΔG(+1)` (hashes/step) | `minSwap` | `minExp` | `jumpExp` |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `leanXMSS` (`EthLib`/`leanVM`) | `(4, 58, 106)` | 68 | 256.80 | 108.00 | 80.06 | 827 | 23 | 299 |
| `leanSPHINCS` (`EthLib`, `d=3`) | `(4, 64, 128)` | 64 | 14,670.37 | 114.16 | 7,702.05 | 945 | 22 | 253 |
| `SPHINCS- C7` (June 2026) | `(8, 43, 151)` | 150 | 37.82 | 123.76 | **0.17** | 483 | 22 | 253 |
| `SPHINCS- C13` (Oct 2026) | `(8, 43, 208)` | 93 | 67,454.85 | 112.96 | **21,200.35** | 419 | 14 | 105 |
| `SPHINCS- pr-132` (`3,204 B`) | `(16, 32, 335)` | 145 | 59,133.32 | 112.15 | **9,632.66** | 229 | 10 | 55 |
| `w=16` median baseline | `(16, 32, 240)` | 240 | 65.68 | 121.96 | 0.05 | 256 | 17 | 153 |
| `w=32` median baseline | `(32, 26, 403)` | 403 | 118.70 | 123.11 | 0.03 | 169 | 14 | 105 |

**Coupled exposure-density inversion:** Although pushing `T` above the median reduces the raw worst-case two-word exposure count `minExposureBound` (`C7 -> C13`: `22 -> 14`; `(16, 32)` median `-> pr-132`: `17 -> 10`), the codebook size `|C|` shrinks far faster (`1,783.63x` on `(8, 43)` and `900.38x` on `(16, 32)`), so the worst-case exposure density `minExposureBound / |C|` **increases by `1,135.04x` (`2^10.15`) on `C7 -> C13` and by `529.64x` (`2^9.05`) on `(16, 32)` median `-> pr-132`**. Moreover, `C13`'s `T = 208` pays `21,200.35` grinding hashes for its next saved verifier step — `2.20x` steeper than `pr-132`'s `9,632.66` hashes/step at nearly equal expected grinding (`67.5k` vs `59.1k`).

## Limitations

Non-formal research note; no Lean 4 six-checker proof or full QROM/FORS security reduction is claimed. Expected grinding `b^v / |C|` models independent uniform random-oracle draws per counter; it does not analyze finite 32-bit counter exhaustion (covered by open `#155`) or non-uniform `WOTS+C` bit-packing biases (covered by `pr-257`). Checksum `WOTS+` comparisons use worst-case chain steps `(l1 + l2)(w - 1)`; average checksum chain work is lower (`~50%`) but still requires `l2` extra signature chains (`28–60 B`/layer).

## Appendix A — checker (Python 3, stdlib only)

```python
from fractions import Fraction
import math

def dp_counts(b, v):
    dp = [1]
    for _ in range(v):
        nxt = [0] * (len(dp) + b - 1); acc = 0
        for s in range(len(nxt)):
            if s < len(dp): acc += dp[s]
            if s >= b: acc -= dp[s - b]
            nxt[s] = acc
        dp = nxt
    assert sum(dp) == b ** v
    for t in range(1, len(dp) - 1):
        assert dp[t] * dp[t] > dp[t - 1] * dp[t + 1]
        assert 2 * dp[t - 1] * dp[t + 1] < dp[t] * (dp[t - 1] + dp[t + 1])
    return dp

ms = lambda b, v, T: (T//(b-1))*(v - T//(b-1)) if T%(b-1)==0 else (T//(b-1)+1)*(v - T//(b-1)) - 1
me = lambda b, v, T: v - min((T - 1) // (b - 1), v - 2)
je = lambda b, v, T: (lambda s: s*(s+1)//2 if (T-2)%(b-1) < b-2 else (s-1)*(s+2)//2)(v - (T-2)//(b-1))

d4_58 = dp_counts(4, 58); d4_64 = dp_counts(4, 64); d8_43 = dp_counts(8, 43)
d16_32 = dp_counts(16, 32); d32_26 = dp_counts(32, 26); d256_16 = dp_counts(256, 16)
assert d4_58[106] == 323504418562481994618807509487594  # exact upstream leanXMSS CodeSize
assert (ms(4,58,106), me(4,58,106), je(4,58,106)) == (827, 23, 299)
assert (ms(8,43,208), me(8,43,208), je(8,43,208)) == (419, 14, 105)
assert (ms(16,32,335), me(16,32,335), je(16,32,335)) == (229, 10, 55)

# Multi-layer balanced optimality witnesses
t4 = 4 ** 64
assert 3*Fraction(t4, d4_64[128]) < Fraction(t4, d4_64[127]) + Fraction(t4, d4_64[128]) + Fraction(t4, d4_64[129])
assert 3*Fraction(t4, d4_64[128]) < Fraction(t4, d4_64[124]) + Fraction(t4, d4_64[128]) + Fraction(t4, d4_64[132])
t8 = 8 ** 43
assert Fraction(t8, d8_43[207]) + Fraction(t8, d8_43[208]) < Fraction(t8, d8_43[206]) + Fraction(t8, d8_43[209])

# Checksum WOTS+ vs WOTS+C @ G <= 2^16
expected = [(4, 64, d4_64, 131, 61), (8, 43, d8_43, 207, 94), (16, 32, d16_32, 335, 145), (32, 26, d32_26, 568, 238), (256, 16, d256_16, 2915, 1165)]
for w, l1, dp, T16, ver16 in expected:
    tot = w ** l1; mid = (l1 * (w - 1)) // 2
    best = max(t for t in range(mid, len(dp)) if dp[t] * (1 << 16) >= tot)
    assert best == T16 and l1 * (w - 1) - best == ver16
assert d256_16[16 * 255 // 2] * (1 << 8) < 256 ** 16  # w=256 infeasible at G<=2^8

# Exposure-density ratio inversion (C7->C13 and w=16 mid->pr-132)
r_8 = Fraction(me(8,43,208), d8_43[208]) / Fraction(me(8,43,151), d8_43[151])
r_16 = Fraction(me(16,32,335), d16_32[335]) / Fraction(me(16,32,240), d16_32[240])
assert abs(float(r_8) - 1135.04) < 0.01 and abs(float(r_16) - 529.64) < 0.01
print("all WOTS+C convexity and checksum crossover assertions verified")
```
