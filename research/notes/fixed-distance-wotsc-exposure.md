# Exact distance-conditioned exposure ceilings for two reused WOTS+C signatures

**Scope.** This written result concerns the constant-sum chain model in the signature track's Wave 2 few-time reuse goal. It gives an upper envelope conditional on the observed distance between two distinct accepted digit vectors. It assumes ideal one-way chains and counts forward-chain reachable codewords. It makes no claim about a concrete hash implementation, the distribution of signing distances, EUF-CMA, or QROM. It is a paper argument with an executable integer check.

The model and the three parameter sets come from the [track brief](https://github.com/MuncleUscles/post-quantum-signatures/blob/main/README.md#5-frontier-multi-signature-r-exposure-laws--few-time-reuse-security-degradation-on-genword-b-v-extending-pr-97pr-102) and its credited [base bundle PR #97](https://github.com/MuncleUscles/post-quantum-signatures/pull/97). The leanXMSS count below agrees with [EthLib at the track's fixed revision](https://github.com/ethereum/EthLib/blob/212d502f4cdecf59985e427a7c31e5a623be5416/EthLib/Cryptography/Proofs/Xmss/CodeSize.lean). The minimum exposure and non-adjacent lower bound are prior work [PR #101](https://github.com/MuncleUscles/post-quantum-signatures/pull/101) and [PR #102](https://github.com/MuncleUscles/post-quantum-signatures/pull/102). [PR #308](https://github.com/MuncleUscles/post-quantum-signatures/pull/308) covers the sharp adjacent maximum and the zero-overlap criterion. [PR #296](https://github.com/MuncleUscles/post-quantum-signatures/pull/296) already uses coefficient majorization for reuse lower bounds and derives decoded hit bounds with arbitrary preimage weights. The additional result here is the sharp maximum at **each feasible fixed distance** for the three specified presets, with explicit attainment and a certificate for the missing top distances in C13.

## 1. From the observed distance to a coefficient

Let $B=b-1$, and let $L=\{x\in\{0,\dots,B\}^v : \sum_i x_i=T\}$. For distinct $x,y\in L$, put $m_i=\min(x_i,y_i)$, $d=T-\sum_i m_i=\lVert x-y\rVert_1/2$, and $c_i=B-m_i$. Once both signatures are exposed, the vectors reachable by forward chaining are those $z\in L$ with $z_i\ge m_i$ for every coordinate. Subtracting $m$ gives a bijection to nonnegative integer allocations of $d$ subject to capacities $c_i$. Set $P_j(t)=1+t+\cdots+t^j$ and $S=vB-T+d$. Then

`|Exp(x,y)| = [t^d] prod_i P_{c_i}(t),   sum_i c_i = S.`

Each of $x-m$ and $y-m$ spends exactly $d$ across disjoint supports. For any proposed capacities of sum $S$, such a pair exists **if and only if** some subset of capacities sums to a value in $[d,S-d]$. Necessity follows by taking the support of $x-m$. For sufficiency, fill $d$ units greedily in the subset and fill another $d$ in its complement. Integer capacities let each fill attain every intermediate sum up to its total. Adding the fills to $m$ gives two distinct valid words with the chosen minimum.

## 2. Sharp bound when the balanced capacities are realizable

For integers $a+2\le b'$ the exact identity

`P_{a+1} P_{b'-1} - P_a P_{b'} = t^{a+1} + ... + t^{b'-1}`

follows by adding the new monomial to the first factor and removing the old highest monomial from the second. Thus a balancing step on any two capacities increases all coefficients weakly, also after multiplication by the remaining factors with nonnegative coefficients. The potential `sum_i c_i^2` strictly decreases, so balancing ends at the unique multiset of capacities differing by at most one.

Write $S=vq+r$ with $0\le r<v$. For every pair at distance $2d$, the resulting sharp candidate is

`U(d) = [t^d] P_q(t)^(v-r) P_(q+1)(t)^r.`

If the balanced multiset satisfies the subset criterion, this is an attained maximum. In a model where fresh attempts independently draw a uniform codeword, the exact worst-case chance of reaching a previously unsigned exposed word in $Q$ tries, **conditional on the observed distance**, is `1 - (1 - (U(d)-2)/|L|)^Q`. This removes the two given codewords, and assumes uniform words rather than uniform raw digest bytes. If a digest sampler does not have equal preimage weights, a codeword count alone cannot give the same equality. The calculation does not turn a distance-conditioned result into an average over signing histories.

## 3. Checked presets

The appendix checks a balanced witness and constructs both words for every feasible distance listed. The last column is intentionally a maximum at fixed distance, which may be much larger than an adjacent or minimum-exposure figure.

| Preset `(b,v,T)` | Feasible $d$ | $U(1)$ | $U(2)$ | $U(4)$ | $U(d_{max})$ |
|---|---:|---:|---:|---:|---:|
| leanXMSS `(4,58,106)` | 1–68 | 58 | 1665 | 446705 | 83239842293473623468334246684 |
| leanSPHINCS `(4,64,128)` | 1–64 | 64 | 2018 | 643194 | 209099036316263774148543463251 |
| SPHINCS− C13 `(8,43,151)` | 1–147 | 43 | 946 | 163167 | 10619470366910400608360035047939040804 |

Always $d\le\min(T,vB-T)$, by nonnegativity of $\sum m_i$ and disjointness of the two fills. In C13 this gives 150, but consider $d=148,149,150$. Then $S=150+d$ and the total deficiency from all capacities equal to 7 is $301-S=151-d$. Any subset sum is $7k-e$ for some $0\le e\le151-d$, hence its residue modulo 7 is one of $0,-1,\ldots,-(151-d)$. No such residue occurs among the required sums $d,d+1,\dots,150$. Thus all three distances are impossible for **any** profile. At each lower distance the balanced witness check succeeds. For the first two presets it succeeds throughout their full basic distance bound.

The check also enumerates **66,904** distinct unordered equal-sum pairs for $2\le b\le4$ and $2\le v\le5$, independently counts reachable words by testing every word of the relevant layer, compares with the coefficient, and checks the reported upper bound and equality whenever the balanced construction exists. Small-instance checks catch indexing and orientation errors; the balancing and subset arguments give the mathematical bounds.

## Appendix. Reproduction

Save the following as `exposure.py` and run `python exposure.py` with Python 3. There are no dependencies. Integer comparisons in the last loop also verify the universal modular certificate on the three C13 exceptions.

```python
"""Recompute fixed-distance upper envelopes, and check them on small layers."""
from collections import defaultdict
from itertools import combinations, product


PROFILES = ((4, 58, 106), (4, 64, 128), (8, 43, 151))


def balanced(total, length):
    low, high_count = divmod(total, length)
    return [low] * (length - high_count) + [low + 1] * high_count


def coeff(caps, degree):
    coefficients = [1] + [0] * degree
    for cap in caps:
        updated = []
        window = 0
        for j, value in enumerate(coefficients):
            window += value
            if j > cap:
                window -= coefficients[j - cap - 1]
            updated.append(window)
        coefficients = updated
    return coefficients[degree]


def subset_witness(caps, distance):
    reachable = {0: ()}
    for i, cap in enumerate(caps):
        reachable.update({s + cap: indices + (i,)
                          for s, indices in reachable.items()})
    for s in range(distance, sum(caps) - distance + 1):
        if s in reachable:
            return set(reachable[s])


def witness_pair(b, caps, distance, subset):
    m = [b - 1 - c for c in caps]
    pair = []
    for use_subset in (True, False):
        remaining = distance
        word = m.copy()
        for i, cap in enumerate(caps):
            if (i in subset) == use_subset:
                placed = min(remaining, cap)
                word[i] += placed
                remaining -= placed
        assert remaining == 0
        pair.append(word)
    return pair


def envelope(b, v, target, distance):
    caps = balanced(v * (b - 1) - target + distance, v)
    upper = coeff(caps, distance)
    subset = subset_witness(caps, distance)
    if subset is None:
        return upper, False
    x, y = witness_pair(b, caps, distance, subset)
    assert sum(x) == sum(y) == target
    assert sum(abs(a - z) for a, z in zip(x, y)) == 2 * distance
    assert [b - 1 - min(a, z) for a, z in zip(x, y)] == caps
    return upper, True


def verify_small():
    pair_count = 0
    for b in range(2, 5):
        for v in range(2, 6):
            layers = defaultdict(list)
            for word in product(range(b), repeat=v):
                layers[sum(word)].append(word)
            for target, layer in layers.items():
                maxima = defaultdict(int)
                for x, y in combinations(layer, 2):
                    pair_count += 1
                    m = tuple(min(a, z) for a, z in zip(x, y))
                    distance = target - sum(m)
                    exposed = sum(all(a >= z for a, z in zip(word, m))
                                  for word in layer)
                    caps = [b - 1 - digit for digit in m]
                    assert exposed == coeff(caps, distance)
                    maxima[distance] = max(maxima[distance], exposed)
                for distance, maximum in maxima.items():
                    expected, attained = envelope(b, v, target, distance)
                    assert maximum <= expected
                    if attained:
                        assert maximum == expected
    return pair_count


if __name__ == "__main__":
    print("Exhaustive small-layer distinct pairs:", verify_small())
    for b, v, target in PROFILES:
        last = min(target, v * (b - 1) - target)
        layer_size = coeff([b - 1] * v, target)
        print((b, v, target), "layer size", layer_size)
        for distance in range(1, last + 1):
            upper, attained = envelope(b, v, target, distance)
            if not attained:
                # Universal modular certificate, independent of balancing.
                total = v * (b - 1) - target + distance
                deficit = v * (b - 1) - total
                assert not any(distance <= (b - 1) * k - lost <= total - distance
                               for k in range(v + 1) for lost in range(deficit + 1))
            if distance in (1, 2, 4, last - 3, last) or not attained:
                print(distance, upper if attained else "infeasible")
```
