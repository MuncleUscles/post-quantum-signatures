# The optimal 32-of-96 Merkle roster survives every overlap of two cached quorums

Two successive 32-signer quorums authenticate against one fixed 96-leaf roster root. Retain authenticated hashes between deadlines and condition on exactly `r` shared signers. For every `r` from 0 to 32, the unique optimal full binary tree shape up to child ordering joins perfect trees of 32 and 64 leaves. This extends the one-quorum mean optimum to every fixed-overlap distribution in the two-quorum setting. The expected total helper cost itself is nonmonotone. Its maximum over `r` occurs at `r=3`, with about 50.482640 digests. At 32 bytes per helper digest, the optimal shape saves up to 45.507512 expected helper bytes over recursive near-halving, attained at `r=27`.

## Model

The root and signer-to-leaf map stay fixed. The verifier initially knows the root and then retains node hashes authenticated by the previous proof. A cache lookup identifies both the roster root and node address. A trusted subtree digest lets the verifier authenticate an opening below it by hashing to that digest. It does not reveal either child. The cost is the number of addressed helper digests transmitted by the two deadlines. The verifier obtains the queried leaf commitments as inputs to the inclusion check, and every round still verifies the signatures for that round's message. Hashing is forward only. A cached branch or leaf commitment is reusable within this model after authentication to the same fixed root.

For global roster size `n`, draw the first quorum `A` uniformly among the `k`-subsets. Choose `r` of its elements uniformly and independently choose `k-r` elements of its complement uniformly to form `B`. This yields the uniform distribution over ordered `(A,B)` pairs subject to `|A ∩ B|=r`. Each `A` has exactly `C(k,r) C(n-k,k-r)` choices for `B`. The feasible range is `max(0,2k-n) <= r <= k` for `1 <= k <= n`. This conditions on overlap rather than assuming independent or Bernoulli arrivals.

We use the fixed-schedule addressed-helper optimum characterized in [PR #60](https://github.com/MuncleUscles/post-quantum-signatures/pull/60). At each internal node that is reached, charge one helper if the first visit reaches exactly one child, and zero if that visit reaches both. If only one child is reached, the other child's digest is supplied, then both child hashes are authenticated. Later descents can use them as anchors. The rule agrees with the ordinary union frontier plus one helper for a fork whose two children are first queried at different deadlines. PR #60 also supplies the lower bound against prefetching helpers under this forward-hashing model. The tree-optimization result below uses this rule as a mathematical input and adds an overlap distribution and a global shape certificate.

## Exact recurrence and proof

Write `C(N,m)` for the binomial coefficient, zero for infeasible arguments, and `g(N,m,x)=C(N-x,m)/C(N,m)` for the probability a uniform sample of size `m` misses a set of size `x`. For a split with child sizes `a,b` and `s=a+b`, the probability of visiting precisely one child is `g(N,m,a)+g(N,m,b)-2g(N,m,s)`. This is inclusion-exclusion on the two child-miss events.

The first round incurs that cost with `(N,m)=(n,k)`. The second round can incur a charge at this node only if `A` missed the entire `s`-leaf subtree. Given that miss, all `r` repeated signers are outside it, and its leaves lie in the `n-k` complement of `A`. The `k-r` new signers are uniform in that complement. Thus the exact mean split cost is

```
c(a,b) = g(n,k,a) + g(n,k,b) - 2g(n,k,s)
       + g(n,k,s) * (g(n-k,k-r,a) + g(n-k,k-r,b) - 2g(n-k,k-r,s)).
```

If the first-round miss is impossible the entire second term is zero. The formula also handles `r=k`, where each reachable first-round miss gives zero second-round cost. By linearity of expectation, the mean for the tree is the sum over internal splits. No independence across nodes is needed.

After multiplying by the common denominator `D=C(n,k) C(n-k,k-r)`, every split cost is an integer `w(a,b)`. Let `V[s]` be the minimum scaled sum over full ordered binary trees with `s` leaves. The global values `n,k,r` remain fixed when computing each smaller subtree. Then `V[1]=0` and

```
V[s] = min_{1 <= a < s} (V[a] + V[s-a] + w(a,s-a)).
```

Every tree with `s` leaves has one of these root splits. By induction its two child costs are bounded below by the two entries, and an optimal pair of children attains the candidate. Counting multiplicatively over children and summing over minimizing root splits counts each ordered minimizer once. At `n=96,k=32`, the exact certificate below counts two ordered trees, both with perfect child subtrees of sizes 32 and 64. These differ only in root child order. The certificate considers all 33 feasible overlaps. It implies that the same tree is optimal for any mixture of overlaps if the conditional quorum law stays uniform.

## Results and checks

Each number below is an expected count of addressed helper digests across both deadlines. Recursively splitting a subtree into `floor(s/2)` and `ceil(s/2)` defines near-halving. Values in this table are rounded for display. The certificate uses exact comparisons.

| Overlap `r` | Optimum | Near-halving | Mean bytes saved vs near-halving |
| ---: | ---: | ---: | ---: |
| 0 | 50.345158 | 51.388769 | 33.395551 |
| 3 | 50.482640 | 51.585770 | 35.300178 |
| 16 | 48.370855 | 49.709636 | 42.840973 |
| 27 | 42.279336 | 43.701445 | 45.507512 |
| 32 | 37.783597 | 39.185301 | 44.854549 |

At full overlap the optimum numerator is `1122238859424160118535377273` and the denominator is `29701747773016666409906415`, matching [PR #172](https://github.com/MuncleUscles/post-quantum-signatures/pull/172) exactly. The one-quorum 99th-percentile budgets in [PR #184](https://github.com/MuncleUscles/post-quantum-signatures/pull/184) concern a different objective. [PR #234](https://github.com/MuncleUscles/post-quantum-signatures/pull/234) treats adversarial response pools and adaptive quorum selection. [PR #223](https://github.com/MuncleUscles/post-quantum-signatures/pull/223) counts stake-conditioned one-quorum helper costs. The result here concerns a cold first quorum followed by a warm second quorum, with exact overlap conditioning.

Independent checks used explicit addressed cache traversal on all 65 ordered trees through six leaves and all 42,669 ordered quorum pairs across those trees. The resulting 838 exact expectations matched the split formula. Direct tree enumeration also verified the optimum, minimizing tree count and witness for all 43 small population/quorum/overlap combinations. A separate recurrence obtained probabilities by first drawing `U=A∪B` of size `2k-r` and then `A` inside `U`. It matched all 150,480 split costs and the 33 full-size certificates. In that derivation a split contributes when `U` touches just one child or when `U` touches both and `A` touches just one. For example, conditional on `U` avoiding the left child, `A` is uniform among `k` leaves outside the left child. This provides a second way to count the required intersections.

## Self-contained certificate (Python 3 standard library)

Save the block as `certificate.py` and run `python3 certificate.py`. It prints each overlap, both exact expected digest counts, the number of optimal ordered shapes, and one witness. `P` marks a perfect subtree in a decoded witness.

```python
from fractions import Fraction
from math import comb

n, k = 96, 32


def choose(population, draws):
    return comb(population, draws) if 0 <= draws <= population else 0


def certify(r):
    A = [choose(n - s, k) for s in range(n + 1)]
    B = [choose(n - k - s, k - r) for s in range(n + 1)]
    den = A[0] * B[0]

    def weight(a, b):
        s = a + b
        return (A[a] + A[b] - 2*A[s])*B[0] + A[s]*(B[a] + B[b] - 2*B[s])

    best = {1: 0}
    near_half = {1: 0}
    count = {1: 1}
    witness = {1: '1'}
    for s in range(2, n+1):
        candidates = [(best[a]+best[s-a]+weight(a,s-a), a) for a in range(1,s)]
        best[s], a = min(candidates)
        count[s] = sum(count[x]*count[s-x] for v,x in candidates if v == best[s])
        left, right = witness[a], witness[s-a]
        witness[s] = f'P{s}' if left == right and (left == '1' or left.startswith('P')) else f'({left},{right})'
        x, y = s//2, s-s//2
        near_half[s] = near_half[x]+near_half[y]+weight(x,y)
    assert best[n] == near_half[32]+near_half[64]+weight(32,64)
    assert (count[n], witness[n]) == (2, '(P32,P64)')
    return Fraction(best[n],den), Fraction(near_half[n],den), count[n], witness[n]


rows = [certify(r) for r in range(33)]
assert max(range(33),key=lambda r:rows[r][0]) == 3
assert max(range(33),key=lambda r:rows[r][1]-rows[r][0]) == 27
assert rows[32][0] == Fraction(1122238859424160118535377273,29701747773016666409906415)
for r,row in enumerate(rows):
    print(r,*row)
```

## Limitations

This is an exact mean witness-size theorem under the specified equal-cardinality sampling law, fixed roster and full authenticated cache. It excludes cache capacity and memory traffic, hash computation costs, per-packet address or signature bytes, verifier gas, adversarial or weighted signer selection, quorum tail guarantees, cache invalidation after roster changes, and full signature unforgeability. Fractional bytes describe an expectation; each individual helper digest still transmits a whole 32-byte value in the stated conversion.
