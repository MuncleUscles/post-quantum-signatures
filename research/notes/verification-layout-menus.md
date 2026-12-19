# How many preselected chain assignments suffice?

A 14-round verifier for 68 chains can cover all 256-bit digests with **61 lanes and nine preselected layouts**. Eight layouts fail for every code in the model. The verifier chooses one layout per word, and each chain then runs entirely on its assigned lane. This gives an intermediate design between permanent chain assignments and the cost-free migration allowed in PR 24.

## Model and result

The 68 public chains each have 15 forward steps from seed to endpoint. A word gives the residual number of hashes on each chain. An encoder injectively maps all digests into a single coordinatewise antichain. Each layout partitions the chain indices among the available identical serial lanes. A word fits a layout when every lane's total residual work is at most 14. A menu covers a word if at least one of its layouts fits. All chain inputs are ready at time zero. No chain migrates during verification. The verifier can choose the first fitting layout from the public menu using the decoded word. The choice adds no coordinate to the antichain.

| Lanes | Minimum layouts proved necessary | Layouts proved sufficient | Rank of the constructed code |
|---:|---:|---:|---:|
| 65 | 1 | 1 | 462 (PR 25) |
| 64 | 2 | 2 | 458 |
| 63 | 3 | 3 | 454 |
| 62 | 5 | 5 | 449 |
| 61 | 9 | 9 | 445 |
| 60 | 16 | 17 | 442 |

Thus, for example, two layouts save one lane relative to the optimum of 65 for a permanent assignment. Nine layouts save four lanes. Indexing nine layouts takes four bits if a system elects to transmit an index. Computing the layout locally is also possible. The exact minimum at 60 lanes is open between the two displayed integers.

## Converse for arbitrary menus, assignments and codes

Write W for the single-layout width optimized over *all* assignments to p lanes. For an antichain C served by M layouts, the words of C fitting any one layout still form an antichain and have cardinality at most W. The union bound gives |C| ≤ MW. In particular fewer than ceil(2^256/W) layouts fail even for mixed-rank codes with highly unbalanced or repeated layouts.

Here W is computed by the fixed-lane theorem of [PR 25](https://github.com/MuncleUscles/post-quantum-signatures/pull/25). For clarity, each group of n chains contributes the degree-14 truncation of (1+z+...+z^15)^n. The product of these group posets is normal with log-concave rank sizes by Harper's product theorem; its width is its largest rank. As proved by the load-exchange argument in PR 25, moving a chain from the larger of two groups differing by at least two increases or preserves every rank coefficient. For the rows here, the balanced partition consists of q=68−p pairs and 68−2q singletons. Taking the largest coefficient of the corresponding product yields the lower column. This argument uses the single-layout theorem only on individual layouts. The union of their feasible posets need not have the same normality property.

## Construction and proof of coverage

Make each layout a matching of q disjoint pairs. All other coordinates receive individual lanes. At a chosen total rank r let A_E be the set of words satisfying matching E. Every word in the union over the menu has the same rank, so choosing any 2^256 distinct members gives the required incomparable encoder. Lexicographic indexing, for example, gives a mathematical specification. This note does not implement fast indexing.

For a pair of matchings E and F, a word lies in both precisely when its digits are in [0,14] and their sum at the ends of every edge of E ∪ F is at most 14. The simple graph E ∪ F has maximum degree two. Its components are isolated vertices, paths, or cycles. For a path, let the initial weight at final digit j be z^j. When extending by one vertex with digit j, set the new value to z^j times the sum of the old values at digits 0 through 14−j. Sum the final digit weights. For a cycle, condition on the first digit as well and restrict the last digit by the closing edge. Multiply component polynomials and extract rank r. This counts the intersection exactly.

The second Bonferroni bound now gives a certified union size by subtracting all pair intersections from the sum of individual sizes. A word belonging to h≥1 layouts contributes h−h(h−1)/2 ≤ 1 to that expression. Words belonging to no layouts contribute zero. Higher intersections can only make this lower certificate conservative. Finite witnesses below exceed 2^256 for every upper entry. For the tight nine-layout row, the certificate is 118017680872481000502424639079713159260054746890220910827972974459561204927464 words.

## Reproduce

Run this Python 3 block. It prints the bounds, rank and union certificate, and checks the path/cycle counting independently against complete four-coordinate enumeration. The large-integer representation evaluates polynomials at 2^270. Each individual graph coefficient is at most 15^68 < 2^270, so no coefficient carries into the next one. Inclusion–exclusion is done after extracting coefficients.


```python
from collections import Counter
from functools import cache
from itertools import combinations, product
from math import prod

K, T, N = 68, 14, 2**256
BITS = 270
assert 15**K < 2**BITS
def coeff(poly, rank):
    return (poly >> (BITS*rank)) % (1 << BITS)

@cache
def path_poly(size, cycle):
    def extend(first):
        counts = [(1 << (BITS*j)) if first is None or first == j else 0
                  for j in range(T+1)]
        for _ in range(size-1):
            prefix=[]; total=0
            for value in counts:
                total+=value; prefix.append(total)
            counts=[prefix[T-j] << (BITS*j) for j in range(T+1)]
        return sum(counts if first is None else counts[:T+1-first])
    return sum(extend(j) for j in range(T+1)) if cycle else extend(None)

def shape(edges, k=K):
    neighbors=[set() for _ in range(k)]
    for u,v in edges:
        neighbors[u].add(v); neighbors[v].add(u)
    seen=set(); components=[]
    for i in range(k):
        if i in seen: continue
        size=0; cycle=True; stack=[i]; seen.add(i)
        while stack:
            u=stack.pop(); size+=1
            cycle=cycle and len(neighbors[u])==2
            for v in neighbors[u]-seen:
                seen.add(v); stack.append(v)
        components.append((size,cycle))
    return tuple(sorted(Counter(components).items()))

@cache
def graph_poly(signature):
    return prod(path_poly(n,cycle)**count for (n,cycle),count in signature)

def union_certificate(menu, q, r):
    for pairs in menu:
        flat=[v for pair in pairs for v in pair]
        assert len(set(flat))==len(flat)==2*q and all(0<=v<K for v in flat)
    single=graph_poly(shape(menu[0]))
    width=max(coeff(single,j) for j in range(T*K+1))
    sub=sum(coeff(graph_poly(shape(e|f)),r) for e,f in combinations(menu,2))
    lower=len(menu)*coeff(single,r)-sub
    assert lower>=N
    return (N+width-1)//width, len(menu), lower

# Spaces separate vertex labels; consecutive labels form one pair.
witness7='''3 31 26 40 28 42 29 47 36 65 43 59 51 55
1 60 14 32 21 58 23 27 24 37 35 67 46 54
5 66 17 48 34 57 45 50 49 63 52 61 53 62
6 22 7 9 11 39 13 64 15 56 18 25 30 41
0 38 2 33 4 19 8 20 10 16 11 44 12 36
3 25 6 17 19 35 22 28 31 50 37 54 39 62
2 32 12 48 21 33 24 41 26 65 34 63 56 66
1 16 4 42 8 49 29 64 43 58 47 57 51 67
0 46 9 23 14 60 20 52 27 44 30 59 40 45'''
witness8='''3 31 11 59 24 47 26 40 28 55 29 51 36 42 43 65
1 14 21 66 27 67 32 45 35 46 38 62 54 56 60 63
0 50 4 61 5 49 15 52 17 18 20 53 23 34 37 39
2 58 6 57 7 12 8 41 9 13 19 30 22 48 25 64
1 44 4 42 6 60 10 34 11 31 16 28 33 64 38 65
0 21 8 56 20 47 24 51 26 59 29 55 30 39 32 63
3 45 7 54 12 19 15 46 17 22 25 37 35 62 48 50
2 14 5 58 9 36 10 27 16 33 18 53 23 57 52 67
6 33 13 40 19 44 24 66 39 41 43 62 48 61 49 60
1 4 3 50 8 44 12 16 37 42 52 64 53 54 58 67
0 30 9 11 14 43 20 55 27 35 31 38 41 56 51 59
2 7 5 25 13 66 15 40 17 63 22 61 23 46 32 47
10 28 18 29 21 48 25 45 26 44 34 65 36 49 57 60
3 22 8 18 13 63 19 40 20 64 23 30 26 41 33 59
1 7 4 65 5 29 11 17 12 51 16 35 34 66 43 50
0 38 2 45 6 67 9 54 21 55 24 58 27 57 53 61
10 32 14 56 15 42 28 49 31 52 36 39 37 62 46 47'''

def matchings(text):
    result=[]
    for line in text.splitlines():
        s=list(map(int,line.split()))
        result.append(frozenset(zip(s[::2],s[1::2])))
    return result

for q, M, r, expected in [(4,2,458,2),(5,3,454,3),(6,5,449,5),
                           (7,9,445,9),(8,17,442,16)]:
    if q<7:
        menus=[frozenset((2*(i*q+j),2*(i*q+j)+1) for j in range(q))
               for i in range(M)]
    else:
        menus=matchings(witness7 if q==7 else witness8)
    lo,hi,count=union_certificate(menus,q,r)
    assert (lo,hi)==(expected,M)
    print(K-q,lo,hi,r,count)

# Brute force every coefficient for a path and for a four-cycle.
for edges in [frozenset([(0,1),(1,2),(2,3)]),
              frozenset([(0,1),(1,2),(2,3),(0,3)])]:
    poly=graph_poly(shape(edges,4))
    counts=Counter(sum(x) for x in product(range(15),repeat=4)
                   if all(x[u]+x[v]<=T for u,v in edges))
    assert all(coeff(poly,i)==counts[i] for i in range(4*T+1))
```

## Scope and prior art

The union and Bonferroni inequalities are classical, as are path transfer recurrences. The contributions are the menu model between the track’s two scheduling models, the use of the matching-union graph for exact overlap, and the parameter certificates. Heterogeneous endpoints, hashing hardware, queue setup, encoding speed, signature aggregation and cryptographic security require separate analysis.

- [Fixed-lane theorem and balancing proof, PR 25](https://github.com/MuncleUscles/post-quantum-signatures/pull/25)
- [Freely migratable scheduling, PR 24](https://github.com/MuncleUscles/post-quantum-signatures/pull/24)
- [Bonferroni inequalities, Encyclopedia of Mathematics](https://encyclopediaofmath.org/wiki/Bonferroni_inequalities)
- [Harper product theorem as stated by Madiman, Wang and Woo](https://arxiv.org/abs/1712.00913)
