# Two lanes and three lanes have different optimal padding at 71 chains

A verifier can encode all 256-bit digests using 71 radix-16 hash chains and guarantee at most two extra vector hash iterations when it verifies two signatures together. Two are necessary. Increasing the batch to **three** makes three iterations necessary and sufficient, and three suffice at every larger width. This resolves the narrow-batch case left by the all-threshold-witness analysis in research PR #33. The construction for two lanes has residual rank 501. The construction attaining the optimum for every width of three or more has rank 498.

## Model and the pair metric

A residual word is an ordered list of 71 integers between 0 and 15. A code maps each digest injectively to a word and has a common rank r, the sum of each word's entries. Thus distinct words are incomparable under coordinatewise ordering. One vector lane verifies one signature from its own one-time key. Each lane may sort its chains while keeping the public chain index attached. A stage ends when every lane has finished its current chain. Every signature can appear in any batch, with repetitions allowed across independent keys.

Write a_j(x) for the number of chains of x with residual length at least j, for 1 ≤ j ≤ m. Here m=15. The profile a(x) has sum r. A batch B costs F(B)=sum_j max_{x in B} a_j(x) vector hash iterations. At depth j at least the indicated maximum number of stages must be active. Sorting each lane achieves all these maxima simultaneously, as in PR #33. Define D_b as the largest F(B)−r over batches of b, and D_all by taking the coordinatewise maxima over the entire code.

For a pair of profiles p,q, the padding is d(p,q)=sum |p_j−q_j|/2 because their sums are equal. This is the classical fixed-mass multiset distance applied to threshold counts. A profile uniquely specifies a histogram of residual lengths. At most T=71!/(5!^7 4!^9) ordered words have any one histogram. A transfer from a digit population at least two larger than another to the smaller population decreases the factorial denominator of the multinomial. Repeating proves the balanced maximum T.

## A lower bound at two lanes and a matching code

If every pair costs at most one padding iteration, fix a profile p in the code. Every other profile equals p+e_i−e_j for a unique ordered pair i≠j. Two distinct transfers have distance at most one exactly when they share the same positive index or the same negative index. Indeed the positive terms in the difference are e_i and the other transfer's negative index, and cancellation requires equal positive indices or equal negative indices. Thus the transfers share a common positive index or a common negative index: once two have, for example, the same positive index and different negative indices, a third without that positive index cannot share a negative index with both. Families with at most one transfer also satisfy the bound. There are at most m−1 distinct transfers and at most m profiles including p. Hence any such code has at most 15T < 2^256 words.

For the matching code take a center whose histogram has five copies of each digit 0 through 6 and four copies of 7 through 15. Include every ordered word of the center profile and every profile p+e_i−e_j with i≠j. All 211 profiles are valid: a unit profile increment moves one digit j−1 to j at its own threshold j, and a decrement makes the reverse move. Combined moves consume at most two copies of a digit. The center has at least four copies everywhere. Each profile has rank 501 and the triangle inequality bounds every pair's padding by two. Summing their multinomials gives exactly

    123180511514219315461118946372153803624204529243183057921060095769231360000000

ordered words, more than 2^256. Taking the first 2^256 by lexicographic order gives a deterministic injective code. Dropping words preserves its upper bound.

## Why a third signature forces another iteration

For any finite constant-rank code, if D_b < D_all, a batch attaining D_b has a coordinate maximum strictly below the global maximum. Add one word witnessing that coordinate. No maximum decreases, and the integer cost increases by at least one. Consequently D_(b+1) ≥ min(D_all, D_b+1). In particular a pair that exhibits two padding iterations either already covers the full envelope or can be extended to a triple costing at least three.

No feasible 71-chain code has D_all ≤ 2. For the global profile E, all deficits E−a(x) are nonnegative with the same sum D_all. For sum at most two **fixed for the code**, the largest possible number of distinct deficit vectors is binom(16,2)=120. Thus capacity is at most 120T < 2^256. Together with the pair lower bound this gives D_3 ≥ 3 for every feasible code, at every possible common rank.

For achievability, take the same central profile p and all words of profiles p−delta, where delta is nonnegative of sum three and the result is a valid profile. All resulting words have rank 498 and every batch lies under p, so its padding is at most three. The exact count below exceeds 2^256. Monotonicity in batch width proves optimality for every b≥3. Width one has zero padding by definition.

## Four lanes at 70 chains

PR #35 established the exact all-width envelope penalty of five on 70 chains using a finite certificate. At width four the same five are already necessary. At width two the minimum lies between three and four, inclusive; at width three it lies between four and five, inclusive. The lower bound uses the multilinear polynomial method of Alon, Babai and Suzuki.

Suppose the pair diameter is at most two. Each of the m profile coordinates ranges over an integer interval of span at most two: the increase at one coordinate cannot exceed the total positive change between two equal-rank profiles. Subtracting coordinate minima and unary-encoding each coordinate as an initial segment of its own interval embeds the profiles as distinct subsets of a ground set of size N≤30. They all have the same size w; for distinct S,T the quantity w−|S∩T| is their pair padding, either 1 or 2. For each S form the polynomial (z−1)(z−2), where z=w−sum of variables indexed by S. On the incidence vector of S its value is 2; on every other family member it is zero. The polynomials are therefore linearly independent as functions on the Boolean cube. Replacing squared variables by themselves gives degree at most two, a space of dimension at most 1+N+binom(N,2)≤466. Each profile has at most T70=70!/(5!^6 4!^10) words and 466T70<2^256. It follows that D_2≥3. Witness extension and PR #35 now give D_3≥4 and D_4≥5. The five-padding envelope of PR #33 supplies the matching upper bound at every width b≥4.

For the two-lane upper bound include the full radius-two family about the balanced 70-chain profile. Each possible combination of two increases and two decreases gives a profile at distance at most two from the center, so every pair costs at most four. The 11,341 distinct profiles give more than twice the needed word capacity at rank 495. The checker constructs them directly. The precise two- and three-lane thresholds at 70 chains remain open here.

## Verification

Run the following Python 3 block. The target-size calculation uses integer arithmetic. A second count works directly from the sorted digit lists for the two-lane construction. For an independent check of the lower bounds, the last loop exhausts every nonempty subfamily of each rank on a smaller grid. It checks the unit-diameter profile bound, strict growth until saturation, and the pair metric against optimal sorted stage work.

```python
from collections import Counter
from itertools import combinations, combinations_with_replacement as cwr, product
from math import factorial, prod

def profile(hist):
    return tuple(sum(hist[j:]) for j in range(1, len(hist)))

def histogram(p, k):
    boundaries = (k,) + tuple(p) + (0,)
    return tuple(a-b for a, b in zip(boundaries, boundaries[1:]))

def weight(hist):
    return factorial(sum(hist)) // prod(factorial(a) for a in hist)

k, m, target = 71, 15, 2**256
center = (5,)*7 + (4,)*9
p = profile(center)
T = weight(center)
assert sum(p) == 501 and 15*T < 120*T < target
pair_profiles = {p}
for i, j in product(range(m), repeat=2):
    if i != j:
        q = list(p)
        q[i] += 1
        q[j] -= 1
        pair_profiles.add(tuple(q))
assert len(pair_profiles) == 211
pair_count = sum(weight(histogram(q, k)) for q in pair_profiles)
assert pair_count == 123180511514219315461118946372153803624204529243183057921060095769231360000000
digits = tuple(d for d, n in enumerate(center) for _ in range(n))
direct = {digits}
for i, a in enumerate(digits):
    for j, b in enumerate(digits):
        if i != j and a < m and b > 0:
            x = list(digits)
            x[i], x[j] = a+1, b-1
            direct.add(tuple(sorted(x)))
assert sum(factorial(k)//prod(factorial(c) for c in Counter(x).values())
           for x in direct) == pair_count

wide_count = 0
for indices in cwr(range(m), 3):
    q = list(p)
    for i in indices:
        q[i] -= 1
    h = histogram(q, k)
    if min(h) >= 0:
        wide_count += weight(h)
assert pair_count >= target and wide_count >= target
print("15T, 120T, pair capacity, all-width capacity:", 15*T, 120*T, pair_count, wide_count)

center70 = (5,)*6 + (4,)*10
assert 466*weight(center70) < target
p70 = profile(center70)
pairs = list(cwr(range(m), 2))
family70 = set()
for a,b in pairs:
    for i,j in pairs:
        q = list(p70)
        q[a] += 1
        q[b] += 1
        q[i] -= 1
        q[j] -= 1
        family70.add(tuple(q))
capacity70 = sum(weight(histogram(q,70)) for q in family70)
assert len(family70) == 11341 and sum(p70) == 495
assert capacity70 == 274057509626369966373215919963338798745000038114429940034771891345075200000000
assert capacity70 > 2*target

# Sorted length lists represent all profiles at k=4, m=3.
for rank in range(13):
    words = [x for x in cwr(range(4), 4) if sum(x) == rank]
    for size in range(1, len(words)+1):
        for family in combinations(words, size):
            def pad(batch):
                return sum(map(max, zip(*batch))) - rank
            for x, y in combinations(family, 2):
                px, py = (profile(tuple(z.count(j) for j in range(4))) for z in (x, y))
                assert 2*pad((x, y)) == sum(abs(a-b) for a,b in zip(px, py))
            D = [max(map(pad, combinations(family, b))) for b in range(1, size+1)]
            assert all(y >= min(D[-1], x+1) for x, y in zip(D, D[1:]))
            if size > 1 and D[1] <= 1:
                assert size <= 3
```

## Sources and scope

The wide-batch scheduling formula and the deficit construction come from track PR #33. Kovačević and Tan develop the fixed-mass multiset metric. Schulte and Böcherer describe constant-composition distribution matching. The new result here is the exact dependence on batch width at 71 chains, including the two-lane construction and the proof that three witnesses suffice for the converse. All byte transport, hardware utilization, digest hashing, endpoint authentication and implementation costs are outside this count. No ordinary standardized signature format is changed by this calculation.

- https://github.com/MuncleUscles/post-quantum-signatures/pull/35
- https://doi.org/10.1016/0097-3165(91)90058-O
- https://github.com/MuncleUscles/post-quantum-signatures/pull/33
- https://arxiv.org/abs/1612.08837
- https://arxiv.org/abs/1503.05133
