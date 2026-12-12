# Universal Minimax Merkle-Multiproof Floor Across All Full Binary Roster Trees and Exact General-`k` Attainment

**Track:** `post-quantum-signatures` (non-formal `research-note`, Goal 3 `k-of-n` threshold committee authentication)
**Extends:** Credited PR #143 (`k-of-n-merkle-committee-dedup`), PR #161 (`sth-202612051946`), PR #172 (`committee-roster-96-uniform`), PR #184 (`roster-helper-99pct`), and PR #213 (`committee-multiproof-extremes`).

## 1. Summary of Results

Prior `k-of-n` committee multiproof records left two worst-case gaps: PR #213 proved `F_max <= 2 - k + sum_{l=1}^{h-1} min(k, 2^{h-l})` on perfect trees (`n = 2^h`) but proved attainment only for `k = 2^m` and excluded non-power-of-two rosters; PR #172 and PR #184 compared `32+64` vs near-halving on `32-of-96` under uniform sampling (mean `37.784` vs `39.185`; 99% budget `44` vs `47`, saving `96` B) without worst-case bounds or all-tree minimax optimality. We close both gaps for all `n >= 2`, `1 <= k <= n`:

1. **Theorem 1 (General-`k` attainment on perfect trees):** `S_rev(h, k) = {bitrev_h(j) : 0 <= j < k}` attains `a_l = min(k, 2^{h-l})` at every level `1 <= l <= h - 1`, hitting PR #213's bound `F*(2^h, k)` for all `1 <= k <= 2^h` (e.g., `85` helpers for `171-of-256`).
2. **Theorem 2 (Universal minimax floor across all `C_{n-1}` full binary trees):** Every full binary tree `T` on `n >= 2` leaves satisfies `F_max(T, k) >= F*(n, k) := min_{r >= 0} ((r - 1)k + ceil(n / 2^r))` and `I_max(T, k) = F_max(T, k) + k - 1 >= F*(n, k) + k - 1`.
3. **Theorem 3 (Simultaneous attainment and `ceil(n/2)` ceiling):** Both the complete binary tree `T_comp(n)` and power-of-two decomposition `T_bin(n)` attain `F_max(T, k) = F*(n, k)` for all `1 <= k <= n`, with global peak `max_k F*(n, k) = ceil(n / 2)`.
4. **Theorem 4 (Exact `4/3` blowup of near-halving at `n = 3 * 2^m`):** For `m >= 1`, `n = 3 * 2^m`, `k = 2^m = n/3`, near-halving `T_bal(n)` hits `2n/3 = (4/3) F*(n, n/3)` on `2^{2^m}` subsets. On `32-of-96`, `32+64` hits the global minimax **`48` (`1,536` B, `79` hashes)** across all `C_95 = 9.450e53` trees vs **`64` (`2,048` B, `95` hashes)** on `2^32` subsets for `T_bal(96)` (`+16` helpers, `+512` B, `+20,480` EIP-7623 floor gas; `5.33x` PR #184's `96` B gap).

## 2. Structural Recursion

In PR #161/#172/#184/#213's cold-cache model, a multiproof for nonempty `S` (`|S| = k >= 1`) in full binary tree `T` sends `F(T, S)` 32-byte helper digests (one per maximal empty subtree with an active parent) and runs `I(T, S)` internal compressions. Setting `F(T, empty) := 1` and `F(leaf, {leaf}) = 0`, any `T = (L, R)` with `S = S_L U S_R` (`k = k_L + k_R >= 1`) satisfies `F((L, R), S) = F(L, S_L) + F(R, S_R)` in all three nonempty cases (`k_L = 0`, `k_R = 0`, or both `>= 1`). Hence `F_max(T, 0) = 1`, `F_max(leaf, 1) = 0`, and for `k >= 1`: `F_max((L, R), k) = max_{k_L + k_R = k} (F_max(L, k_L) + F_max(R, k_R))`. By the same induction, `I(T, S) = F(T, S) + k - 1`.

## 3. Proofs

**Proof of Theorem 1.** On `P_h` (`n = 2^h`), leaves share a height-`l` block iff `floor(x / 2^l)` agrees. For `x = bitrev_h(j)`, dropping `l` low bits yields `floor(bitrev_h(j) / 2^l) = bitrev_{h-l}(j mod 2^{h-l})`. Since `bitrev_{h-l}` is a bijection on `{0, ..., 2^{h-l} - 1}`, as `j` runs over `0 .. k - 1`, `j mod 2^{h-l}` hits exactly `min(k, 2^{h-l})` distinct blocks simultaneously at every `1 <= l <= h - 1`, attaining PR #213's bound `2 - k + sum_{l=1}^{h-1} min(k, 2^{h-l})`. At `k = 2^h` this is `0 = F*(2^h, 2^h)`. For `1 <= k < 2^h` with `m = floor(log_2 k)`, splitting `j = h - l` at `m` gives `(h - 2 - m)k + 2^{m+1}`, which equals `((r* - 1)k + 2^h / 2^{r*})` at `r* = h - m - 1 >= 0`; the forward difference `k - 2^{h-r-1}` is `<= 0` for `r < r*` and `>= 0` for `r >= r*`, so this equals `F*(2^h, k)`. QED.

**Lemma A (Exact max-convolution of `F*`).** For all `a, b >= 1` and `1 <= k <= a + b`,
`max_{k_L + k_R = k, 0 <= k_L <= a, 0 <= k_R <= b} (F*(a, k_L) + F*(b, k_R)) = min_{r >= 0} ((r - 1)k + ceil(a / 2^r) + ceil(b / 2^r))`.
*Proof.* Summing `F*(a, k_L) <= (r - 1)k_L + c_r(a)` and `F*(b, k_R) <= (r - 1)k_R + c_r(b)` (where `c_r(m) := ceil(m / 2^r)`) gives `<=`. For `>=`, set `d_r(m) := c_r(m) - c_{r+1}(m) = floor(c_r(m) / 2)`. Because `c_{r+1}(m) <= c_r(m)`, `r -> d_r(m)` is non-increasing, so `g(r) := (r - 1)k + c_r(a) + c_r(b)` has non-decreasing forward difference `k - (d_r(a) + d_r(b))`. Let `r* >= 0` minimize `g(r)`, and set `l_m := d_{r*}(m)` and `u_m := d_{r*-1}(m)` if `r* >= 1` else `m`. Optimality of `r*` yields `l_a + l_b <= k <= u_a + u_b` (with `0 <= l_m <= u_m <= m`), so integers `k_L in [l_a, u_a]`, `k_R in [l_b, u_b]` satisfy `k_L + k_R = k`. For `m in {a, b}`, `f_m(r) := (r - 1)k_m + c_r(m)` has forward difference `k_m - d_r(m)` (`<= 0` for `r < r*`, `>= 0` for `r >= r*`), so `r*` minimizes both `f_a` and `f_b`: `F*(a, k_L) + F*(b, k_R) = g(r*)`. QED.

**Proof of Theorem 2.** Induction on `T`. Base `n = 1`: `F_max(leaf, 0) = 1 = F*(1, 0)` and `F_max(leaf, 1) = 0 = F*(1, 1)`. For `T = (L, R)` (`n_L + n_R = n`), `F_max(T, 0) = 1 = F*(n, 0)`, and for `1 <= k <= n` Lemma A and `ceil(x) + ceil(y) >= ceil(x + y)` give `F_max(T, k) >= min_{r >= 0} ((r - 1)k + c_r(n_L) + c_r(n_R)) >= F*(n, k)`. QED.

**Lemma B (Power-of-two split).** If `n = a + b` with `b = 2^q` (`q >= 0`) and `1 <= a <= 2^{q+1}`, then `min_{r >= 0} ((r - 1)k + c_r(a) + c_r(b)) = F*(n, k)` for all `1 <= k <= n`.
*Proof.* For `r <= q`, `2^r | b` so `c_r(a) + c_r(b) = c_r(n)`. If `1 <= a <= 2^q`, then `n <= 2^{q+1}`, `c_q(n) = 2`, and `c_r(n) = 1` for `r >= q + 1`; since `(q - 1)k + 2 <= qk + 1 <= (r - 1)k + 1` for `k >= 1`, `F*(n, k)` is attained at some `r <= q`. If `2^q < a <= 2^{q+1}`, then `2^{q+1} < n <= 3 * 2^q < 2^{q+2}`, so `c_{q+1}(a) + c_{q+1}(b) = 1 + 1 = 2 = c_{q+1}(n)`, while for `r >= q + 2`, `c_r(n) = 1` and `qk + 2 <= (q + 1)k + 1 <= (r - 1)k + 1`, so `F*(n, k)` is attained at some `r <= q + 1`. QED.

**Proof of Theorem 3.** In `T_bin(n)` (`b = 2^p < n <= 2^{p+1}`, `1 <= a = n - 2^p <= 2^p`) and `T_comp(n)` (`left = min(2^p, n - 2^{p-1})`, so one child is `2^{p-1}` or `2^p` and the other is `<= 2^p`), every split satisfies Lemma B. Induction via Lemmas A and B gives `F_max(T_comp(n), k) = F_max(T_bin(n), k) = F*(n, k)` for all `1 <= k <= n`. For the global peak, `r = 1` gives `F*(n, k) <= ceil(n/2)`, and at `k = floor(n/2)`: `r = 0` gives `ceil(n/2)`, `r = 1` gives `ceil(n/2)`, and `r >= 2` gives `(r - 1)floor(n/2) + c_r(n) >= floor(n/2) + 1 >= ceil(n/2)`. QED.

**Proof of Theorem 4.** Recursive near-halving on `n = 3 * 2^m` halves `m` times into `2^m` disjoint 3-leaf subtrees `B_i` (`1 + 2`). Lower bound: picking either depth-2 leaf in each `B_i` gives `2^{2^m}` subsets of size `2^m`, each yielding `2` helpers per `B_i` and `0` above, so `F = 2 * 2^m = 2n/3`. Upper bound: `(F_max(B_i, c))_{c=0..3} = (1, 2, 1, 0) <= 1 + c`; inducting upward over `r = 2^j` blocks (`j = 0 .. m`), `F_max(T, 0) = 1 <= r` and `F_max(L, c_L) + F_max(R, c_R) <= (r/2 + c_L) + (r/2 + c_R) = r + c`, so at `j = m, c = 2^m`, `F_max <= 2^m + 2^m = 2n/3`. Since `F*(3 * 2^m, 2^m) = 3 * 2^{m-1} = n/2` (`r = 1`), the ratio is `4/3`. QED.

## 4. Concrete Committee Comparison (`32` B/digest, `40` gas/B EIP-7623 floor)

| `(n, k)` | `F*` (`T_comp`/`T_bin`) | Minimax B / `I*` | `T_bal` Max | `T_bal` B | Penalty (`T_bal - F*`) |
| --- | ---: | ---: | ---: | ---: | --- |
| `32-of-96` (#172/#184) | **48** | `1,536` / `79` | 64 (`2^32`) | `2,048` | `+16` (`+512` B, `+20,480` gas) |
| `64-of-96` | **32** | `1,024` / `95` | 32 | `1,024` | `0` |
| `33-of-100` | **50** | `1,600` / `82` | 64 | `2,048` | `+14` (`+448` B, `+17,920` gas) |
| `67-of-100` | **33** | `1,056` / `99` | 33 | `1,056` | `0` |
| `64-of-192` | **96** | `3,072` / `159` | 128 (`2^64`) | `4,096` | `+32` (`+1,024` B, `+40,960` gas) |
| `67-of-200` | **100** | `3,200` / `166` | 128 | `4,096` | `+28` (`+896` B, `+35,840` gas) |
| `171-of-256` (#213) | **85** | `2,720` / `255` | 85 | `2,720` | `0` (`S_rev(8, 171)`) |
| `128-of-384` | **192** | `6,144` / `319` | 256 (`2^128`) | `8,192` | `+64` (`+2,048` B, `+81,920` gas) |

On `32-of-96`, `32+64` simultaneously minimizes mean (`37.784` vs `39.185`, #172), 99% budget (`44` vs `47`, #184), and worst case (`48` vs `64`, global floor over `C_95 = 9.450e53` trees). On `33-of-100`, `T_comp` and `T_bin` tie at `50` (`C_99 = 2.275e56` trees), while `T_comp` has lower mean (`39.349` vs `39.354`; `40.584` for `T_bal`).

## 5. Scope and Limitations

Non-formal proof and Python 3 verification (no Lean 4.36 bundle). Results cover cold-cache binary Merkle committee multiproof helpers `F(T, S)` and compressions `I(T, S) = F(T, S) + k - 1` on a fixed roster tree `T` (PR #161/#172/#184/#213 model). No new leaf signature encoding, `SPHINCS-` 5-tuple, or security reduction is claimed.

## 6. Reproducible Verification Script (Python 3 stdlib, `< 0.5 s`)

```python
from functools import cache
from itertools import combinations

def f_star(n, k):
    return 1 if k == 0 else min((r - 1) * k + ((n + (1 << r) - 1) >> r) for r in range(n.bit_length() + 2))

def bitrev(x, h):
    r = 0
    for _ in range(h):
        r = (r << 1) | (x & 1); x >>= 1
    return r

def t_comp(n):
    if n == 1: return None
    p = 1 << (n.bit_length() - 1)
    if p == n: return (t_comp(n // 2), t_comp(n // 2))
    left = min(p, n - (p >> 1))
    return (t_comp(left), t_comp(n - left))

def t_bin(n):
    if n == 1: return None
    p = 1 << ((n - 1).bit_length() - 1)
    return (t_bin(n - p), t_comp(p))

def t_bal(n):
    return None if n == 1 else (t_bal(n // 2), t_bal(n - n // 2))

def bounds(tree):
    if tree is None: return 1, [1, 0], [1, 0]
    nL, mnL, mxL = bounds(tree[0]); nR, mnR, mxR = bounds(tree[1]); n = nL + nR
    fmin, fmax = [1] + [n + 1] * n, [1] + [-1] * n
    for kL in range(nL + 1):
        for kR in range(nR + 1):
            k = kL + kR
            if k:
                fmin[k] = min(fmin[k], mnL[kL] + mnR[kR])
                fmax[k] = max(fmax[k], mxL[kL] + mxR[kR])
    return n, fmin, fmax

def paths(tree, p=()):
    return [p] if tree is None else paths(tree[0], p + (0,)) + paths(tree[1], p + (1,))

def direct(ps):
    m = {p[:i] for p in ps for i in range(len(p) + 1)}
    return len({p[:-1] + (1 - p[-1],) for p in m if p} - m)

@cache
def trees(n):
    return (None,) if n == 1 else tuple((L, R) for a in range(1, n // 2 + 1) for L in trees(a) for R in trees(n - a))

# 1. Exhaustive direct-sibling oracle vs DP (n=1..8)
for n in range(1, 9):
    for t in trees(n):
        ps, (_, fmin, fmax) = paths(t), bounds(t)
        for k in range(1, n + 1):
            vals = [direct(s) for s in combinations(ps, k)]
            assert min(vals) == fmin[k] and max(vals) == fmax[k]
# 2. Thm 1: bit-reversal attainment (h=1..9, all 1<=k<=2^h)
for h in range(1, 10):
    n = 1 << h; ps = paths(t_comp(n)); order = [ps[bitrev(j, h)] for j in range(n)]
    for k in range(1, n + 1):
        assert direct(order[:k]) == 2 - k + sum(min(k, 1 << (h - l)) for l in range(1, h)) == f_star(n, k)
# 3. Thms 2-3: all 1,923 unordered trees (n=2..13) + peak ceil(n/2)
for n in range(2, 14):
    for t in trees(n):
        mx = bounds(t)[2]
        assert all(mx[k] >= f_star(n, k) for k in range(1, n + 1))
    assert bounds(t_comp(n))[2][1:] == bounds(t_bin(n))[2][1:] == [f_star(n, k) for k in range(1, n + 1)]
for n in range(2, 129):
    assert max(f_star(n, k) for k in range(1, n + 1)) == (n + 1) // 2
# 4. Thm 4 and concrete committee table
for n, k, opt, bal in [(96,32,48,64),(96,64,32,32),(100,33,50,64),(100,67,33,33),(192,64,96,128),(200,67,100,128),(256,171,85,85),(384,128,192,256)]:
    assert bounds(t_comp(n))[2][k] == bounds(t_bin(n))[2][k] == f_star(n, k) == opt
    assert bounds(t_bal(n))[2][k] == bal
print("ALL CHECKS PASSED")
```
