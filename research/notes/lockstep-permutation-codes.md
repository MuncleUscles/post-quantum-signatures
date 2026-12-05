# Exact padding thresholds for lockstep batches of hash-chain signatures

Consider radix-16, constant-work encodings for 256-bit digests. A vector lane holds one signature. In a stage each lane processes one complete hash chain. The next stage begins once the longest current chain finishes. Each verifier may reorder its own chains, carrying along the public chain index and endpoint. At widths of at least 15 lanes, the minimum possible worst-case number of extra vector hash steps is exactly 3 on 71 chains, 1 on 72 chains and 0 on 73 chains. With zero padding on 73 chains, the smallest possible common verification cost is 501 forward hash steps.

## Model

A word x has k residual chain lengths in {0,...,15}, and every word of a code has sum r. The message-to-word map is injective on 2^256 digests. Any such constant-rank code is an antichain: a coordinatewise comparison between equal-sum words forces equality. Every lane does r useful chain steps. If its batch takes T vector steps, padding is T−r per lane. The comparison counts unit vector hash instructions independent of hardware clock rates and network or key costs. Lanes may not switch to a new chain partway through a stage. PR 24 uses a pool of interchangeable lanes for a single signature; this model processes many signatures vertically.

## Sorting and the joint upper profile

Let A_j(x) count the chains of x of length at least j, for j=1,...,m (here m=15). For any batch B the exact minimum vector work is

    T(B) = sum over j of max over x in B of A_j(x).

At depth j every lane needs A_j(x) active stages. Hence at least the largest such number of stages must reach j. Summing over j bounds the vector work from below. Sorting every lane in decreasing length realizes the bound at every depth simultaneously: the active stages form nested initial segments. Original chain addresses travel with the jobs.

For a code C put E_j = max over C of A_j. At most m codewords witness all m maxima, one witness per threshold. They can appear together when batch width is at least m, filling extra lanes with arbitrary valid words. The worst-case vector work is then exactly sum E_j. This includes width 16. For smaller widths the same formula is always an upper bound on worst-case work; arbitrary global maxima need not co-occur.

For a padding budget s it follows that d=sum E_j−r is at most s. The deficits delta_j=E_j−A_j(x) are nonnegative and sum to this same d for every word. Thus the code occupies at most binom(m+d−1,d) distinct histograms. Given the profile E, deficits determine the histogram uniquely. With 0 padding all words must be permutations of a single histogram. Conversely, any constant-composition code admits a zero-padding schedule. For zero padding this converse and necessity already hold at width two, by considering every pair.

## A converse and a matching construction

A histogram of k symbols has k!/product(n_i!) permutations. Its largest possible size T_k occurs when the 16 multiplicities differ by at most one. If two counts differ by at least two, moving one occurrence from the larger to the smaller reduces the factorial denominator. This proves the universal capacity bound

    |C| ≤ binom(14+s,s) T_k.

For an achievable code choose an explicit envelope word with histogram n. Take all ordered words of rank sum(i n_i)−s whose sorted lengths lie coordinatewise below its sorted lengths. The code has padding at most s on every batch and has constant rank. With n_i=floor(k/16)+1 for the first k mod 16 digits and floor(k/16) otherwise, these capacities are obtained. Lower endpoints below are certified by the universal bound, and upper endpoints by this envelope.

| Chains | Minimum padding | Rank of the displayed construction | Number of words (rounded down in units of 2^256) |
|---:|---:|---:|---:|
| 70 | 4 to 5 | 490 | 1.815 |
| 71 | 3 | 498 | 2.615 |
| 72 | 1 | 507 | 1.351 |
| 73 | 0 | 516 | 1.631 |

For example at 71 chains the upper bound for padding two is only 0.932 times 2^256 (rounded upwards). At 73 chains a different histogram reduces the zero-padding rank from 516 to the optimum 501. No code with fewer than 73 chains has zero padding: 72 fail, and appending zero-length chains preserves a smaller code and schedule. For 32-byte chain elements the minimum zero-padding signature therefore carries 2,336 bytes of chain values, before metadata or authentication paths. PR 7's ordinary incomparable encoding fits in 66 chains at serial rank 442. The extra seven chains in this result buy the more restrictive lockstep guarantee.

To count a constructed envelope, let delta_0=delta_16=0. The actual count of digit i is n_i−delta_i+delta_(i+1). Process the digit values in order, selecting the next deficit and choosing which currently available positions receive that digit. A negative count contributes zero. At the final digit require a zero remaining deficit budget and assign the remaining positions. Each possible histogram and each ordering is counted exactly once. Selecting the first 2^256 words in lexicographic order defines a deterministic code; efficient implementations and their preprocessing cost are separate questions.

To minimize rank at zero padding, assign the largest multiplicities to the smallest digit values, using pairwise swaps. Enumerate the resulting nonincreasing partitions of 73 into 16 counts. A prefix can be pruned when even a balanced suffix makes its factorial denominator too large for 2^256 permutations. Exactly six partitions survive. The minimum-rank one has multiplicities (6,5,5,5,5,5,5,5,5,4,4,4,4,4,4,3), rank 501 and 125926628373824627099782945334057444533386426842385992285701721147965440000000 distinct permutations.

## Reproduce

The Python 3 block uses exact integer arithmetic. Direct enumeration of sorted words checks 320 small envelope counts. Independently, exhaustive stage assignments verify the sorted-stage formula for 220 small batches.

```python
from collections import Counter
from functools import cache
from itertools import combinations_with_replacement, permutations, product
from math import comb, factorial, prod

M = 2**256
def multinomial(hist):
    return factorial(sum(hist)) // prod(factorial(v) for v in hist)

def balanced(k,q):
    a,b=divmod(k,q)
    return [a+1]*b + [a]*(q-b)

def envelope(n,slack):
    # At the boundary between symbols j and j+1 choose the next deficit.
    @cache
    def count(j,prev,left,remaining):
        if j==len(n)-1:
            return int(left==0 and n[j]-prev==remaining)
        ways=0
        for nxt in range(left+1):
            used=n[j]-prev+nxt
            if 0<=used<=remaining:
                ways+=comb(remaining,used)*count(j+1,nxt,left-nxt,remaining-used)
        return ways
    return count(0,0,slack,sum(n))

def minimum_serial(k,q):
    fk=factorial(k)
    feasible=[]
    def visit(rem,slots,largest,denom,prefix):
        if rem>slots*largest: return
        tail=balanced(rem,slots) if slots else []
        if denom*prod(factorial(v) for v in tail)*M>fk:return
        if not slots:
            if rem==0:feasible.append((sum(i*v for i,v in enumerate(prefix)),prefix))
            return
        low=(rem+slots-1)//slots
        for v in range(low,min(largest,rem)+1):
            visit(rem-v,slots-1,v,denom*factorial(v),prefix+(v,))
    visit(k,q,k,1,())
    return min(feasible),len(feasible)

for k,lo,hi in [(70,4,5),(71,3,3),(72,1,1),(73,0,0)]:
    n=balanced(k,16)
    largest=multinomial(n)
    if lo:assert comb(14+lo-1,lo-1)*largest<M
    capacity=envelope(n,hi)
    assert capacity>=M
    print(k,lo,hi,capacity)

expected=(6,5,5,5,5,5,5,5,5,4,4,4,4,4,4,3)
assert minimum_serial(73,16)==((501,expected),6)
assert multinomial(expected)>=M

# Direct word enumeration validates the envelope recurrence.
checks=0
for q,k in [(3,4),(4,4)]:
    words=list(product(range(q),repeat=k))
    for e in combinations_with_replacement(range(q),k):
        n=[e.count(i) for i in range(q)]
        counts=Counter(sum(e)-sum(x) for x in words
                       if all(a<=b for a,b in zip(sorted(x),e)))
        for s in range(1+sum(e)):
            assert counts[s]==envelope(n,s)
            checks+=1
# Independently optimize all stage permutations for triples on a small grid.
jobs=list(combinations_with_replacement(range(3),3))
triples=0
for a,b,c in combinations_with_replacement(jobs,3):
    direct=min(sum(map(max,zip(a,y,z))) for y in permutations(b) for z in permutations(c))
    formula=sum(max(sum(x>=j for x in row) for row in (a,b,c)) for j in (1,2))
    assert direct==formula
    triples+=1
print("envelope checks and lockstep triples",checks,triples)
```

## Prior work and limitations

Constant-composition distribution matching, indexing permutation classes, and sorting WOTS chains before scheduling all predate this work. The claims here are the exact simultaneous-threshold formula in the specified stage model, the profile-deficit capacity argument, and the finite padding/serial frontiers. A construction showing four padding steps suffice or a converse excluding four at 70 chains remains open here. Real vectorized implementations may interleave, refill or regroup lanes. Digest encoding, endpoint compression, gather and scatter costs, signer work and signature security are outside the instruction count.

- [Schulte and Böcherer, Constant Composition Distribution Matching](https://arxiv.org/abs/1503.05133)
- [Message index aware multi-hash accelerator, US20190319799A1](https://patents.google.com/patent/US20190319799A1/en)
- [PR 24, parallel verification deadlines](https://github.com/MuncleUscles/post-quantum-signatures/pull/24)
- [PR 7, serial rank cutoff](https://github.com/MuncleUscles/post-quantum-signatures/pull/7)
