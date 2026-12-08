# Signature-size floors under the upstream plain `k`-tree FORS predicate: 3,176 bytes at `2^16` and 3,288 bytes at `2^20`

## 1. Summary

Every FORS+C signature-size floor on this ledger (PRs 128 and 131, open; PRs 132, 183 and 187,
merged) is stated under the **compressed** `(k-1)`-tree × `2^-z` predicate of `SECURITY-ANALYSIS.md`; the
PORS+FP rows (PRs 137, 160 and 188) are a different signature family with its own
Octopus/hypergeometric predicate and are not comparable here. The Ethereum Foundation study's own parameter-search model,
`costs.sage` L784-786 of `nconsigny/EVM-SPHINCs-Parameters@00d42449`, uses the **plain `k`-tree**
predicate instead: all `k` FORS trees are counted and the forced-zero bits earn no `2^-z` credit.
For `k >= 2` the plain predicate implies the compressed one, and this track now requires every
record to say which one it uses. The only plain-predicate FORS+C record credited so far is a **gas** floor at `q_s = 2^20`
(155,179, `plain-fors-gas-floor-q20`). No record gives the plain-predicate **signature-size** floor:
PR 131 evaluates the plain FORS sum only as a security audit, and open PR 167 sweeps a `ValidParams`
grid under `ConditionalSec128` with `z` free in `[a, 23]`, a compressed-predicate box.

This note supplies it at both canonical budgets, for FORS+C / WOTS+C with `n = 16`-byte digests,
uniform hypertrees `h = d·u`, the full-word convention `w^l >= 2^128`, expected grinding
`ceil(w^l / nu)`, `signing_hashes <= 10,000,000` and `verifier_hashes <= 450`:

| `q_s` | floor | witness `(d,u,k,a,z,w,l,s)` | bytes | hashes | signer hashes | EIP-7623 gas |
|---|---:|---|---:|---:|---:|---:|
| `2^16` | **3,176 B** | (2,11,7,18,18,20,30,416) | 3,176 | 450 | 8,960,289 | 174,520 |
| `2^20` | **3,288 B** | (2,12,8,16,16,20,30,420) | 3,288 | 449 | 8,713,354 | 176,117 |

Choosing the study's plain predicate instead of the compressed one therefore costs exactly
**+132 bytes at `2^16`** (3,176 vs the credited compressed floor 3,044) and **+32 bytes at `2^20`**
(3,288 vs the compressed witness 3,256). The compressed-predicate attaining rows are not merely
suboptimal in the plain model: neither satisfies it at all -- the credited `3,044 B` row `(h,k,a) =
(13,9,17)` has plain security sum `79.267·2^-128` and PR 187's `3,256 B` row `(22,8,16)` has
`31.013·2^-128`, both above `1`; likewise the open FORS+C candidates of PR 131, `3,144 B` and
`3,108 B` at `2^16`, score only `127.37` and `124.80` bits under plain FORS.

## 2. The predicate

The statement is the credited `forsPlain` of `plain-fors-gas-floor-q20`, definition for definition,
with `z = a` (the cheapest forced-zero count, since the plain security sum does not depend on `z`):

```
a <= z, 2^128 <= w^l, 0 < words(w,l,s),
  average(q, 2^-(d*u), fun r => (1-(1-2^-a)^r)^k) * 2^128 <= 1,
  bytes  = 32 + 16*((k-1)*(a+1) + d*u + d*l) + 4*d,
  hashes = 2 + d*u + (k-1)*(a+1) + d*((w-1)*l - s + 2),
  signing = d*(2^u*(l*w+2) - 1 + ceil(w^l/words(w,l,s)))
            + (k-1)*(3*2^a - 1) + 1 + 2*2^z,
  gas = max(40*bytes, 16*bytes + round(36117.58 + 194.204*(hashes+1))),
```

where `words(w,l,s)` is the exact number of `x in [0,w-1]^l` with `sum x_i = s`, and `average` is
`sum_r C(q,r) p^r (1-p)^(q-r) f(r)`.

## 3. Why the enumeration is exhaustive

Let a feasible tuple be given. Then:

1. `z >= a` and `signing >= 2*2^z` give `2^a <= 5·10^6`, so **`a <= 22`**. `k = 0` forces
   `average = 1` and fails, so `k >= 1`.
2. `signing >= (k-1)(3·2^a - 1) + 1` gives `k-1 <= 10^7/(3·2^a-1)`, and
   `hashes >= 2 + (k-1)(a+1)` gives `(k-1)(a+1) <= 448`.
3. `words(w,l,s) > 0` forces `s <= (w-1)l`. Put `t = (w-1)l - s >= 0`. Then
   `hashes = 2 + d·u + n + d(t+2) <= 450` with `n = (k-1)(a+1)`, so **`t <= 445`** and
   `d·u + n <= 448`. Since `t < w` makes the digit cap inactive, for `w > t` we have
   `words(w,l,s) = words(w,l,t) = C(t+l-1, l-1)`; only `w <= t` needs the bounded recurrence.
   (Larger `t` lowers `signing` and raises `hashes`; the search takes the largest feasible `t`,
   which is optimal for deciding feasibility.)
4. `w^l >= 2^128` gives `w >= 2^(128/l) >= 2`, and `signing >= d·2^u·(l·w+2) - 1` gives
   `w <= (10^7/(d·2^u) - 2)/l`.
5. For the floor: `bytes < X` implies `32 + 16(n + d·u + d·l) + 4d < X`, hence
   `n + d·u + d·l <= floor((X-36)/16)`. At `X = 3,176` this is 196, at `X = 3,288` it is 203.

These bounds define a finite box in `(a,k,h=d·u,d,l,w,t)`; the script below enumerates it and
reports **every** feasible tuple inside it. After the exact security test on `(h,k,a)`, the search
visits 33,816 leaf candidates `(a,k,h,d,l,w)` with `n + d·u + d·l <= 196` at `q_s = 2^16` and
exactly **one** is feasible (bytes 3,176); at `q_s = 2^20` it visits 9,510 leaves with
`n + d·u + d·l <= 204` and exactly **one** is feasible (bytes 3,288). Leaves whose `(h,k,a)` fails
the security sum cannot be feasible and are discarded before `(d,l,w)` is enumerated.
Feasibility of `(h,k,a)` is decided by the exact security sum, evaluated in 60-digit decimal
arithmetic (the same routine reproduces a credited row whose independent 120-digit check is quoted
at a 0.28-bit margin, see §4).

## 4. Witnesses and validation

The `2^16` row: `h = 22`, `n = 6·19 = 114`, `d·l = 60`, so `bytes = 32 + 16·196 + 8 = 3,176`;
`hashes = 2+22+114+2·156 = 450`; `20^30 = 2^129.66 >= 2^128`, `words(20,30,416) = words(20,30,154) =
1,715,759,823,006,067,398,129,413,394,251,205`, `grind = 625,812`, `signing = 8,960,289`. The security
sum is `0.12870·2^-128` (margin 2.96 bits). The `2^20` row: `bytes = 32+16·203+8 = 3,288`,
`hashes = 449`, `words(20,30,420) = words(20,30,150) = 944,177,510,669,571,351,051,502,766,093,234`,
`grind = 1,137,225`, `signing = 8,713,354`, security sum `0.82134·2^-128` (margin 0.283 bits).

Validation before any new value was trusted, using the same `avg`, `words` and `row` routines:

* with the compressed exponent `k-1` and the `2^z` credit in place of the plain exponent `k`, the
  search reproduces the credited compressed `2^16` lower bound `3,044 B` (`fors-byte-floor-q16`,
  PR 183) with the same caps, at `(d,u,k,a,w,l) = (1,13,9,17,18,31)`;
* `row` reproduces the credited plain `2^20` gas row `(3,800 B, 299 hashes, 155,179 gas, 9,202,786
  signer hashes)` at `(d,u,k,a,z,w,l,s) = (2,12,8,16,16,7,46,201)`, whose security margin
  `0.28395` bits matches that record's independent 120-digit check;
* `row` reproduces PR 187's compressed `2^20` row `(3,256 B, 441 hashes, 9,555,062 signer hashes,
  174,052 gas)` at `(2,11,8,16,20,20,30,423)` exactly.

## 5. Reproduction

```python
from decimal import Decimal as D, getcontext
from math import comb, log2
getcontext().prec = 60
CS, CH = 10**7, 450

def avg(q, h, k, a):                      # plain k-tree occupancy sum, p = 2^-h
    p = D(1)/D(2**h); b = 1 - D(1)/D(2**a); m = (1-p)**q; r0 = p/(1-p)
    u, s, mx, rm = D(1), D(0), m, int(q*p)
    for r in range(q+1):
        if r: m = m*D(q-r+1)/D(r)*r0; u = u*b
        s += m*(1-u)**k
        if m > mx: mx = m
        if r > rm+20 and m < mx*D('1e-80'): break
    return s

def words(w, l, t):                       # #{x in [0,w-1]^l : sum x = t}
    if t < 0 or t > (w-1)*l: return 0
    if w > t: return comb(t+l-1, l-1)
    row = [1]+[0]*t
    for _ in range(l):
        pre = [0]*(t+2)
        for i, v in enumerate(row): pre[i+1] = pre[i]+v
        row = [pre[i+1]-pre[max(0,i-w+1)] for i in range(t+1)]
    return row[t]

def row(d, u, k, a, w, l, t):             # z = a, target s = (w-1)l - t
    c = words(w, l, t)
    if c <= 0: return None
    gr = (w**l + c - 1)//c; n = (k-1)*(a+1)
    by = 32 + 16*(n + d*u + d*l) + 4*d
    hs = 2 + d*u + n + d*(t+2)
    sg = d*(2**u*(l*w+2) - 1 + gr) + (k-1)*(3*2**a - 1) + 1 + 2*2**a
    gs = max(40*by, 16*by + (361175811518324500+1942041884816754*(hs+1)+5000000000000)//10**13)
    return by, hs, sg, gs

def wlo(l):
    w = max(2, int(2**(128.0/l)))
    while w**l < 2**128: w += 1
    while w > 2 and (w-1)**l >= 2**128: w -= 1
    return w

def feasible(q, PB):
    B, out = (16 if q == 65536 else 20), []
    for a in range(1, 23):
        for k in range(1, min(CH//(a+1), CS//(3*2**a-1)) + 2):
            n = (k-1)*(a+1)
            if n + 2 > PB: break
            for h in range(1, PB-n):
                if k*log2(1 + 2.0**(h+a-B)) < 128 - 1e-9: continue
                if avg(q, h, k, a)*D(2)**128 > 1: continue
                for d in range(1, h+1):
                    if h % d: continue
                    u = h//d
                    if n + h + d > PB: break
                    for l in range(1, (PB-n-h)//d + 1):
                        lo, base = wlo(l), CS//(d*2**u)
                        if base <= 2: break
                        hi = (base-2)//l
                        if hi < lo or 2+h+n+2*d > CH: continue
                        tm = (CH-2-h-n)//d - 2
                        ws = [lo] if (lo > tm or lo > 446) else range(lo, min(446, hi)+1)
                        for w in ws:
                            t = min(tm, (w-1)*l); r = row(d, u, k, a, w, l, t)
                            if r and r[1] <= CH and r[2] <= CS:
                                out.append((r[0], d, u, k, a, w, l, t) + r[1:])
    return out

for q, PB in ((65536, 196), (1048576, 204)):
    rows = feasible(q, PB)
    print(q, 'feasible tuples in box:', rows)
```

The two calls print a single row each: `(3176, 2,11,7,18,20,30,154, 450, 8960289, 174520)` and
`(3288, 2,12,8,16,20,30,150, 449, 8713354, 176117)` for `q_s = 2^16` and `2^20`.

## 6. Scope and limits

This is a computation inside the study's stated predicate and cost model, not a Lean proof, not a
security reduction, and not a statement about EVM execution. `words`, the byte/hash/signer formulas
and the calibrated gas are the credited definitions; the only new content is the plain-predicate
size axis and the exhaustive search over it. Uniform hypertrees `h = d·u` and the FORS+C family with
`k-1` opened trees only; PORS+FP and split-height hypertrees are different predicates. The
`<= 450` verifier-hash and `<= 10^7` signer-hash caps are this track's benchmark box, not
`costs.sage` constants. Nothing here is claimed at budgets other than `2^16` and `2^20`.

## 7. Sources

* `nconsigny/EVM-SPHINCs-Parameters@00d42449`, `costs.sage` L784-786 (plain `k`-tree predicate) and
  L110-165 (EIP-7623 calldata-floor gas).
* `nconsigny/SPHINCs-@213a5539`, `docs/SECURITY-ANALYSIS.md` §3 (compressed `(k-1)`-tree predicate).
* Credited `fors-byte-floor-q16` (PR 183): compressed `2^16` floor 3,044 B, and the `fors`/`forsPlain`
  definitions and word-count/cost formulas reused here.
* Credited `plain-fors-gas-floor-q20` (PR 176): the plain-predicate gas floor 155,179 at `2^20` and
  the row used above as the model validation.
* Merged PR 187: compressed `2^16` attainment 3,044 B and `2^20` witness 3,256 B. Merged PR 132:
  compressed 3,204 B witness. Credited PRs 157/162/166: compressed-predicate gas floors (context only).
* Open PR 167 and open PR 131: finite-grid `ValidParams` and FORS+C correction notes, both in
  compressed-predicate boxes; neither states a plain-predicate floor.
