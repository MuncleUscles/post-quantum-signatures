# Exact distribution of one-swap neighbour counts over uniform constant-sum WOTS+C codewords

For a codeword `x` of `GenWord b v` with digit sum `T`, write `S(x)` for the
number of one-swap neighbours `|genSwapPairs x|`: ordered pairs `(i, j)` with
`i != j`, `0 < x_i` and `x_j + 1 < b`. The sharp minimum of `S` is known
(827 at leanXMSS, pr-99). This note gives the **exact full distribution** of
`S` over uniformly random codewords at the three pinned parameter sets. The
typical codeword has far more one-swap neighbours than the minimum: the mean
exceeds the minimum by a factor 2.18 at leanXMSS, 2.19 at leanSPHINCS and
2.88 at C13, while the minimum itself is attained by a vanishing fraction of
codewords (about 6e-13 at leanXMSS).

## The profile lemma

Let `a_k` be the number of positions of `x` holding digit `k`. Then `S(x)`
depends only on the profile `a = (a_0, ..., a_{b-1})`:

```
S(a) = (#{i : x_i >= 1}) * (#{j : x_j <= b-2}) - #{i : 1 <= x_i <= b-2}
```

Indeed, a pair `(i, j)` with `i != j` is counted exactly when `x_i >= 1`
and `x_j <= b-2`; the product counts all such pairs including the diagonal
`i = j`, and the diagonal pairs counted are precisely those with
`1 <= x_i <= b-2`, which must be subtracted. Equivalently,
`S(a) = (v - a_0)(v - a_{b-1}) - (v - a_0 - a_{b-1})`, so `S` depends only on
the two extreme digit counts `a_0` and `a_{b-1}`. The number of codewords with a
given profile is the multinomial `v! / prod_k a_k!`. Summing multinomial
weights over **all** profiles gives the exact histogram of `S`: no sampling,
no search, no uncovered cases. The number of profiles is small (390, 374 and
1,089,264 at the three parameter sets), so the whole computation is exact
integer arithmetic.

## Results

`N` is the exact codeword count; `mean` and `var` are exact rationals (decimal
shown); `p50/p90/p99/p999` are the smallest values whose cumulative count
reaches that fraction of `N`.

| set | N | profiles | distinct S | min (count) | max (count) | mean | var | p50 | p90 | p99 | p999 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| leanXMSS (4,58,106) | 323504418562481994618807509487594 | 390 | 342 | 827 (202382215832127240) | 3306 (52179482355) | 1799.4053 | 25032.11 | 1796 | 2007 | 2189 | 2301 |
| leanSPHINCS (4,64,128) | 23195210617839120199658819909693679 | 374 | 360 | 945 (1767643865751234240) | 4032 (1) | 2069.4247 | 31172.44 | 2061 | 2303 | 2499 | 2643 |
| C13 (8,43,151) | 17995353684060931035998317367737524608 | 1089264 | 206 | 483 (23145088600920) | 1806 (102377184072927635142231184953966) | 1390.4162 | 10776.20 | 1402 | 1524 | 1641 | 1682 |

Attaining profiles (digit counts `a_0..a_{b-1}`): the leanXMSS minimum is
attained only by `(22,1,0,35)`; its maximum only by `(0,10,48,0)`. The
leanSPHINCS maximum is attained by the single codeword `(0,0,64,0)` (every
digit 2). The C13 minimum is attained only by `(21,0,0,0,1,0,0,21)`.

Exact means as fractions: leanXMSS
`176078516807243510905494833836116/97853726122952811439445707649`,
leanSPHINCS
`16000246886231283333965119872724267008/7731736872613040066552939969897893`,
C13
`3548075964468900054253591847218639047/2551808520144771842881213466780704`.

## Validation (all checked before reporting)

1. **Total count:** the summed multinomial weights equal the known codeword
   counts; at leanXMSS the total is exactly
   `323504418562481994618807509487594` (EthLib `CodeSize.lean`). The same
   totals were recomputed independently as the coefficient of `X^T` in
   `(1 + X + ... + X^(b-1))^v`.
2. **Minimum:** the computed minima equal the universal `minSwapBound`
   formula of pr-99 at all three sets (827, 945, 483).
3. **Brute-force oracle:** on small `(b, v, T)` the profile histogram was
   compared against direct enumeration of every codeword and every swap pair;
   they agree exactly (see the reproduction block).

## Interpretation

The one-swap neighbour count is the tightness-attack surface of the
constant-sum layer: the specification draft used the loose per-codeword count
`36 * 22 = 792`, while the sharp minimum is 827. The distribution shows the
minimum is the exception, not the rule: half of all leanXMSS codewords have
at least 1796 one-swap neighbours, and only 1% exceed 2189. Any tightness
argument that charges only the minimum therefore understates the typical
attack surface by more than a factor of two. This is a statement about the
combinatorial code only; it is not a forgery-probability bound (that is the
pair-exposure question of open PR #123, not addressed here).

## Limitations

Uniform codewords only; no statement about the grinding distribution that
produces codewords in practice. No forgery probability, no security bound,
no statement about non-constant-sum encodings (RFC 8391 / FIPS 205 checksum
chains are outside this family). The distribution is exact for the three
pinned parameter sets; the method applies to any `(b, v, T)` but no other
set was computed.

## Reproduction

Run the Python 3 block below (standard library only; about 3 minutes,
dominated by the C13 profile enumeration). It verifies the profile lemma
against brute force on small cases, then recomputes all three histograms and
asserts every number in the table above, including both validation anchors.

```python
from collections import Counter
from fractions import Fraction
from itertools import product
from math import comb, factorial

def swap_count(x, b):
    return sum(1 for i, xi in enumerate(x) for j, xj in enumerate(x)
               if i != j and xi > 0 and xj + 1 < b)

def profiles(b, v, T):
    out = []
    def rec(k, rem_v, rem_T, cur):
        if k == b - 1:
            if rem_T == k * rem_v and rem_v >= 0:
                out.append(tuple(cur + [rem_v]))
            return
        for c in range(rem_v + 1):
            if k * c > rem_T:
                break
            rec(k + 1, rem_v - c, rem_T - k * c, cur + [c])
    rec(0, v, T, [])
    return out

def swap_of_profile(a, b):
    return sum(a[1:]) * sum(a[:b - 1]) - sum(a[1:b - 1])

def multinomial(v, a):
    r = factorial(v)
    for c in a:
        r //= factorial(c)
    return r

def coeff_total(b, v, T):  # coefficient of X^T in (1+X+...+X^(b-1))^v
    poly = [1]
    for _ in range(v):
        new = [0] * (len(poly) + b - 1)
        s = 0
        for i in range(len(new)):
            s += poly[i] if i < len(poly) else 0
            if i - b >= 0:
                s -= poly[i - b]
            new[i] = s
        poly = new
    return poly[T]

def min_swap_bound(b, v, T):
    q, r = divmod(T, b - 1)
    return q * (v - q) if r == 0 else (q + 1) * (v - q) - 1

# oracle: brute force on small cases
for (b, v, T) in [(3, 5, 6), (4, 5, 7), (4, 6, 9), (3, 6, 8)]:
    brute = Counter(swap_count(x, b) for x in product(range(b), repeat=v)
                    if sum(x) == T)
    hist = Counter()
    for a in profiles(b, v, T):
        hist[swap_of_profile(a, b)] += multinomial(v, a)
    assert hist == brute, (b, v, T)

EXPECTED = {
    (4, 58, 106): dict(N=323504418562481994618807509487594, mn=827, mx=3306,
        mn_count=202382215832127240, mx_count=52179482355,
        mean=Fraction(176078516807243510905494833836116,
                      97853726122952811439445707649),
        quant={Fraction(1, 2): 1796, Fraction(9, 10): 2007,
               Fraction(99, 100): 2189, Fraction(999, 1000): 2301}),
    (4, 64, 128): dict(N=23195210617839120199658819909693679, mn=945, mx=4032,
        mn_count=1767643865751234240, mx_count=1,
        mean=Fraction(16000246886231283333965119872724267008,
                      7731736872613040066552939969897893),
        quant={Fraction(1, 2): 2061, Fraction(9, 10): 2303,
               Fraction(99, 100): 2499, Fraction(999, 1000): 2643}),
    (8, 43, 151): dict(N=17995353684060931035998317367737524608, mn=483, mx=1806,
        mn_count=23145088600920, mx_count=102377184072927635142231184953966,
        mean=Fraction(3548075964468900054253591847218639047,
                      2551808520144771842881213466780704),
        quant={Fraction(1, 2): 1402, Fraction(9, 10): 1524,
               Fraction(99, 100): 1641, Fraction(999, 1000): 1682}),
}
for (b, v, T), e in EXPECTED.items():
    hist, total = Counter(), 0
    for a in profiles(b, v, T):
        w = multinomial(v, a)
        hist[swap_of_profile(a, b)] += w
        total += w
    assert total == e['N'] == coeff_total(b, v, T)
    assert min(hist) == e['mn'] == min_swap_bound(b, v, T)
    assert max(hist) == e['mx']
    assert hist[e['mn']] == e['mn_count']  # exact min-attaining count
    assert hist[e['mx']] == e['mx_count']  # exact max-attaining count
    assert Fraction(sum(s * c for s, c in hist.items()), total) == e['mean']
    cum, done = 0, set()
    for s in sorted(hist):
        cum += hist[s]
        for q, want in e['quant'].items():
            if q not in done and cum >= q * total:
                assert s == want, (b, v, T, q, s, want)
                done.add(q)
    assert done == set(e['quant'])
    print(f"({b},{v},{T}) verified: N={total} min={e['mn']} max={e['mx']}")
print("All reported numbers reproduced exactly.")
```
