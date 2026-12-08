# A 99% Merkle-helper budget for a 32-of-96 signature roster

For a uniformly chosen 32-member signer subset of a fixed, ordered 96-member roster, the sharp 99%-coverage multiproof budget is **44 helper digests** for a 32+64 root split and **47** for recursive near-halving. At 32 bytes per digest, the budgets are **1,408 and 1,504 bytes**. The first layout therefore saves 96 bytes at this coverage target. The signer header, signer records and signature payload are fixed across this comparison.

## Layout and cost

Use the same layouts and without-replacement workload as [PR #172](https://github.com/MuncleUscles/post-quantum-signatures/pull/172). The 32+64 tree joins two perfect subtrees. For near-halving, a node of size n > 1 splits into sizes floor(n/2) and ceil(n/2). A multiproof sends the hash of every maximal subtree containing no signer whose parent contains at least one signer, following the packet model of [PR #161](https://github.com/MuncleUscles/post-quantum-signatures/pull/161). Each such subtree contributes one helper. Parent hashing uses H + 31 binary node hashes when H helpers and 32 selected leaves are folded to the root. The respective 99% budgets for these hashes are consequently 75 and 78, excluding leaf computation and signature verification.

For a subtree T, write D(T,k,h) for the number of ways to select k of its leaves that require h helpers within T. Use D(T,0,0)=1 as a recursion convention so the parent accounts for the empty child. For k > 0 and children L,R, split k as i+j. If exactly one child has zero selected leaves, shift the helper count up by one. If both children contain selected leaves, add their helper counts without a shift. Multiply child multiplicities and sum over all splits. This is exact because the two selected leaf sets determine the parent subset uniquely. In contrast to the means in #172, preserving all coefficients gives the exact overflow count at any budget. [PR #79](https://github.com/MuncleUscles/post-quantum-signatures/pull/79) gives percentile budgets for perfect trees and independent wallet roots. Here the competing shapes each authenticate one unpadded 96-member committee.

## Exact cutoffs

There are 29,701,747,773,016,666,409,906,415 equally likely subsets. For each shape, the first budget meeting the target is the first h for which 100 times the count of subsets with more than h helpers is at most this denominator.

| Roster shape | Budget just below cutoff | Overflow count | Sharp 99% budget | Overflow count |
| --- | ---: | ---: | ---: | ---: |
| 32+64 | 43 | 400,876,167,139,044,706,222,080 | **44** | 112,220,662,582,245,744,181,248 |
| Recursive near-halving | 46 | 419,081,253,762,712,201,461,760 | **47** | 182,373,353,592,364,533,678,080 |

This is an authentication-packet resource bound under uniform signer selection. It leaves signer security, signature parameters, and EVM gas outside the model. The 96-byte difference applies to helper reservation at the named percentile. It is not a per-packet guarantee.

## Reproduction

Run the Python 3 block below. The independent small-case oracle enumerates signer subsets and counts off-path siblings directly from path prefixes. It compares every subset size for every ordered full binary tree shape through seven leaves. The production comparison checks every 32-of-96 count in the two distributions and confirms both strict percentile cutoffs using integers.

```python
from collections import Counter
from functools import cache
from itertools import combinations
from math import comb


@cache
def balanced(n):
    if n == 1:
        return None
    return balanced(n // 2), balanced(n - n // 2)


@cache
def shapes(n):
    if n == 1:
        return (None,)
    return tuple(
        (left, right)
        for size in range(1, n)
        for left in shapes(size)
        for right in shapes(n - size)
    )


@cache
def distribution(tree, selected):
    if selected == 0:
        return {0: 1}
    if tree is None:
        return {0: 1} if selected == 1 else {}
    left, right = tree
    result = Counter()
    for i in range(selected + 1):
        j = selected - i
        extra = int(i == 0 or j == 0)
        for a, x in distribution(left, i).items():
            for b, y in distribution(right, j).items():
                result[a + b + extra] += x * y
    return result


def leaf_paths(tree, path=()):
    if tree is None:
        return [path]
    return leaf_paths(tree[0], path + (0,)) + leaf_paths(tree[1], path + (1,))


def direct_helpers(paths):
    marked = {path[:i] for path in paths for i in range(len(path) + 1)}
    siblings = {p[:-1] + (1 - p[-1],) for p in marked if p}
    return len(siblings - marked)


checked = 0
for n in range(1, 8):
    for tree in shapes(n):
        paths = leaf_paths(tree)
        for k in range(n + 1):
            brute = Counter(direct_helpers(s) for s in combinations(paths, k))
            assert distribution(tree, k) == brute
            checked += 1

total = comb(96, 32)
assert total == 29701747773016666409906415
cases = [
    ((balanced(32), balanced(64)), 44,
     400876167139044706222080, 112220662582245744181248),
    (balanced(96), 47,
     419081253762712201461760, 182373353592364533678080),
]
for tree, limit, expected_before, expected_at in cases:
    hist = distribution(tree, 32)
    assert sum(hist.values()) == total
    before = sum(count for h, count in hist.items() if h > limit - 1)
    at = sum(count for h, count in hist.items() if h > limit)
    assert (before, at) == (expected_before, expected_at)
    assert 100 * at <= total < 100 * before
    print(f"Sharp 99% budget: {limit} helpers, {32 * limit} bytes")
print(f"Verified {checked} shape/weight cases by exhaustive enumeration")
```
