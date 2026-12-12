# An omission-resilient encoding for a 256-bit digest

There is a code of size at least 2^256 in 71 radix-16 hash chains whose verifier uses exactly 483 forward hashes for every word. Any pair of digest encodings remains distinct and incomparable after any one coordinate is removed. A second parameter choice uses 72 chains and exactly 436 hashes. In the forward-hash chain model a signature carries 2,272 or 2,304 bytes respectively at 32 bytes per chain element, excluding authentication paths and metadata.

PR 27 excludes 67 chains even without a work cap. Together the two arguments place the minimum feasible length between 68 and 71 inclusive. PR 27 also proves a 355-step lower bound at 71 chains, leaving a gap of 128 steps to the first construction here. Neither the chain count nor the verifier cost in this construction is claimed optimal.

## A checksum with exposed coordinate labels

Fix a digit cap m, and distinct integer labels v_1,...,v_k in an integer box with its j-th coordinate in [0,R_j]. Require that each v_s is exposed: some real linear functional is strictly larger at v_s than at every other label. Choose any layer consisting of all digit vectors x in {0,...,m}^k with fixed sum b. Give x the publicly computable syndrome whose j-th coordinate is

$$
\sigma_j(x)=\sum_i x_i v_{ij}\pmod {mR_j+1}.
$$

Every one-syndrome subset of this layer survives any single omission. To prove it, suppose that x and y are distinct, have the same syndrome and rank, and that x_i ≤ y_i outside coordinate s. The unique excess d=x_s−y_s is positive, at most m, and equals the sum of n_i=y_i−x_i over i different from s. The syndromes give congruences between d v_s and the sum of n_i v_i. In each coordinate both sides are integers between 0 and d R_j, strictly below the modulus. Thus the two vectors are equal over the integers. Apply the linear functional exposing v_s. Its value at d v_s strictly exceeds the weighted sum of its values at the other labels because the n_i are nonnegative and have positive sum d. This contradiction excludes the proposed ordering. Exchanging x and y excludes the reverse ordering. Equality after omission is excluded as well.

The sphere supplies a short certificate of exposure. Take all triples v in {0,...,7}^3 with squared norm of 2v−(7,7,7) equal to 59. There are 72. For u and v in this set, the difference between the linear functional (2v−7)·z evaluated at v and at u is exactly ||v−u||². This follows by expanding the equal squared norms. Thus all 72 labels are exposed with explicit integer functionals. For k=71 use the first 71 in lexicographic order. The three moduli are all 106, giving S=1,191,016 possible syndromes. The labels are public parameters and require no per-signature transmission.

## Counting digests and selecting a code

Write A(k,b) for the coefficient of z^b in (1+z+...+z^15)^k. If A(k,b)>S(2^256−1), at least one syndrome has at least 2^256 words. The strict inequality matters. Only a single selected syndrome is used throughout a code. This gives the following lower bounds on its size by rounding A/S upwards.

| Chains | Fixed work | Guaranteed words in the largest class |
|---:|---:|---:|
| 71 | 483 | 119348706753777038963076564616259008206941840757974771588107869747145626471015 |
| 72 | 436 | 123292870487059424305132582458206099640750006092607560519799716635453589489958 |

One can specify the encoder deterministically: select the lexicographically first largest syndrome, and use the first 2^256 words of that fiber in lexicographic order. For an exact algorithm, count suffixes by their remaining rank and residue. Initialize the empty suffix with a single entry at (0,0); for each next label v_i sum, over the 16 possible digits d, the suffix counts for (r−d,s−d v_i), reducing the second argument componentwise. Negative ranks contribute zero. The final table selects the syndrome, and suffix counts support lexicographic unranking by subtracting whole digit blocks. This specifies an encoder at finite cost. A direct dense rank-and-syndrome table is large, and we have not measured implementation time or memory. The guarantee does not identify a particular maximizing syndrome numerically. The smaller ranks immediately preceding the two in the table fail the stated averaging certificate; they may still contain a sufficiently large fiber.

## Reproduce

The integer checker uses two independent rank-count methods, verifies all exposing functionals and checks every same-fiber pair in a smaller problem. The small case uses six binary-coordinate labels, digit cap three and four as each modulus. It exercises 12,240 unordered word pairs across 800 nonempty rank-and-syndrome classes.

```python
from collections import defaultdict
from itertools import accumulate, combinations, product
from math import comb, prod

M = 2**256
labels = [v for v in product(range(8), repeat=3)
          if sum((2*t-7)**2 for t in v) == 59]
assert len(labels) == len(set(labels)) == 72
for v in labels:
    # Normal 2v-7 strictly exposes v.
    dot = lambda u: sum((2*a-7)*b for a,b in zip(v,u))
    assert all(dot(v)>dot(u) for u in labels if u!=v)

def ranks(k,m):
    counts = [1]
    for _ in range(k):
        prefix = [0]+list(accumulate(counts+[0]*m))
        counts = [prefix[i+1]-prefix[max(0,i-m)]
                  for i in range(len(prefix)-1)]
    assert sum(counts)==(m+1)**k
    return counts

def inclusion(k,m,r):
    return sum((-1)**j*comb(k,j)*comb(r-j*(m+1)+k-1,k-1)
               for j in range(r//(m+1)+1))

S = 106**3
for k,b in [(71,483),(72,436)]:
    counts = ranks(k,15)
    assert next(r for r,n in enumerate(counts) if n>S*(M-1)) == b
    for r in (b-1,b):
        assert counts[r]==inclusion(k,15,r)
    print(k,b,counts[b],(counts[b]+S-1)//S)

# Small instance: every fiber at every rank is checked pairwise.
small = list(product(range(2),repeat=3))[:6]
m=3
groups = defaultdict(list)
for x in product(range(m+1),repeat=len(small)):
    sigma = tuple(sum(d*v[j] for d,v in zip(x,small))%(m+1) for j in range(3))
    groups[(sum(x),sigma)].append(x)
pairs=0
for words in groups.values():
    for x,y in combinations(words,2):
        assert sum(a>b for a,b in zip(x,y))>=2
        assert sum(b>a for a,b in zip(x,y))>=2
        pairs+=1
print("small grid",len(groups),pairs)
```

## Relation to prior work

Chee and Zhang study q-ary t-EC-AUED codes and describe their directional-distance criterion. The omission condition here is their t=1 distance criterion applied to residual hash positions with fixed verifier work. The use of lattice points on a sphere to preclude nontrivial averages is classical; Behrend's construction is one familiar example. Here the coordinate labels are used in three bounded modular checks, and the proof handles weighted transfers of up to 15 units. The contribution is the finite construction, proof and capacity/work certificates for this track. Security of a signature scheme that accepts fewer chain elements, the costs of computing the encoding, and the costs of aggregate verification need separate analyses.

- [Chee and Zhang, Optimal q-Ary Error Correcting/All Unidirectional Error Detecting Codes](https://arxiv.org/abs/1906.06066)
- [MIT 18.225, Behrend's construction, section 2.5](https://ocw.mit.edu/courses/18-225-graph-theory-and-additive-combinatorics-fall-2023/mit18_225_f23_lec06-09.pdf)
- [PR 27, omission-resilient length and verifier-work lower bounds](https://github.com/MuncleUscles/post-quantum-signatures/pull/27)
