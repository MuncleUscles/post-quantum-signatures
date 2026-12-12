# Exact tail sizes for Merkle authentication across independent wallets

How large must a packet be to fit 99% of batches of 64 distinct signing leaves? In a height-20 perfect binary Merkle tree, the smallest such helper budget is **861 digests (27,552 bytes at 32 bytes/digest)**. With four independent wallet roots and 16 leaves sampled per root, it is **991 digests (31,712 bytes)**. With 64 separate roots and one query per root it is exactly **1,280 digests (40,960 bytes)** for every batch.

## What is random and what is counted

Wallet w has a fixed height h_w and a public quota m_w of distinct leaves sampled uniformly without replacement. Wallets are sampled independently. Each chosen address belongs to its own wallet even when leaf indices or digest values coincide. The verifier knows the ordered addresses; it checks each original path with a cold cache. Count one digest for each unmarked child of a marked parent, where a node is marked when its subtree contains a query. This is the standard uncached multiproof boundary. The track's PR #41 proves that its cardinality is minimal for complete-path reconstruction. Duplicate occurrences of the same (wallet, leaf) in a supplied batch leave this count unchanged, but randomly drawing with replacement induces a different sampling law. One-time keys must obey their own use policy.

## Integer counting polynomial

Let F(h,m;z) be the sum of z^b over the m-subsets of the 2^h leaves, where b is the boundary size. Set F(h,0)=1, F(0,1)=1 and impossible quotas to zero. For h>0 and m>0,

    F(h,m;z) = sum_i z^[i=0 or i=m] F(h-1,i;z) F(h-1,m-i;z).

The left subtree contains a unique i-subset and the right a unique (m-i)-subset. If both are occupied, neither child root is a helper. If just one is occupied, the empty child's root is the one additional helper. This is a bijection of labelled subsets for each split, so each coefficient is an integer count without binomial factors at the split. At z=1 the row sums are binomial(2^h,m).

Multiply the wallet polynomials and divide by the product of those binomial coefficients to obtain the law of the whole block. This holds for different heights and quotas. If instead exactly m leaf addresses are chosen uniformly across the entire forest, extract the coefficient of x^m in the product over wallets of sum_j x^j F(h_w,j;z) and normalize at z=1. These ensembles can require different packet budgets.

## Independent checks on support and mean

For one nonempty tree, let K_d be the number of occupied prefixes of depth d. The helper count at depth d+1 is 2K_d-K_(d+1). Summing gives B=1-m+sum_(d=0 to h-1) K_d. At each depth, ceil(m/2^(h-d)) <= K_d <= min(m,2^d). Both sets of bounds can be attained simultaneously across depths: take the first m leaves in binary order for the lower bound and the first m in bit-reversed order for the upper bound. In the latter arrangement a length-d prefix identifies a residue class modulo 2^d among the integers 0,...,m-1. Thus the endpoints are sharp, including cases with very atypical leaf layouts.

For N=2^h, a specified node at depth d>=1 is a helper exactly when all queries miss it but do not all miss its parent. Its probability is [C(N-N/2^d,m)-C(N-N/2^(d-1),m)]/C(N,m). Summing over the 2^d nodes at each depth gives a second calculation of the mean, independent of polynomial multiplication. This also applies at m=0 with mean zero.

## Reproducible budgets

Each row has 64 signing leaves split evenly among the stated number of height-20 wallets. The quantile is the smallest integer b with Pr[B<=b] at least the specified probability. Values are helper digests; the last column counts 32-byte digests only.

|Wallets|Min|Mean|Median|95%|99%|Max|99% bytes|
|--:|--:|--:|--:|--:|--:|--:|--:|
|1|14|839.7882|840|856|861|896|27,552|
|4|64|969.9599|970|986|991|1,024|31,712|
|16|288|1,107.0493|1,108|1,121|1,126|1,152|36,032|
|64|1,280|1,280|1,280|1,280|1,280|1,280|40,960|

For one wallet, 860 digests overflow in 1.22321% of batches and 861 overflow in 0.86900%. Averages conceal this boundary. In a nonempty wallet every marked internal node is hashed once, so the verifier computes B + m - 1 parent hashes; for the block sum use B + total distinct leaves - number of occupied wallets. The same quantiles therefore give exact parent-hash budgets after this deterministic shift. Prover node reads depend on storage layout. Headers, key material, signature components, leaf generation, and per-transaction verification remain additional.

## Relation to earlier work

Aumasson and Endignoux's Octopus construction and Ramabaja and Avdullahu's compact multiproofs supply the underlying path-sharing method. PR #41 supplies the track's complete-path minimum. PR #31 optimizes expected savings with preinstalled anchors, and PR #37 computes expected wire sizes for two SLH-DSA bundling formats. Here the object is the entire finite law of the cold-cache witness conditional on wallet occupancies, giving exact overflow probabilities and sharp packet quantiles. The recurrence uses elementary subtree counting. We make no general priority claim for generating functions on trees. The figures apply to the stated workload, not to all transaction distributions or complete signature schemes.

## Certificate

Run the following with Python 3 and assertions enabled. It exhausts all subsets through height four, checks the independent first moment exactly and tests both inequalities defining each 99% quantile. The integer representation stores coefficients in fixed-width digits. Each coefficient of a subtree is at most its number of subsets, bounded by the largest binomial coefficient for any stored quota at the final height. Partial forest products have total mass at most the final product. Thus no coefficient can carry into its neighbor.

```python
from collections import Counter
from itertools import combinations
from math import comb
from fractions import Fraction


def laws(height, quotas):
    """Integer coefficient packing; one digit is wide enough for the final forest."""
    bound = 1
    for m in quotas:
        bound *= comb(1 << height, m)
    # Intermediate tables include other quotas; account for EVERY stored polynomial.
    k = max(quotas, default=0)
    largest = comb(1 << height, min(k, (1 << height) // 2))
    width = max(bound, largest).bit_length()
    radix = 1 << width
    # (minimum exponent, packed coefficient vector).
    row = [(0, 1)] * (1 + min(k, 1))
    for level in range(1, height + 1):
        cap = len(row) - 1
        nxt = [(0, 1)]
        for m in range(1, min(k, 2 * cap) + 1):
            terms = []
            for i in range(max(0, m-cap), m//2 + 1):
                j = m-i
                a, p = row[i]
                b, q = row[j]
                terms.append((a+b+int(i == 0), p*q*(1 if i == j else 2)))
            low = min(a for a, _ in terms)
            nxt.append((low, sum(p << ((a-low)*width) for a, p in terms)))
        row = nxt
    low, packed = 0, 1
    for m in quotas:
        off, coeff = row[m]
        low += off
        packed *= coeff
    out = {}
    while packed:
        digit = packed & (radix-1)
        if digit:
            out[low] = digit
        packed >>= width
        low += 1
    assert sum(out.values()) == bound
    return out


def direct(height, leaves):
    nodes = set(leaves)
    helpers = 0
    for _ in range(height):
        helpers += sum((x ^ 1) not in nodes for x in nodes)
        nodes = {x//2 for x in nodes}
    return helpers


def quantile(hist, percent):
    total, running = sum(hist.values()), 0
    for b in sorted(hist):
        running += hist[b]
        if 100*running >= percent*total:
            return b
    raise AssertionError


def verify_small():
    for height in range(5):
        n = 1 << height
        for m in range(n+1):
            direct_hist = Counter(direct(height, s) for s in combinations(range(n), m))
            assert direct_hist == laws(height, [m])
    assert laws(2,[1,2]) == {3:8, 4:16}
    assert laws(0,[]) == {0:1}


def report(quotas):
    h = 20
    hist = laws(h, quotas)
    total = sum(hist.values())
    mean = Fraction(sum(b*n for b,n in hist.items()), total)
    # Independent first moment from the probability a child misses all queries
    # minus the probability its parent misses every query.
    N = 1 << h
    independent = sum(
        Fraction((1 << d)*(comb(N-(N >> d),m)-comb(N-(N >> (d-1)),m)), comb(N,m))
        for m in quotas for d in range(1,h+1))
    assert mean == independent
    q99 = quantile(hist,99)
    exceeded = lambda cap: Fraction(sum(n for b,n in hist.items() if b>cap),total)
    assert exceeded(q99) <= Fraction(1,100) < exceeded(q99-1)
    return (min(hist), float(mean), quantile(hist,50), quantile(hist,95), q99, max(hist),
            float(exceeded(q99-1)), float(exceeded(q99)))


if __name__ == '__main__':
    verify_small()
    for qs in ([64], [16]*4, [4]*16, [1]*64):
        print(len(qs), report(qs), flush=True)
```
