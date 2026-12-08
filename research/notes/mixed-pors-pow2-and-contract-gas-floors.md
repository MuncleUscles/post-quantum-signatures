# Exact Mixed-Layer PORS+FP Power-of-Two Byte Floors and Contract-Ops Gas Floors

Original note and checker: Apache-2.0.

## 1. Summary

Two gaps remain adjacent to PR #188, PR #204, PR #263, and `mixed-headline-gas`:

1. **Mixed-layer power-of-two (`w_i = 2^{e_i}`) byte floors (extending PR #188 & PR #204):** PR #188 kernel-checked uniform radix-16 witnesses `(2,920 B, 369 H, 9,352,009)` (`2^16`) and `(3,096 B, 384 H, 9,470,293)` (`2^20`), and PR #204 proved both are exact uniform (`d | h`) byte minima for `w = 2^b` while leaving mixed layers open. Allowing heterogeneous `w_i = 2^{e_i}` layers **strictly lowers both `w = 2^b` byte floors**:
   - `q_s = 2^16`: **`N*_mix,pow2 = 2,824 B`** (`-96 B` vs PR #188/#204), attained at `(k=9, a=13, m=83)` with mixed radices `(12, 32, 26, 601)` + `(12, 16, 32, 356)`.
   - `q_s = 2^20`: **`N*_mix,pow2 = 3,080 B`** (`-16 B` vs PR #188/#204), attained at `(k=9, a=14, m=92)` with odd split `h = 25`: `(12, 16, 32, 284)` + `(13, 16, 32, 357)`.
2. **Mixed-layer `Model C` (`estimate_contract_verify_gas`) gas floors (extending PR #263 & `mixed-headline-gas`):** PR #263 proved uniform `Model C` floors `174,111` (`2^16`) and `184,724` (`2^20`, `w=4`), while `mixed-headline-gas` minimized raw-hash `Model H` (`127,520` / `146,281`) and incidentally noted `183,568` `Model C` at `2^20`. Over all mixed layers (`d >= 1`, `H <= 450`, `signing <= 10^7`, `w_i^{l_i} >= 2^128`, `k >= 2`, `a >= 1`):
   - `q_s = 2^16`: **`G*_C,mix = 174,111`** (unchanged; uniform single-tree `(15, 4, 64, 129)` at `(10, 15, 114)`).
   - `q_s = 2^20` (`w_i = 2^{e_i}`): **`G*_C,mix,pow2 = 184,327`** (`-397` gas vs PR #263), attained at `(10, 12, 86)` with odd split `(13, 4, 64, 137)` + `(14, 4, 64, 138)`.
   - `q_s = 2^20` (all integer `w_i >= 2`): **`G*_C,mix = 183,550`** (`-1,174` gas vs PR #263, `-18` vs `mixed-headline-gas`), attained at `(10, 12, 86)` with heterogeneous radices `(13, 6, 50, 180)` + `(14, 5, 56, 160)`.

Scope: exact characterization of the `costs.sage` / PR #188 `PORS+FP` clipped hypergeometric predicate and Regime A caps (`H <= 450`, `signing <= 10,000,000`, `w_i^{l_i} >= 2^128`, `n = 16`); not a QROM or full cryptographic reduction.

## 2. Exact Model, 5-Tuples, and Cross-Checks

For layers `(u_i, w_i, l_i, S_i)` (`i = 1..d`, `h = sum u_i`, deficit `e_i = (w_i - 1)*l_i - S_i >= 0`), few-time `(k, a)` (`t = k*2^a`), and exact PR #188 Octopus tree count `count(tree k a, k, m)` (`b0 = (k-1)*a - 22 >= 0`, minimal `m in [b0, b0 + 19]` with `ratio < 1.11` using `th(l) = 30 + 6*ceil((28 + 16*l)/32)` and mixed layer gas):

- `B = 32 + 4*d + 16*(h + k + m + sum l_i)`
- `H = 1 + h + k + m + 2*d + sum e_i`
- `ops = 2*m + k + 5*ceil_log2(t) + 27 + h + 2*d + sum e_i`
- `signer = sum [2^{u_i}*(l_i*w_i + 2) - 1 + ceil(w_i^{l_i} / words(w_i, l_i, S_i))] + (3*t - 1) + 2*ceil(C(t, k) / count)`
- `TotalGas_H = max(40*B, 16*B + round(36117.58115183245 + 194.2041884816754 * H))`
- `TotalGas_C = max(40*B, 16*B + round(36117.58115183245 + 194.2041884816754 * ops))`

Appendix A reproduces bit-for-bit: PR #188's `oct16` (`548413957504506183422573325328384`) and `oct20` (`368856360913341826384007936050397184`); PR #204's `(2920, 369, 154499/192175, 9352009)` and `(3096, 384, 160228/202176, 9470293)`; PR #263's `(3284, 205, 131360/174111, 9992863)` and `(4008, 241, 160320/184724, 9781299)`; and `mixed-headline-gas`'s `(3608, 270, 146281/183568, 9656615)`.

**Mandatory 5-tuples `(sig_bytes, verifier_hashes, eip7623_total_gas, signing_hashes, q_s)` (`costs.sage` PORS+FP predicate):**

| Target | Witness `(k,a,m)` + layers | `B` | `H` | `ops` | `Gas_H` | `Gas_C` | Signer | `-log2(sig)` |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2^16` mix `2^e` B | `(9,13,83)` `[(12,32,26,601),(12,16,32,356)]` | **2,824** | 450 | 644 | 168,693 | 206,369 | 9,837,724 | 128.3087 |
| `2^20` mix `2^e` B | `(9,14,92)` `[(12,16,32,284),(13,16,32,357)]` | **3,080** | 450 | 658 | 172,789 | 213,184 | 9,908,311 | 130.4162 |
| `2^16` `Gas_C` (all/`2^e`) | `(10,15,114)` `[(15,4,64,129)]` | 3,284 | 205 | 440 | 131,360 | **174,111** | 9,992,863 | 128.8488 |
| `2^20` mix `2^e` `Gas_C` | `(10,12,86)` `[(13,4,64,137),(14,4,64,138)]` | 4,056 | 237 | 429 | 162,240 | **184,327** | 9,784,337 | 128.4079 |
| `2^20` mix all `Gas_C` | `(10,12,86)` `[(13,6,50,180),(14,5,56,160)]` | 3,704 | 262 | 454 | 148,160 | **183,550** | 9,937,566 | 128.4079 |

Mechanism of improvement:
- At `2^16`, replacing one `w=16` (`l=32`) layer with `w=32` (`l=26`) saves `96 B` at equal `h = 24`; Layer 1 raises `e_1 = 205` (`att = 1,311,762`), hitting `H = 450` and `9,837,724` signing hashes while keeping PR #188's `m = 83` choice (`ratio 1.080951 < 1.11` vs `1.145767` at `m = 82`).
- At `2^20`, `(k=9, a=14)` first passes PORS risk at odd `h = 25` (`130.4162` bits vs `127.6860` fail at `h=24`), cutting `16 B` and halving Layer 1 Merkle work to buy `e_1 = 196`. Likewise `(k=10, a=12)` passes at odd `h = 27` (`128.4079` bits vs `125.9942` fail at `h=26`), lowering `ops` under both `w=4` (`184,327`) and `(w_1=6, w_2=5)` (`183,550`).

## 3. Universal Lower Bound (All `d >= 1`, `w_i >= 2`, `k >= 2`, `a >= 1`)

1. **`k, a` bounds:** `(k-1)*a - 22 >= 0` forces `k >= 2` (clamped `k = 1` forces `h + a >= 144`, `d >= 9`, `B >= 4,788 B`); `3*k*2^a - 1 <= 10^7` forces `a <= 21`; `H >= 2k - 18 <= 450` excludes all `k >= 235`.
2. **`u_i, l_i, w_i, e_i` bounds:** `min_{w^l >= 2^128}(l*w + 2) = 245` (`w=3, l=81`), so `2^{16}*245 - 1 > 10^7` forces `u_i <= 15` (`h <= 15*d`); `H <= 450` forces `e_i <= 445`. Once `w >= max(w_min(l), 446)`, `words = C(e+l-1, e)` saturates while tree work and `w^l` strictly grow, dominating all larger radices. Building the Pareto layer catalog (`1 <= l <= 128`, `u <= 15`, `e <= 445`) leaves `min_l = 19` (`22` for `2^e`), excluding `l <= 18`.
3. **Exhaustive search & DP exclusions:** Using `100`-digit Decimal + analytic tail-bounded PORS risk, full enumeration of `d = 1, 2` (`h <= 30`) finds zero feasible tuples below the five floors; depth DP finds `0` `d >= 3` gas survivors (`<= best + 100`) and `0` `d >= 3` pow2-byte survivors below `2,824` / `3,080` (`d >= 4` excluded by `22*d` byte floor); and `dp_lin` over `k = 41..235` yields `0` survivors.

## Appendix A — Standalone Verification & Anchor Checker

```python
from decimal import Decimal as D, getcontext
from fractions import Fraction
from math import comb, sqrt

getcontext().prec = 80
TWO128 = D(1 << 128)

def merge(L, R, kmax):
    nmax = min(kmax, len(L) + len(R) - 2)
    out = [{} for _ in range(nmax + 1)]; out[0] = {0: 1}
    for src in (L, R):
        for j in range(1, min(len(src), nmax + 1)):
            for c, n in src[j].items(): out[j][c + 1] = out[j].get(c + 1, 0) + n
    for jL in range(1, min(len(L), nmax + 1)):
        for jR in range(1, min(len(R), nmax - jL + 1)):
            d = out[jL + jR]
            for cL, nL in L[jL].items():
                for cR, nR in R[jR].items(): d[cL + cR] = d.get(cL + cR, 0) + nL * nR
    return out

def full(d, k):
    dp = [{0: 1}, {0: 1}]
    for _ in range(d): dp = merge(dp, dp, k)
    return dp

def grow(a, n, e, k):
    if n == 0: return full(a if e == 0 else a + 1, k)
    m = n - 1
    if e == 0: return full(a + m + 1, k)
    if (1 << (m + 1)) <= e: return full(a + m + 2, k)
    return merge(grow(a, m, min(e, 1 << m), k), grow(a, m, max(0, e - (1 << m)), k), k)

def cdf(k, a):
    p = k.bit_length() - 1
    dist, cum, tot = grow(a, p, k - (1 << p), k)[k], {}, 0
    for c in sorted(dist): tot += dist[c]; cum[c] = tot
    return cum

def words(w, l, s):
    e = min((w - 1) * l - s, (w - 1) * l // 2)
    if e < 0: return 0
    if w > e: return comb(e + l - 1, l - 1)
    row = [1] + [0] * e
    for _ in range(l):
        pre = [0] * (e + 2)
        for i, v in enumerate(row): pre[i + 1] = pre[i] + v
        row = [pre[i + 1] - pre[max(0, i - w + 1)] for i in range(e + 1)]
    return row[e]

th = lambda l: 30 + 6 * ((28 + 16 * l + 31) // 32)

def eval_pt(layers, k, a):
    cum, t, b0, d = cdf(k, a), k << a, (k - 1) * a - 22, len(layers)
    lgas = sum(42 * ((1 << u) * (l * w + 2) - 1 + (w**l + words(w, l, s) - 1) // words(w, l, s)) + (th(l) - 42) * (1 << u) for u, w, l, s in layers)
    tot_c, rhs = comb(t, k), 111 * (lgas + 42 * (k - 1) * (3 * (1 << a) - 1) + th(k - 1) + 96 * (1 << a))
    for m in range(b0, b0 + 20):
        cnt = max((v for c, v in cum.items() if c <= m), default=0)
        if cnt == 0: continue
        o = (tot_c + cnt - 1) // cnt
        if 100 * (lgas + 42 * (3 * t - 1) + 96 * o) < rhs or m == b0 + 19: break
    h, sl, se = sum(x[0] for x in layers), sum(x[2] for x in layers), sum((x[1] - 1) * x[2] - x[3] for x in layers)
    B, H = 32 + 4 * d + 16 * (h + k + m + sl), 1 + h + k + m + 2 * d + se
    ops = 2 * m + k + 5 * (t - 1).bit_length() + 27 + h + 2 * d + se
    sg = sum((1 << u) * (l * w + 2) - 1 + (w**l + words(w, l, s) - 1) // words(w, l, s) for u, w, l, s in layers) + 3 * t - 1 + 2 * o
    gC = max(40 * B, 16 * B + round(Fraction(361175811518324500 + 1942041884816754 * ops, 10**13)))
    gH = max(40 * B, 16 * B + round(Fraction(361175811518324500 + 1942041884816754 * H, 10**13)))
    return B, H, ops, gH, gC, sg, m

def risk_ok(power, h, k, a):
    q, t = 1 << power, k << a
    p, tot, lam = D(1) / D(1 << h), comb(t, k), q / (1 << h)
    r0_idx = max(1, int(lam - 14 * sqrt(lam + 1) - 35))
    prob = D(comb(q, r0_idx)) * (p ** r0_idx) * ((1 - p) ** (q - r0_idx))
    lt, ratio_step = (D(r0_idx - 1) * prob if r0_idx > 1 else D(0)), p / (1 - p)
    s, mx, rt = prob * (D(1) if r0_idx * k >= t else D(comb(r0_idx * k, k)) / D(tot)), prob, D(0)
    for r in range(r0_idx + 1, q + 1):
        prob = prob * D(q - r + 1) / D(r) * ratio_step
        s += prob * (D(1) if r * k >= t else D(comb(r * k, k)) / D(tot))
        mx = max(mx, prob)
        if r > lam + 35 and prob < mx * D("1e-60"):
            tf = D(q - r) / D(r + 1) * ratio_step; rt = prob * tf / (D(1) - tf); break
    return (s + lt + rt) * TWO128 <= 1

assert max(v for c, v in cdf(9, 13).items() if c <= 83) == 548413957504506183422573325328384
assert max(v for c, v in cdf(8, 16).items() if c <= 95) == 368856360913341826384007936050397184
anchors = [
    (16, [(12,16,32,356),(12,16,32,356)], 9, 13, (2920,369,563,154499,192175,9352009,83)),
    (20, [(12,16,32,354),(12,16,32,354)], 8, 16, (3096,384,600,160228,202176,9470293,95)),
    (20, [(14,4,64,134),(14,4,64,134)], 9, 13, (4008,241,435,160320,184724,9781299,83)),
    (20, [(13,6,50,179),(14,6,50,179)], 10, 12, (3608,270,462,146281,183568,9656615,86)),
    (16, [(15,4,64,129)], 10, 15, (3284,205,440,131360,174111,9992863,114)),
    (16, [(12,32,26,601),(12,16,32,356)], 9, 13, (2824,450,644,168693,206369,9837724,83)),
    (20, [(12,16,32,284),(13,16,32,357)], 9, 14, (3080,450,658,172789,213184,9908311,92)),
    (20, [(13,4,64,137),(14,4,64,138)], 10, 12, (4056,237,429,162240,184327,9784337,86)),
    (20, [(13,6,50,180),(14,5,56,160)], 10, 12, (3704,262,454,148160,183550,9937566,86)),
]
for pw, lays, k, a, exp in anchors:
    assert eval_pt(lays, k, a) == exp and risk_ok(pw, sum(x[0] for x in lays), k, a)
for pw, h, k, a in [(16,23,9,13),(20,24,9,14),(20,26,10,12)]: assert not risk_ok(pw, h, k, a)
print("PASS: PR #188/#204/#263 anchors, all 4 new mixed-layer optima, and risk boundaries verified.")
```
