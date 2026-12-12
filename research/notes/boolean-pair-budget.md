# Exact capacity of binary-chain encodings with a comparable-pair budget

PR #19 counts ordered pairs $(A,B)$ of distinct codewords with $A\subsetneq B$ in a family of subsets of $[n]$. Each comparable unordered pair contributes exactly once. Write $q(F)$ for that count. For a budget $Q$, let $C_n(Q)$ be the largest size of a family with $q(F)\le Q$. We compute this capacity for every integer $n\ge1,Q\ge0$, and the converse minimum budget for every message count $0\le M\le2^n$.

## The prior result that settles the open question

Daniel J. Kleitman proved in 1968 that a centered family minimizes the number of comparable pairs among Boolean families of fixed size. Samotij's Theorem 1 gives a modern statement and proves the analogous result for every chain length. For pairs, Dove, Griggs, Kang and Sereni's Theorem 1.2 also gives the first sharp linear bound explicitly. These results apply to the strict pairs in #19 with their original normalization. The Lean proof and introduction of this budget to the signature track in #19 are the track contributors' work. The centered-family extremal theorem and sharp first bound belong to the cited literature.

## Direct evaluation and inversion

Order the ranks $0,\ldots,n$ by increasing $|2r-n|$, breaking ties by lower rank first. Fill one rank completely before the next, with arbitrary order within a rank. Every prefix is centered in the sense of Samotij: all closer ranks are full and at most one rank is partial. By the cited pair theorem, counting its comparable pairs gives the minimum over *all* families of the same size.

Suppose the filled ranks are $J$, and rank $r$ comes next. Every added $r$-set contributes exactly
$$d(r,J)=\sum_{j\in J,\ j<r}\binom{r}{j}
       +\sum_{j\in J,\ j>r}\binom{n-r}{j-r}.$$
The first sum counts subsets, the second supersets. Different sets added in rank $r$ have no strict comparison to one another. Thus if the previous full prefix has size $S$ and cost $P$, the exact minimum at $S+t$ is $P+t d$ for every $0\le t\le\binom nr$. This includes both endpoints. To invert, take the free first rank in full, then buy as many sets as the remaining budget can afford at each rank. Once a rank cannot be filled, a larger cardinality has a minimum cost exceeding the budget. The centered-prefix costs are nondecreasing. After all ranks, the answer saturates at $2^n$. This takes $O(n^2)$ binomial evaluations and does not enumerate the Boolean cube.

In particular let $m=\lfloor n/2\rfloor$, $W=\binom nm$, $V=\binom n{m+1}$ and $d=m+1$. The first two ranks in our order have sizes $W,V$ and the second slope is exactly $d$ for both parities. The global first-slope bound is $q(F)\ge d(|F|-W)$ (Dove et al., Theorem 1.2 with $k=2$). Consequently $C_n(Q)=W+\lfloor Q/d\rfloor$ when $0\le Q<d(V+1)$. For even $n$ our chosen second rank is $m-1$, which has the same size as $m+1$ and the same slope by complementation.

## The 256-bit message space

Set $M=2^{256}$. Below are the exact consequences for injecting these messages into $n$ two-position chains. The middle column counts the ranks used by an optimal family. The final column is the bit length of the *minimum number of strict comparable pairs*, with 0 assigned to a zero budget.

| Chains | Ranks used | Minimum budget, bits |
| ---: | ---: | ---: |
| 256 | 257 | 406 |
| 257 | 11 | 301 |
| 258 | 6 | 280 |
| 259 | 3 | 267 |
| 260 | 2 | 261 |
| 261 | 1 | 0 |

At 260 chains the exact budget is $131(2^{256}-\binom{260}{130})$. At 261 chains the central rank alone suffices. At 256 chains the family must be the full cube, giving $3^{256}-2^{256}$ pairs. For $n<256$ an injection is impossible by cardinality. The program returns the full integer for every intermediate value. For two uniformly sampled, ordered, distinct messages, the minimum probability that the first codeword is a proper subset of the second is $q_{\min}/[M(M-1)]$. Adaptive choice of messages and bounds on the worst individual codeword require different quantities. The scope here is a combinatorial property of two-position chains.

## Reproduction

Run this block with standard Python 3. It tests *every* family in each Boolean cube through $n=4$ and compares every possible integer pair budget against that exhaustive minimum. The independent small-cube calculation never calls the centered-family theorem or its slope formula.

```python
from math import comb

def ranks(n):
    if n < 1:
        raise ValueError("positive dimension required")
    earlier = []
    for r in sorted(range(n + 1), key=lambda j: (abs(2*j - n), j)):
        slope = sum(comb(r, j) if j < r else comb(n-r, j-r) for j in earlier)
        yield comb(n, r), slope
        earlier.append(r)

def min_pairs(n, size):
    if not 0 <= size <= 2**n:
        raise ValueError("message count outside cube")
    cost = used = 0
    for width, slope in ranks(n):
        if not size:
            break
        take = min(width, size)
        cost += take * slope
        size -= take
        used += 1
    return cost, used

def capacity(n, budget):
    if budget < 0:
        raise ValueError("nonnegative budget required")
    size = 0
    for width, slope in ranks(n):
        take = min(width, budget // slope) if slope else width
        size += take
        budget -= take * slope
        if take < width:
            break
    return size

def brute_min(n):
    vertices = 1 << n
    adjacent = [
        sum(1 << b for b in range(vertices)
            if a != b and (a & b) in (a, b))
        for a in range(vertices)
    ]
    best = [3**n] * (vertices + 1)
    def visit(a, family, size, pairs):
        if a == vertices:
            best[size] = min(best[size], pairs)
            return
        visit(a+1, family, size, pairs)
        visit(a+1, family | (1 << a), size+1,
              pairs + (family & adjacent[a]).bit_count())
    visit(0, 0, 0, 0)
    return best

for n in range(1, 5):
    exact = brute_min(n)
    assert exact == [min_pairs(n, size)[0] for size in range(2**n+1)]
    for q in range(3**n - 2**n + 2):
        assert capacity(n, q) == max(i for i, cost in enumerate(exact) if cost <= q)

messages = 2**256
assert min_pairs(256, messages)[0] == 3**256 - messages
assert min_pairs(260, messages)[0] == 131*(messages-comb(260, 130))
for n, levels, bits in [(256,257,406), (257,11,301), (258,6,280),
                        (259,3,267), (260,2,261), (261,1,0)]:
    cost, used = min_pairs(n, messages)
    assert (used, cost.bit_length()) == (levels, bits)
    assert capacity(n, cost) >= messages
    if cost:
        assert capacity(n, cost-1) < messages
    print(n, used, cost)
```

## Sources

- D. J. Kleitman, “A conjecture of Erdős–Katona on commensurable pairs among subsets of an n-set,” Theory of Graphs, Tihany 1966, Akadémiai Kiadó (1968), 215–218. Historical attribution and a proof in a more general setting appear in [W. Samotij, Theorem 1](https://arxiv.org/abs/1708.02436).
- A. P. Dove, J. R. Griggs, R. J. Kang and J.-S. Sereni, [Supersaturation in the Boolean lattice](https://arxiv.org/abs/1303.4336), Theorem 1.2 and its tightness example, 2013 preprint.
- [Track PR #19](https://github.com/MuncleUscles/post-quantum-signatures/pull/19) defines the security surrogate and asks for the first-slope bound. [Track PR #52](https://github.com/MuncleUscles/post-quantum-signatures/pull/52) counts adjacent ranks in unequal chain products. The centered-family theorem used here is specifically Boolean.
