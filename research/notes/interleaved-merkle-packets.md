# Exact packet boundaries for interleaved signing wallets

A block builder receives a fixed sequence of wallet/leaf pairs. It may cut this sequence into packets of at most C transactions. Packets verify independently against the public roots. If packet boundaries are free to move, which cuts minimize a fixed header plus the cost of the authentication witness and its verification? PR #30 solves a consecutive single-wallet variant. Here wallets may interleave, trees have arbitrary individual heights and leaf indices need not be consecutive. The algorithm returns globally optimal cuts in O(n(H+1) log(n+1)) operations, independent of the packet cap, for maximum tree height H.

## Packet cost as a signed sum of distinct features

For a packet let A be its number of active wallet roots, L its number of distinct queried leaves, and I the number of marked internal addresses, counted per wallet. Mark every prefix of each queried leaf. The marked forest has I+L vertices and I+L-A edges. The I internal vertices have 2I child slots. Therefore the number B of missing children is exactly

    B = I - L + A.

Those missing children are the addressed helper digests for complete paths (PR #41). A bottom-up batch verifier evaluates exactly I parent hashes. This counts each marked internal address once even if multiple transactions use it. It also accounts for height-zero trees: I=0 and the single leaf is its own root. Duplicate addresses affect neither count; transaction-level checks must still run as required.

With wire price u, parent-hash price v, and fixed per-packet overhead F, the objective per nonempty packet is F + uB + vI. This equals F plus the sum of weights of the following **distinct** features.

|Feature|Weight|Identity|
|---|---:|---|
|Active wallet|u|Wallet and a reserved tag|
|Queried leaf|-u|Wallet and leaf address|
|Marked internal node|u+v|Wallet and internal address|

An address-free helper format or separately known positions are assumed for byte accounting. Units may be bytes alone (v=0) or an explicitly chosen common objective. Fees and weights are fixed across packets here.

## Last occurrence and shortest-path recurrence

Number transactions 1 through n. Let D(r) be the optimum for prefix 1..r and D(0)=0. For every candidate cut s<r the score is D(s)+F plus the feature cost of packet (s,r]. When processing position r, insert start s=r-1 with score D(r-1)+F. For each feature present at r, let t be its last previous position, or zero. Add its weight to all starts in the half-open interval [t,r), then set its last occurrence to r. Indeed, precisely when s>=t the feature was absent from (s,r-1]. This includes a negative update when a newly distinct leaf is opened. Query the minimum score and its cut index over max(0,r-C)<=s<r. This is D(r): every feasible nonempty last packet occurs once, and its preceding packets can be replaced by an optimum for the prefix. Induction proves the algorithm and backtracking produces the cuts.

A range-add/range-min segment tree takes O(log(n+1)) time per operation, including the argmin. A height-h opening contributes h+2 features. Space is O(n+U) for U distinct features seen and O(H) temporary space. These bounds count fixed-size index and price arithmetic, with expected constant-time dictionary access; alternatively feature IDs can be preindexed or looked up in an ordered dictionary with its own search cost. The segment array begins at zero: no position r-1 has been updated before iteration r, and the query excludes all future starts. The code stores minimum values relative to ancestor lazy additions.

## Examples and scope

With two height-2 wallets, the ordered list (A,3),(B,3),(B,2), cap 2, a 16-byte header and 32-byte helper digests, the full-first cut sends 224 bytes (6 helpers). Cutting after the first transaction sends 128 bytes (3 helpers). Both use two packets. Equal numeric indices in different wallets are different addresses.

The certificate also fixes an eight-wallet schedule of 4,096 distinct height-20 signing leaves, with sequential allocation within each wallet, interleaved in reproducible bursts. The cap is 64. Here “bytes” are header and helper digests. The hash column counts verifier parent evaluations in the chosen byte optimum; it is not an extra term in these rows.

|Header bytes|Optimal packets|Optimal helpers|Parent hashes|Optimal bytes|Fill-to-cap bytes|Saved bytes|
|--:|--:|--:|--:|--:|--:|--:|
|64|81|4,800|8,651|158,784|190,208|31,424|
|1,024|71|4,937|8,782|230,688|251,648|20,960|
|8,192|65|5,345|9,171|703,520|710,400|6,880|

This is an illustrative workload with fixed public addresses. Savings depend on arrival order and wallet concentration. For a different workload the algorithm can prefer filling every packet. It assumes no cross-packet cache, reordering, or hard per-packet byte constraint. It does not change signature security or give a complete block verification cost.

## Prior work and verification

Octopus supplies authentication-path sharing. PR #41 supplies the per-packet boundary minimum. PR #30 optimizes cuts using an additive boundary identity for consecutive leaves of one wallet. PR #60 allows information to persist across deadlines, a different verifier model. The range-distinct last-occurrence sweep and lazy segment tree are standard; the contribution here is the signed feature representation, its cap-independent optimization for arbitrary ordered forests, and the checked cost comparisons. The following Python 3 certificate verifies the optimizer and the cuts against independent explicit sibling scans and a quadratic last-cut reference on 3,069 small instances. It includes duplicate indices across wallets, repeated query addresses, empty inputs, zero-height trees and mixed work/wire objectives.

```python
from itertools import product
from math import inf
from random import Random


class RangeMin:
    """Range addition and minimum (score, cut). Intervals are half open."""
    def __init__(self, n):
        self.size = 1 << (n-1).bit_length()
        s = self.size
        self.lazy = [0]*(2*s)
        self.val = [(inf, n)]*s + [(0,i) for i in range(s)]
        for p in range(s-1, 0, -1):
            self.val[p] = min(self.val[2*p:2*p+2])

    def visit(self, a, b, delta=None, p=1, lo=0, hi=None):
        if hi is None:
            hi = self.size
        if b <= lo or hi <= a:
            return (inf, self.size)
        if a <= lo and hi <= b:
            if delta is not None:
                self.lazy[p] += delta
                score, cut = self.val[p]
                self.val[p] = (score + delta, cut)
            return self.val[p]
        mid = (lo+hi)//2
        left = self.visit(a,b,delta,2*p,lo,mid)
        right = self.visit(a,b,delta,2*p+1,mid,hi)
        if delta is None:
            score, cut = min(left,right)
            return (score + self.lazy[p],cut)
        score, cut = min(self.val[2*p:2*p+2])
        self.val[p] = (score + self.lazy[p],cut)


def optimize(q, heights, cap, wire, work, header):
    if not q:
        return 0, []
    assert cap >= 1
    tree, last, back, score = RangeMin(len(q)), {}, [0], 0
    for r, (wallet, x) in enumerate(q, 1):
        tree.visit(r-1,r,score + header)
        leaf = (1 << heights[wallet]) + x
        features = [(0,wire), (leaf,-wire)]
        node = leaf//2
        while node:
            features.append((node,wire+work))
            node //= 2
        for address, weight in features:
            key = (wallet,address)
            tree.visit(last.get(key,0),r,weight)
            last[key] = r
        score, cut = tree.visit(max(0,r-cap),r)
        back.append(cut)
    r, ends = len(q), []
    while r:
        ends.append(r)
        r = back[r]
    return score, list(reversed(ends))


def direct(q, heights):
    helpers = hashes = 0
    for wallet in {w for w,_ in q}:
        touched = {x for w,x in q if w == wallet}
        for _ in range(heights[wallet]):
            helpers += sum((x ^ 1) not in touched for x in touched)
            touched = {x//2 for x in touched}
            hashes += len(touched)
    return helpers, hashes


def cost(q, heights, ends, wire, work, header):
    start, helpers, hashes = 0, 0, 0
    for end in ends:
        b, i = direct(q[start:end], heights)
        helpers += b
        hashes += i
        start = end
    return (len(ends)*header + wire*helpers + work*hashes, helpers, hashes, len(ends))


def reference(q, heights, cap, wire, work, header):
    # Independent last-cut DP with explicit sibling scans for every segment.
    opt = [0]
    for r in range(1,len(q)+1):
        opt.append(min(opt[s]+cost(q[s:r],heights,[r-s],wire,work,header)[0]
                       for s in range(max(0,r-cap),r)))
    return opt[-1]


def verify():
    H, letters = [0,2,2], [(0,0),(1,0),(1,1),(2,0)]
    count = 0
    for length in range(5):
        for seq in product(letters,repeat=length):
            for cap in (1,2,3):
                for wire,work,header in ((1,0,0),(0,1,1),(2,3,7)):
                    args = H, cap, wire, work, header
                    score, ends = optimize(seq,*args)
                    assert score == reference(seq,*args) == cost(seq,H,ends,wire,work,header)[0]
                    assert (ends[-1] if ends else 0) == length
                    assert all(0<b-a<=cap for a,b in zip([0]+ends,ends))
                    count += 1
    print('small cases',count)
    # No repeated leaf in this mixed-wallet workload. Random only chooses
    # burst lengths and wallet order. Each wallet uses its next leaf in turn.
    gen, H = Random(107), [20]*8
    q, next_leaf = [], [9+37*w for w in range(8)]
    while len(q)<4096:
        w = gen.randrange(len(H))
        for _ in range(min(gen.randint(2,22),4096-len(q))):
            q.append((w,next_leaf[w]))
            next_leaf[w] += 1
    for fee in (64,1024,8192):
        cap, wire, work = 64, 32, 0
        score, ends = optimize(q,H,cap,wire,work,fee)
        answer = cost(q,H,ends,wire,work,fee)
        greedy = cost(q,H,list(range(cap,len(q),cap))+[len(q)],wire,work,fee)
        assert score == answer[0] <= greedy[0]
        print('header, optimum, fill-to-cap',fee,answer,greedy)
    print('tiny',optimize([(0,3),(1,3),(1,2)],[2,2],2,32,0,16))


if __name__ == '__main__':
    verify()
```
