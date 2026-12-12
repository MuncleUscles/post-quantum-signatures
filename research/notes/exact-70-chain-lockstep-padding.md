# The exact lockstep padding threshold on 70 radix-16 chains is five

PR 33 introduced a stage-synchronous verification model in which each vector
lane holds one signature, each lane may reorder its complete hash-chain jobs,
and the next stage starts after the longest current job finishes. It left the
minimum worst-case padding on 70 radix-16 chains between four and five. This
note closes that gap.

For a deterministic injective constant-rank encoding of 256-bit digests into
70 chain lengths in `{0,...,15}`, at vector width at least 15, the minimum
worst-case padding is exactly **five vector hash iterations per lane**. PR 33's
balanced envelope constructs a cap-five code. The new converse is an exact
finite optimization showing that every cap-four envelope contains fewer than
`2^256` words.

## Profiles and envelopes

For a word `x`, let `A_j(x)` be the number of coordinates at least `j`, for
`j=1,...,15`. Sorting each lane's jobs in decreasing length gives exact batch
cost

    T(B) = sum_j max_{x in B} A_j(x).

For a code `C`, put `E_j=max_{x in C} A_j(x)`. At width at least 15, witnesses
for all 15 maxima can occur in one batch, so worst-case cost is `sum_j E_j`.
If every codeword has rank `r`, its padding is therefore

    d = sum_j E_j - r.

Let `n_0,...,n_15` be the digit histogram of the envelope determined by `E`.
For each codeword define `delta_j=E_j-A_j(x)`, with
`delta_0=delta_16=0`. Then every `delta_j` is nonnegative,
`sum_{j=1}^{15} delta_j=d`, and the codeword's digit histogram is

    h_i = n_i - delta_i + delta_{i+1}.

Consequently, the number of ordered words available under a fixed envelope
`n` at exact deficit `d` is

    F_d(n) = sum_delta 70! / product_i h_i!,

where the sum ranges over the weak compositions of `d` into 15 boundary
deficits that make every `h_i` nonnegative. Every code of padding `d` is a
subset of one such envelope slice.

## Exact cap-four optimum

Exhaustive branch and bound over all 16-part weak compositions of 70 gives

    max_n F_4(n)
      = 85963490012842702074665139439305256414857222166306346633835501842982912000000
      = 0.7423951893350875 * 2^256.

One maximizing envelope histogram is

    (4,4,5,4,4,5,4,5,4,4,5,4,4,5,4,5).

Thus padding four cannot encode all `2^256` digests. Smaller deficits are also
impossible. If `T_70` is the largest 16-symbol type class on 70 positions,
then any deficit-`d` envelope has at most `binom(14+d,d) T_70` words. At `d=3`
this is

    43024323958836152258511601844953384403088005183624386392551957913600000000000
      = 0.3715653136774973 * 2^256.

The cap-five balanced envelope from PR 33 has histogram
`(5,5,5,5,5,5,4,4,4,4,4,4,4,4,4,4)`, rank 490, and exact capacity

    210224957410237708948647372781058341499695699576034312610253702414068633600000
      = 1.8155381666823638 * 2^256.

Taking its first `2^256` ordered words in lexicographic order gives a
deterministic injective code. The lower and upper bounds match at five.

## Certificate and why its pruning is sound

The program below uses only Python 3 exact integers. `envelope` independently
checks the displayed optimizer. The global search fixes the envelope counts
from digit 0 upward and carries the exact weighted distribution of states
`(previous deficit, unused deficit, unassigned positions)`.

For pruning, `relaxed` permits each next-deficit branch to choose a different
future envelope suffix. A real envelope must share one suffix across all those
branches. The relaxed value is therefore an upper bound. The outer bound also
lets every current state choose its own suffix, another relaxation. A prefix
is pruned only when this upper bound is no larger than the independently
evaluated incumbent. The run checks 25,830 retained nodes and prunes 601,350
children. All branches are covered.

```python
from collections import defaultdict
from functools import cache
from math import comb, factorial, prod

M = 2**256
K = 70
Q = 16
D = 4
OPT = 85963490012842702074665139439305256414857222166306346633835501842982912000000
OPT_N = (4, 4, 5, 4, 4, 5, 4, 5, 4, 4, 5, 4, 4, 5, 4, 5)

def envelope(n, deficit):
    @cache
    def count(j, prev, left, remaining):
        if j == Q - 1:
            return int(left == 0 and n[j] - prev == remaining)
        total = 0
        for nxt in range(left + 1):
            used = n[j] - prev + nxt
            if 0 <= used <= remaining:
                total += comb(remaining, used) * count(
                    j + 1, nxt, left - nxt, remaining - used)
        return total
    return count(0, 0, deficit, K)

@cache
def relaxed(j, prev, left, remaining, n_remaining):
    if min(prev, left, remaining, n_remaining) < 0:
        return 0
    if j == Q - 1:
        return int(left == 0 and n_remaining - prev == remaining)
    answer = 0
    for n in range(n_remaining + 1):
        value = 0
        for nxt in range(left + 1):
            used = n - prev + nxt
            if 0 <= used <= remaining:
                value += comb(remaining, used) * relaxed(
                    j + 1, nxt, left - nxt, remaining - used,
                    n_remaining - n)
        answer = max(answer, value)
    return answer

def advance(states, n):
    out = defaultdict(int)
    for (prev, left, remaining), weight in states.items():
        for nxt in range(left + 1):
            used = n - prev + nxt
            if 0 <= used <= remaining:
                out[nxt, left - nxt, remaining - used] += (
                    weight * comb(remaining, used))
    return dict(out)

nodes = pruned = leaves = 0

def completion_bound(j, states, n_remaining):
    return sum(weight * relaxed(j, prev, left, remaining, n_remaining)
               for (prev, left, remaining), weight in states.items())

def search(j, states, n_remaining):
    global nodes, pruned, leaves
    nodes += 1
    if j == Q - 1:
        leaves += 1
        assert advance(states, n_remaining).get((0, 0, 0), 0) <= OPT
        return
    for n in range(n_remaining + 1):
        out = advance(states, n)
        if not out:
            continue
        if completion_bound(j + 1, out, n_remaining - n) <= OPT:
            pruned += 1
        else:
            search(j + 1, out, n_remaining - n)

assert sum(OPT_N) == K
assert envelope(OPT_N, D) == OPT
balanced = (5,) * 6 + (4,) * 10
type_max = factorial(K) // prod(factorial(v) for v in balanced)
assert comb(17, 3) * type_max < M
cap5 = envelope(balanced, 5)
assert OPT < M <= cap5
search(0, {(0, D, K): 1}, K)
print("cap-4 maximum", OPT)
print("ratio to 2^256", OPT / M)
print("cap-5 construction", cap5)
print("nodes, leaves, pruned", nodes, leaves, pruned)
print("relaxed cache", relaxed.cache_info())
```

The observed output is

```text
cap-4 maximum 85963490012842702074665139439305256414857222166306346633835501842982912000000
ratio to 2^256 0.7423951893350875
cap-5 construction 210224957410237708948647372781058341499695699576034312610253702414068633600000
nodes, leaves, pruned 25830 0 601350
relaxed cache CacheInfo(hits=10010074, misses=14906, maxsize=None, currsize=14906)
```

The zero terminal leaves mean the initial exact incumbent allowed every search
branch to be certified by an upper bound before depth 16. The incumbent itself
is checked directly by `envelope` before the search.

## Prior work, originality and limitations

PR 33 established the scheduling/profile model, the deficit recurrence, the
coarse converse, and the cap-five construction. This note's original result is
the exact global cap-four optimization and its branch-and-bound certificate,
which closes PR 33's stated 4-versus-5 gap. Constant-composition distribution
matching and sorting WOTS hash jobs predate both contributions.

The result requires deterministic injective constant-rank encoding, unit-cost
vector hashes, full-chain stages, no within-stage lane refill, and enough lanes
to combine the 15 profile witnesses. It is a combinatorial capacity theorem
for the stated verifier. It does not establish cryptographic unforgeability or
include gather, scatter, metadata, authentication, signer, or preprocessing
costs.

- [PR 33, exact lockstep padding on 71, 72 and 73 chains](https://github.com/MuncleUscles/post-quantum-signatures/pull/33)
- [Schulte and Böcherer, Constant Composition Distribution Matching](https://arxiv.org/abs/1503.05133)
- [Message index aware multi-hash accelerator, US20190319799A1](https://patents.google.com/patent/US20190319799A1/en)

