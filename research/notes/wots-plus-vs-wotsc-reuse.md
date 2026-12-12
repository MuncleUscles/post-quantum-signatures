# Worst-Case vs. Average-Case Two-Time Reuse Inversion Between RFC 8391 / FIPS 205 WOTS+ and Constant-Sum WOTS+C

## 1. Claim

Constant-sum `WOTS+C` (`ePrint 2025/055`, `leanXMSS`, `SPHINCS-`) dominates `RFC 8391 / FIPS 205 WOTS+` on 1-time verifier work and chain count (`PR #185`). Under two-time key reuse (`r = 2`), the security ordering exhibits a **two-sided inversion**:

1. **Worst-case 2-time exposure (`min |Exp(x, x')| = 2` vs. `PR #101`):** For every radix `w >= 2` and message length `l_1 >= 2` (`l_2 = floor(log_w(l_1(w - 1))) + 1 >= 2`), `WOTS+` has **minimum 2-time exposure `min_{x != x'} |Exp(x, x')| = 2` (zero unseen messages)**, attained at `m_1 = (0, w-1, ..., w-1)` and `m_2 = (1, w-2, w-1, ..., w-1)`. Base-`w` checksum carries break monotonicity. By contrast, `PR #101` proves constant-sum `WOTS+C` `(w, v, T)` always exposes `>= v - min(floor((T - 1)/(w - 1)), v - 2)` codewords (`19` to `69` across 128-bit layers; `>= 17` unseen).
2. **Random-digest 2-time reuse (`p_2` and `alpha * p_2` vs. `PR #220`):** Under uniform random digests (`PR #220` ROM exposure model), `WOTS+` flips to being far weaker because `alpha = 1` and data chains are unconstrained except through a `<= 4`-digit checksum:
   - **Exact `w = 2`:** `WOTS+ (2,128,8)` gives `p_2 = 2^-28.9032` vs. `PR #185` `WOTS+C (2,132,64)` at `2^-33.3482` (`alpha*p_2 = 2^-37.2857`). At 256-bit, `WOTS+ (2,256,9)` gives `2^-56.6346` vs. `WOTS+C (2,261,123)` at `2^-63.5431` (`alpha*p_2 = 2^-68.5040`).
   - **Exact 2D-NTT/CRT lower & data upper bounds (`w = 4, 16`):**
     - `WOTS+ (4,64,4)`: `p_2 in [2^-32.2447, 2^-22.7932]` (`~2^-27.5340` over 200k conditional draws), vs. `leanSPHINCS (4,64,128)` at `p_2 = 2^-40.516`, `alpha*p_2 = 2^-54.356` (`PR #220`).
     - `SLH-DSA-128 (16,32,3)`: `p_2 in [2^-25.7608, 2^-16.6470]` (`~2^-18.3672` sampled, `alpha = 1`), `10.9` to `29.5` bits worse than `C7 (8,43,151)` (`2^-36.671`), `leanSPHINCS` (`2^-54.356`), and `leanXMSS` (`2^-55.246`).
     - `SLH-DSA-256 (16,64,3)`: `p_2 in [2^-51.3106, 2^-33.2941]` (`~2^-35.3873` sampled), dropping below 128-bit `WOTS+C` under two-time reuse.

## 2. Proof of Minimum Exposure `|Exp(x, x')| = 2`

In `RFC 8391` / `FIPS 205` `WOTS+`, `m in {0..w-1}^{l_1}` has checksum `C(m) = l_1(w - 1) - sum m_i` in base `w`: `l_2 = floor(log_w(l_1(w - 1))) + 1` digits `c_j = floor(C(m)/w^j) mod w`. When `w >= 2, l_1 >= 2`, `l_1(w - 1) >= w`, so `l_2 >= 2`. Vector `z` is in `Exp(m_1, m_2)` iff `m(z)_i >= min(m_1,i, m_2,i)` for all `i < l_1` and `c(z)_j >= min(c(m_1)_j, c(m_2)_j)` for all `j < l_2`.

Take `m_1 = (0, w-1, w-1, ..., w-1)` and `m_2 = (1, w-2, w-1, ..., w-1)` (`m_1 != m_2`). Both have `C = w - 1`, so `c(m_1) = c(m_2) = (w - 1, 0, ..., 0)`. Data dominance `z_data >= (0, w-2, w-1, ..., w-1)` allows only four vectors: `m_1`, `m_2`, `z_low = (0, w-2, w-1, ..., w-1)` (`C = w`, `c_0 = 0 < w - 1` via carry), and `z_high = (1, w-1, w-1, ..., w-1)` (`C = w - 2`, `c_0 = w - 2 < w - 1`). Thus `Exp(m_1, m_2) = {m_1, m_2}` and `|Exp| = 2`. QED.

## 3. Two-Time Exposure Comparison

No `SPHINCS-` signature profile is proposed, so the 5-tuple rule does not apply.

| Layer | `min\|Exp\|` | Exact `p_2` / Sandwich (`log2`) | Sampled | `alpha*p_2` (`log2`) | Ref |
| --- | ---: | ---: | ---: | ---: | --- |
| `WOTS+ (2,128,8)` | 2 | `-28.9032` (exact) | — | `-28.9032` | Here |
| `WOTS+C (2,132,64)` | 69 | `-33.3482` (exact) | — | `-37.2857` | Here, #185 |
| `WOTS+ (2,256,9)` | 2 | `-56.6346` (exact) | — | `-56.6346` | Here |
| `WOTS+C (2,261,123)` | 139 | `-63.5431` (exact) | — | `-68.5040` | Here, #185 |
| `WOTS+ (4,64,4)` | 2 | `[-32.2447, -22.7932]` | `-27.5340` | `[-32.2447, -22.7932]` | Here |
| `WOTS+C leanSPHINCS` | 22 | `-40.516` (exact) | — | `-54.356` | #101, #220 |
| `WOTS+ SLH-DSA-128` | 2 | `[-25.7608, -16.6470]` | `-18.3672` | `[-25.7608, -16.6470]` | Here |
| `WOTS+C C7 (8,43,151)` | 22 | `-31.430` (exact) | — | `-36.671` | #101, #220 |
| `WOTS+C leanXMSS` | 23 | `-35.242` (exact) | — | `-55.246` | #101, #220 |
| `WOTS+ SLH-DSA-256` | 2 | `[-51.3106, -33.2941]` | `-35.3873` | `[-51.3106, -33.2941]` | Here |

## 4. Prior Art Separation and Limitations

Disjoint from all PORS+FP floor records (`PR #188`, `PR #204`, `PR #210`, `PR #276`), this note compares `WOTS+` vs. `WOTS+C` under key reuse, extending `PR #185`, contrasting `PR #101`, and complementing `PR #220`.

**Limitations.** Models ROM uniform-digest chain exposure on a reused key, not a full EUF-CMA or QROM reduction, and claims no flaw in non-reused `FIPS 205 SLH-DSA`. Exact `w = 4, 16` bounds are two-sided intervals; point estimates use `200,000` conditional samples; `mu_2` and `r >= 3` remain open.

## 5. Reproduce

Python 3.10+ stdlib (~43s). Prints `PASS 8b8ba48e9d3f39cc5e3a3e9140a330f5da77a4d5a6f4550dfe6822e06f647e76`.

```python
import hashlib, json, random
from itertools import product
from math import comb, log2

def l2_len(w, l1):
    mx, l2, p = l1 * (w - 1), 1, w
    while p <= mx: l2 += 1; p *= w
    return l2

def enc(m, w, l2):
    C, c = sum(w - 1 - d for d in m), []
    for _ in range(l2): c.append(C % w); C //= w
    return tuple(m) + tuple(c)

def check_min2(w, l1):
    l2 = l2_len(w, l1); assert l2 >= 2
    x, xp = (0,) + (w - 1,) * (l1 - 1), (1, w - 2) + (w - 1,) * (l1 - 2)
    mn = [min(a, b) for a, b in zip(enc(x, w, l2), enc(xp, w, l2))]
    cands = [x, xp, (0, w - 2) + (w - 1,) * (l1 - 2), (1,) + (w - 1,) * (l1 - 1)]
    assert [c for c in cands if all(u >= v for u, v in zip(enc(c, w, l2), mn))] == [x, xp]
    return l2

def exact_w2_wp(l1, l2):
    tot = 0
    for n11 in range(l1 + 1):
        rem, cn11, D = l1 - n11, comb(l1, n11), [0] * (l1 + 1)
        for n10 in range(rem + 1):
            w1 = comb(rem, n10)
            for n01 in range(rem - n10 + 1): D[(rem - n10) & (rem - n01)] += w1 * comb(rem - n10, n01)
        for k in range(rem + 1):
            cz, s_d = rem - k, 0; sub = cz
            while True:
                s_d += D[sub]
                if sub == 0: break
                sub = (sub - 1) & cz
            tot += cn11 * comb(rem, k) * s_d
    return tot, 1 << (3 * l1)

def exact_w2_wc(v, T):
    L = comb(v, T)
    return sum(comb(v, n) * comb(v - n, T - n)**2 * comb(v - T, T - n) for n in range(max(0, 2 * T - v), T + 1)), L

p2_data = lambda w, l1: (sum(m * (2 * m - 1) for m in range(1, w + 1))**l1, w**(3 * l1))

def ntt_primes(cnt, mp2):
    step, res, k = 1 << mp2, [], (1 << 30) // (1 << mp2) + 1
    while len(res) < cnt:
        p = k * step + 1; d, s, ok = p - 1, 0, True
        while d % 2 == 0: d //= 2; s += 1
        for a in (2, 3, 5, 7, 11, 13, 17, 19, 23):
            x = pow(a, d, p)
            if x in (1, p - 1): continue
            for _ in range(s - 1):
                x = (x * x) % p
                if x == p - 1: break
            else: ok = False; break
        if ok:
            phi, facs, tmp, f = p - 1, [], p - 1, 2
            while f * f <= tmp:
                if tmp % f == 0:
                    facs.append(f)
                    while tmp % f == 0: tmp //= f
                f += 1
            if tmp > 1: facs.append(tmp)
            for g in range(2, 100):
                if all(pow(g, phi // fc, p) != 1 for fc in facs): res.append((p, g)); break
        k += 1
    return res

def ntt(a, inv, mod, wl, rev):
    n = len(a)
    for i in range(n):
        if i < rev[i]: a[i], a[rev[i]] = a[rev[i]], a[i]
    L, idx = 2, 0
    while L <= n:
        w1, half = wl[idx], L >> 1
        for i in range(0, n, L):
            w = 1
            for j in range(i, i + half):
                u, v = a[j], (a[j + half] * w) % mod
                a[j], a[j + half], w = (u + v) % mod, (u - v) % mod, (w * w1) % mod
        L <<= 1; idx += 1
    if inv:
        ni = pow(n, mod - 2, mod)
        for i in range(n): a[i] = (a[i] * ni) % mod

def exact_c1_2d(w, l1, l2):
    M, sz = l1 * (w - 1), 1
    while sz <= M: sz <<= 1
    vp = [(s1, szi) for s1 in range(M + 1) for szi in range(M + 1)
          if all((((M - szi) // w**j) % w) >= (((M - s1) // w**j) % w) for j in range(l2))]
    sb = sum(m * (2 * m - 1) for m in range(1, w + 1))
    primes = ntt_primes((int(l1 * log2(sb)) + 33) // 30, sz.bit_length())
    rev = [0] * sz
    for i in range(sz): rev[i] = (rev[i >> 1] >> 1) | ((i & 1) << (sz.bit_length() - 2))
    bg = [[0] * sz for _ in range(sz)]
    for a in range(w):
        for b in range(w):
            for c in range(min(a, b), w): bg[a][c] += 1
    res, mods = [], []
    for mod, root in primes:
        wf = [pow(root, (mod - 1) // (1 << k), mod) for k in range(1, sz.bit_length())]
        wi = [pow(x, mod - 2, mod) for x in wf]
        g = [r[:] for r in bg]
        for r in range(sz): ntt(g[r], False, mod, wf, rev)
        for c in range(sz):
            col = [g[r][c] for r in range(sz)]; ntt(col, False, mod, wf, rev)
            for r in range(sz): g[r][c] = pow(col[r], l1, mod)
        for r in range(sz): ntt(g[r], True, mod, wi, rev)
        for c in range(sz):
            col = [g[r][c] for r in range(sz)]; ntt(col, True, mod, wi, rev)
            for r in range(sz): g[r][c] = col[r]
        res.append(sum(g[s1][szi] for s1, szi in vp) % mod); mods.append(mod)
    P, ans = 1, 0
    for m in mods: P *= m
    for r, m in zip(res, mods): Mi = P // m; ans = (ans + r * Mi * pow(Mi, m - 2, m)) % P
    return ans, w**(3 * l1)

def exact_eq_1d(w, l1):
    sh = w - 1; p1 = [0] * (2 * sh + 1)
    for a in range(w):
        for b in range(w):
            for c in range(min(a, b), w): p1[c - a + sh] += 1
    res = [1]
    for _ in range(l1):
        nxt = [0] * (len(res) + 2 * sh)
        for i, rv in enumerate(res):
            if rv:
                for j, pv in enumerate(p1): nxt[i + j] += rv * pv
        res = nxt
    return res[l1 * sh], w**(3 * l1)

def imp_sample(w, l1, l2, N=200000):
    val = [(a, b, c) for a in range(w) for b in range(w) for c in range(w) if c >= min(a, b)]
    dn, dd = p2_data(w, l1); M, rng, hits = l1 * (w - 1), random.Random(42), 0
    for _ in range(N):
        s1 = s2 = sz = 0
        for _ in range(l1): a, b, c = rng.choice(val); s1 += a; s2 += b; sz += c
        c1, c2, cz = M - s1, M - s2, M - sz
        if all(((cz // w**j) % w) >= min((c1 // w**j) % w, (c2 // w**j) % w) for j in range(l2)): hits += 1
    return (dn / dd) * (hits / N), hits

w2t = [enc(m, 2, 3) for m in product(range(2), repeat=4)]
assert sum(sum(1 for z in w2t if all(u >= min(a, b) for u, a, b in zip(z, x, y))) for x in w2t for y in w2t) == exact_w2_wp(4, 3)[0]
wc6 = [w for w in product(range(2), repeat=6) if sum(w) == 3]
assert sum(sum(1 for z in wc6 if all(u >= min(a, b) for u, a, b in zip(z, x, y))) for x in wc6 for y in wc6) == exact_w2_wc(6, 3)[0]
w4t = [enc(m, 4, 2) for m in product(range(4), repeat=3)]
assert sum(1 for x in w4t for y in w4t for z in w4t if all(z[i] >= min(x[i], y[i]) for i in range(3)) and all(z[3+j] >= x[3+j] for j in range(2))) == exact_c1_2d(4, 3, 2)[0]
out = {f"witness_{w}_{l1}": check_min2(w, l1) for w, l1 in [(2, 128), (2, 256), (4, 64), (16, 32), (16, 64)]}
for l1, l2 in [(128, 8), (256, 9)]: n, d = exact_w2_wp(l1, l2); out[f"wp_w2_{l1}"] = [str(n), round(log2(n / d), 6)]
for v, T in [(132, 64), (136, 55), (261, 123), (265, 112)]: n, L = exact_w2_wc(v, T); p2 = n / L**3; out[f"wc_w2_{v}_{T}"] = [round(log2(p2), 6), round(log2(L / 2**v * p2), 6)]
for w, l1, l2 in [(4, 64, 4), (16, 32, 3)]:
    ln, ld = exact_c1_2d(w, l1, l2); un, ud = p2_data(w, l1); pm, _ = imp_sample(w, l1, l2)
    out[f"wp_{w}_{l1}_{l2}"] = [round(log2(ln / ld), 6), round(log2(pm), 6), round(log2(un / ud), 6)]
un, ud = p2_data(16, 64); en, ed = exact_eq_1d(16, 64); pm, _ = imp_sample(16, 64, 3)
out["wp_16_64_3"] = [round(log2(en / ed), 6), round(log2(pm), 6), round(log2(un / ud), 6)]
print("PASS", hashlib.sha256(json.dumps(out, sort_keys=True).encode()).hexdigest())
```
