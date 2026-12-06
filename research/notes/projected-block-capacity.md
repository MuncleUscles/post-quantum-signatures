# Exact digest capacity with incomparable block projections

A one-time signature encoder can reduce table sizes by dividing its public hash chains into locally incomparable blocks. How much does this condition cost when each output block can depend on the entire digest? For ordinary radix-16 chain positions and 256-bit digests:

- With 66 chains, no nonempty two-block split has enough capacity.
- With 67 chains and smaller block size a, precisely a=1,...,19 are feasible. The 19+48 split requires at least 500 worst-case forward verification hashes. All splits from 20+47 to 33+34 fail even without a work limit. At 1+66 the one-chain block has just one admissible output and carries no information.
- With 68 chains, every two-block split is feasible. The balanced 34+34 split needs exactly 422 worst-case hashes, even if both block outputs can depend on the entire digest. Independent 128-bit halves attain that optimum.

## Rank restrictions in any number of blocks

Let block i be a product of equal radix chains, with A_i(r) words at residual rank r (the sum of remaining forward hashes). The radices may differ between blocks. Let F be any set of allowed rank tuples. Require the image of each coordinate-block projection of the code to be an antichain. Repeated identical projected words are allowed. The exact maximum code size, for any number of blocks, is

    max over (r_1,...,r_d) in F of product A_i(r_i).

Take the maximum as zero when no admissible tuple has nonempty layers. The result includes total work, separate block budgets or nonmonotone admissibility rules.

For the upper bound, let P_i be the set of distinct projected words and p_i(r) its occupancy at rank r. Product-of-chains LYM gives sum_r p_i(r)/A_i(r) ≤ 1, restricting to nonempty layers. Since the full code embeds in the product of its projections, the number of words at tuple r is at most the product of p_i(r_i). Multiply and divide by the layer sizes and factor the unrestricted sum:

    |code| ≤ Σ_(r in F) product p_i(r_i)
           ≤ max_(r in F) product A_i(r_i) · product_i Σ_t p_i(t)/A_i(t)
           ≤ max_(r in F) product A_i(r_i).

To attain the bound, take the entire product of layers for a maximizing tuple. Each projection is an antichain. A code for a smaller message space can take any required number of those words. The proof permits arbitrary correlation; restricting the encoder to independent digest fragments is unnecessary.

## Finite frontiers and practical costs

Write A_k(r)=[z^r](1+z+...+z^15)^k. For a split (k,l) and total budget b, use F={(u,v):u+v≤b}. To decide feasibility without a cap, multiply the largest coefficients of the two blocks. Coefficients are symmetric and unimodal. Reflecting a rank above the middle to its complementary rank preserves capacity and weakly reduces work. It therefore suffices to scan the lower half of one block's ranks and find the least compatible rank of the other by binary search.

| Chain blocks | Minimum worst-case work | Observation |
|---|---:|---|
| 2+65 | 450 | Both blocks can carry information |
| 16+51 | 490 | A larger small block costs 40 additional steps |
| 19+48 | 500 | Last feasible split at 67 total elements |
| 20+47 | Infeasible | Even unconstrained widths give too few words |
| 33+34 | Infeasible | Covers about 90.74% of all 256-bit digests |
| 34+34 | 422 | Independent 128-bit halves attain the unrestricted optimum |

For 34+34 the exact capacities at budgets 421 and 422 are, respectively,

    109746928899094710387914168057826664165211223804372085735625917571521232119740
    116706835277357371802194034922908812599185637430710376895005851046651616288400

These straddle 2^256. Two rank-211 half encoders suffice because A_34(211)≥2^128, while A_34(210)<2^128. Their 68 chain elements consume 2,176 bytes at 32 bytes per element. The witness spends 598 signing hashes. For the unrestricted architecture the 421 exclusion uses the projection theorem rather than requiring that two hard half-inputs can occur together.

The two encoders can share a 35-by-212 suffix-count table (7,420 cells) for lexicographic unranking. Counts may be clipped at 2^128, using an extra bit or flag for that sentinel. Clipped nonnegative summands give the same clipped sum. Every index is less than the sentinel; a clipped bucket necessarily contains the residual index, and a bucket that is subtracted was not clipped. This trades a 256-bit joint index for two 128-bit halves. No constant-time implementation or circuit benchmark is assumed.

## Reproduce

The standard-library Python block checks every split of 66, 67 and 68 chains, independently scans adjacent budget boundaries, cross-checks the relevant rank polynomials by inclusion–exclusion and enumerates all 512 allowed-rank policies on two small blocks. At the end it verifies saturated half-table unranking against an independent arithmetic rank oracle.

```python
from itertools import accumulate, combinations, product
from bisect import bisect_left
from math import comb

M=2**256
def layers(cap,n):
    rows=[[1]]
    for _ in range(n):
        p=[0]+list(accumulate(rows[-1]+[0]*cap))
        rows.append([p[i+1]-p[max(0,i-cap)] for i in range(len(p)-1)])
    return rows
A=layers(15,68)
def ie(k,r):
    return sum((-1)**i*comb(k,i)*comb(r-16*i+k-1,k-1)
               for i in range(min(k,r//16)+1))
def threshold(k,l):
    # Counts increase to the middle. Reflecting an above-middle rank cuts work
    # and preserves size, so only the increasing half is needed.
    left=A[k][:(len(A[k])+1)//2]
    right=A[l][:(len(A[l])+1)//2]
    choices=[]
    for u,n in enumerate(left):
        v=bisect_left(right,(M+n-1)//n)
        if v<len(right):
            choices.append((u+v,u,v))
    return min(choices) if choices else None
def maximum_under(k,l,b):
    return max((x*y for u,x in enumerate(A[k]) for v,y in enumerate(A[l])
                if u+v<=b),default=0)
assert all(threshold(i,66-i) is None for i in range(1,34))
assert [i for i in range(1,34) if threshold(i,67-i)]==list(range(1,20))
for k,l,t in [(2,65,450),(16,51,490),(19,48,500),(34,34,422)]:
    assert threshold(k,l)[0]==t
    assert maximum_under(k,l,t-1)<M<=maximum_under(k,l,t)
    print(k,l,t)
assert all(threshold(i,68-i) for i in range(1,35))
for x,y in [(33,34),(19,48),(20,47),(34,34)]:
    for k in (x,y):
        for i,c in enumerate(A[k]):assert ie(k,i)==c
print('balanced 67 width',max(A[33])*max(A[34]))
print('balanced 68 capacities', maximum_under(34,34,421), maximum_under(34,34,422))

# A direct small-grid oracle enumerates every antichain for each projection
# and checks every subset of the nine possible rank pairs.
# Here each block is two binary digits and has three possible ranks.
pts=list(product(range(2),repeat=2)); ranks=[1,2,1]
def anti(xs):
    return all(not all(a<=b for a,b in zip(x,y)) and not all(b<=a for a,b in zip(x,y))
               for x,y in combinations(xs,2))
acs=[xs for z in range(5) for xs in combinations(pts,z) if anti(xs)]
tests=0
for mask in range(2**9):
    def allowed(i,j): return mask>>(3*i+j)&1
    actual=max(sum(allowed(sum(x),sum(y)) for x in L for y in R) for L in acs for R in acs)
    claimed=max((ranks[i]*ranks[j] for i in range(3) for j in range(3) if allowed(i,j)),default=0)
    assert actual==claimed
    tests+=1
print('rank policies checked',tests)

from math import comb
from random import Random

def coefficient(n, r, h):
    if r < 0 or r > n*h:
        return 0
    if n == 0:
        return int(r == 0)
    return sum((-1)**j * comb(n,j) * comb(r-j*(h+1)+n-1,n-1)
               for j in range(min(n,r//(h+1))+1))

def table(n, r, h, limit):
    rows = [[1] + [0]*r]
    for _ in range(n):
        prev = rows[-1]
        rows.append([min(limit, sum(prev[max(0,k-h):k+1])) for k in range(r+1)])
    return rows

def unrank(rows, r, h, index):
    if not 0 <= index < rows[-1][r]:
        raise ValueError("index outside codebook")
    word = []
    for left in reversed(range(len(rows)-1)):
        for d in range(min(h,r)+1):
            count = rows[left][r-d]
            if index < count:
                word.append(d)
                r -= d
                break
            index -= count
        else:
            raise AssertionError("partition failed")
    assert r == 0 and index == 0
    return word

def exact_rank(word, r, h):
    index = 0
    for i,d in enumerate(word):
        assert 0 <= d <= min(h,r)
        left = len(word)-1-i
        index += sum(coefficient(left,r-e,h) for e in range(d))
        r -= d
    assert r == 0
    return index

w33, w34 = coefficient(33,247,15), coefficient(34,255,15)
assert w33*w34 == 105072634118998173988120281225143615955402140388340708328141312324887486844928 < 2**256
assert coefficient(34,210,15) < 2**128 <= coefficient(34,211,15)
rng = Random(442)
for n,r,h,limit,inputs in [
        (5,5,2,27,range(27)),
        (34,211,15,2**128,[0,1,2**127,2**128-1] + [rng.getrandbits(128) for _ in range(32)])]:
    rows = table(n,r,h,limit)
    assert rows[-1][r] == limit
    for k in inputs:
        word = unrank(rows,r,h,k)
        assert len(word) == n and exact_rank(word,r,h) == k
```

## Prior art and scope

Track PR 14 proves the local LYM inequality used above. Prior multipart Sperner work studies related fiber or comparability conditions. Here each entire projected set is an antichain, including projections taken from different fibers. PR 32 uses partitions to bound cover-free families under repeated signing. Its hypothesis and its sum-of-widths bound differ from the one-time projected-rank problem. PR 21 already reports the isolated 34-chain, 128-bit cost of 211; the present contribution establishes the converse even for correlated outputs and determines all feasible 67-chain splits. The result takes verifier hash count as cost and excludes computation of the index, randomized encoders, authentication paths and post-quantum security reductions.

- [PR 14, product-chain LYM](https://github.com/MuncleUscles/post-quantum-signatures/pull/14)
- [Aydinian et al., A tour of M-part L-Sperner families](https://doi.org/10.1016/j.jcta.2010.09.006)
- [PR 21, parameter thresholds for single encoders](https://github.com/MuncleUscles/post-quantum-signatures/pull/21)
- [PR 32, cover-free repeated-signature bound](https://github.com/MuncleUscles/post-quantum-signatures/pull/32)
- [Zhang, Cui and Yu, constant-sum Winternitz signatures](https://eprint.iacr.org/2023/850)
- [Khovratovich, Kudinov and Wagner, layer ranking](https://eprint.iacr.org/2025/889)
