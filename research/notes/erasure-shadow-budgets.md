# The hash cost of preserving incomparability after a coordinate is omitted

For 256-bit digests and public chains of 15 steps, a deterministic encoding that stays injective and incomparable after *any one* chain is omitted requires **at least 68 chains**. On 68 chains it must budget **at least 426 forward hash steps** in the worst case, compared with 374 for an ordinary incomparable encoding. The bounds below are necessary conditions. They leave the construction of a matching code open.

## Model and relation to coding theory

A residual word belongs to {0,...,m}^k; verification from revealed positions costs its digit sum. Require that after deleting the same set of at most t coordinates from every codeword, different messages still have distinct, incomparable projections. This is equivalent to requiring, for every ordered pair of distinct words x,y, more than t coordinates with x_i > y_i. In one direction delete exactly the exceptional coordinates. In the other, at least one strict witness survives every allowed deletion. Considering both orders gives the usual minimum asymmetric distance of at least t+1 for q-ary t-EC-AUED codes (q=m+1). That distance criterion is classical. We impose a hash-chain work budget as an additional rank constraint.

Here omission defines a combinatorial robustness requirement. For example, the digest and public endpoint vector can remain fixed while an analysis considers which coordinates carry a strict witness. This note gives no permission or protocol for verifying an incomplete cryptographic signature, and proves no signature unforgeability claim.

## A shadow inequality with a work budget

Let A(r) be the coefficient at r of (1+z+...+z^m)^k. Let r(x) be the sum of x and s(x) the number of its positive digits. For a robust code C as above and 1 ≤ j ≤ t,

$$
\sum_{x\in C,\ s(x)\ge j} \frac{\binom{s(x)}{j}}{A(r(x)-j)} \le 1.
$$

For each x subtract one from any j distinct positive coordinates. The resulting words are distinct within the same x and share a rank. Neighbors of *different* parents x,y cannot coincide or even be comparable. In fact, if a neighbor u of x is below a neighbor v of y, then outside the at most j decremented coordinates of x we have x_i = u_i ≤ v_i ≤ y_i. This contradicts the directional-distance condition. Thus all these neighbors together form an antichain; the product-of-chains LYM inequality, as in track PR 14, gives the displayed expression. Terms with s(x)<j have no neighbor and contribute zero. Complementing digits gives the dual upper-shadow inequality. The lower bound here uses only the displayed one.

For t=1 this also gives an unconstrained width test without rational weights. The union of all lower neighbors has cardinality Σ s(x), which cannot exceed W=max A. To bound this sum below, choose the M words with smallest support from the whole grid: there are binom(k,s)m^s words with s positive digits; take low s first until M words have been chosen. For k=67, m=15 and M=2^256 this minimum total is

    6223992798185110085878450956222012206227879514789635444542574535642675295648480

whereas the entire grid's largest rank holds only

    5002788454552118893709068825353485331075915982968110890885293646683864922950656.

The contradiction excludes 67 chains without any verifier cap. A code on fewer chains could be padded with fixed zero coordinates, so all smaller widths fail too.

## Exact integer tests at bounded work

For sum r and support s, the number of words is

$$
H(r,s) = \binom{k}{s}[z^{r-s}](1+z+\cdots+z^{m-1})^s.
$$

Set H(0,0)=1. Each eligible word contributes weight s/A(r−1) to the j=1 inequality, with weight zero for the zero word. For any candidate budget b, keep all classes with r≤b and fill the M lowest weights, respecting their multiplicities. This is a relaxation: it minimizes over arbitrary sets of M words, so a minimum greater than one excludes every robust code. Once the relaxed minimum falls below one, code existence remains a separate question.

| Chains | Last budget the test excludes | Relaxed minimum there (rounded down) | Minimum at the next budget (rounded down) |
|---:|---:|---:|---:|
| 68 | 425 | 1.052580 | 0.991485 |
| 69 | 394 | 1.040790 | 0.954136 |
| 70 | 372 | 1.039380 | 0.932702 |
| 71 | 354 | 1.110024 | 0.977625 |

Consequently the worst-case work is at least 426, 395, 373 and 355 respectively. Already at 68 chains the penalty over the ordinary serial optimum is at least 52 steps. The entire calculation, including comparisons with one, uses exact integer and rational arithmetic.

## Reproduce

The script constructs the occupancy histogram, checks every adjacent numerical boundary, verifies support counts by direct enumeration on two small grids and checks 1,908 cross-parent neighbor comparisons independently.


```python
from fractions import Fraction
from math import comb
from itertools import accumulate, combinations, product
from collections import Counter

M=2**256
def layers(k,m):
    # Count words by rank and by the number of positive digits.
    A=[0]*(k*m+1)
    bins=[]
    positive=[1]
    for s in range(k+1):
        for j,n in enumerate(positive):
            r=s+j
            count=comb(k,s)*n
            A[r]+=count
            bins.append((r,s,count))
        if s<k:
            prefix=[0]+list(accumulate(positive+[0]*(m-1)))
            positive=[prefix[i+1]-prefix[max(0,i+1-m)] for i in range(len(prefix)-1)]
    assert sum(A)==(m+1)**k
    return A,bins

def cheapest(entries, M):
    remain=M; total=0
    for w,n in sorted(entries):
        take=min(n,remain)
        total+=take*w
        remain-=take
        if not remain: return total
    raise ValueError("fewer than M candidates")

def shadow_test(A, bins, budget, M):
    return cheapest(((Fraction(s,A[r-1]) if r else Fraction(0), n)
                     for r,s,n in bins if r<=budget),M)

for k,b in [(68,425),(69,394),(70,372),(71,354)]:
    A,bins=layers(k,15)
    fail=shadow_test(A,bins,b,M)
    after=shadow_test(A,bins,b+1,M)
    assert fail>1>=after
    print(k,b+1,int(10**6*fail),int(10**6*after))

A,bins=layers(67,15)
minimum_shadow=cheapest(((s,comb(67,s)*15**s) for s in range(68)),M)
assert minimum_shadow>max(A)
print("67 chains",minimum_shadow,max(A))

# Directly compare each occupancy count with word enumeration.
for k,m in [(3,2),(4,3)]:
    A,bins=layers(k,m)
    H=Counter((sum(x),sum(d>0 for d in x)) for x in product(range(m+1),repeat=k))
    assert H=={(r,s):n for r,s,n in bins}
# Independent check of the shadow argument for small boxes.
def le(x,y): return all(a<=b for a,b in zip(x,y))
def sphere(x,j):
    out=[]
    for ix in combinations([i for i,d in enumerate(x) if d>0],j):
        out.append(tuple(d-int(i in ix) for i,d in enumerate(x)))
    return out
checks=0
for k,m,t in [(4,2,1),(6,1,2)]:
    for x,y in combinations(product(range(m+1),repeat=k),2):
        if min(sum(a>b for a,b in zip(x,y)),sum(b>a for a,b in zip(x,y)))<=t:continue
        for j in range(1,t+1):
            for u,v in product(sphere(x,j),sphere(y,j)):
                assert not le(u,v) and not le(v,u)
                checks+=1
print("pair comparisons",checks)
```

## Prior art and scope

Chee and Zhang describe q-ary EC-AUED codes and the classical asymmetric-distance characterization. The counting argument here applies shadows and LYM to rank-capped hash-chain words. I claim the explicit verifier-work exclusions in this model and provide no literature-wide priority claim for a shadow argument. PR 7 studies serial work for ordinary incomparability; PR 24 gives the 374-step serial threshold for 68 chains.

- [Chee and Zhang, Optimal q-Ary Error Correcting/All Unidirectional Error Detecting Codes](https://arxiv.org/abs/1906.06066)
- [Product-chain LYM theorem, PR 14](https://github.com/MuncleUscles/post-quantum-signatures/pull/14)
- [Serial hash-chain cutoff, PR 7](https://github.com/MuncleUscles/post-quantum-signatures/pull/7)
- [68-chain serial threshold, PR 24](https://github.com/MuncleUscles/post-quantum-signatures/pull/24)
