# Global-quota sampling changes Merkle-multiproof packet tails

## Result

The credited note *Exact tail sizes for Merkle authentication across independent wallets*
computes the exact multiproof-boundary law when each wallet has a **fixed** quota of
distinct leaves (e.g. 16 leaves in each of 4 wallets). It explicitly records a second,
different workload and leaves it uncomputed: "If instead exactly m leaf addresses are
chosen uniformly across the entire forest ... these ensembles can require different
packet budgets." This note computes that **global-quota** law exactly.

For 64 leaves drawn uniformly without replacement from the whole forest of `W`
independent height-20 wallets, the smallest 99%-coverage helper budgets are

| Wallets W | Min | Mean | Median | 95% | 99% | Max |
|--:|--:|--:|--:|--:|--:|--:|
| 1 | 14 | 839.7882 | 840 | 856 | 861 | 896 |
| 4 | 14 | 967.7680 | 968 | 984 | 989 | 1024 |

The `W = 1` row reproduces the credited fixed-quota row exactly (mean 839.7882,
99% = 861), which is the consistency check. The `W = 4` row differs from the
credited *fixed* 16-per-wallet row (mean 969.9599, 99% = 991): under a global
quota the wallet occupancies fluctuate, so the 99% packet is **989 digests,
two fewer** (64 bytes at 32 B/digest). This establishes the credited note's
conjecture that the two ensembles require different budgets.

## Model and counting law

A wallet is a perfect binary tree of height `h` with `2^h` labelled leaves. A
batch draws `m` distinct leaves uniformly from the union of `W` wallets. The
verifier sees the ordered addresses and reconstructs each wallet's paths with a
cold cache: one digest per unmarked child of a marked parent, where a node is
marked if its subtree contains a query. This is the standard uncached
multiproof boundary and is minimal for complete-path reconstruction (track PR
#41). Duplicate addresses are collapsed; the boundary depends only on the
distinct set.

Let `F(h,j;z) = sum_S z^{b(S)}` over `j`-subsets `S` of one height-`h` tree, with
`b(S)` the boundary. The credited note gives the subtree recurrence with
`F(h,0)=1`, `F(0,1)=1`. Define `Q(h;x,z) = sum_{j>=1} x^j F(h,j;z)`. Summing the
subtree recurrence over all quotas gives the single-tree identity

    Q(0) = x,     Q(h) = 2*z*Q(h-1) + Q(h-1)^2.

For `W` independent wallets the bivariate counting function is `(1 + Q(h))^W`.
Therefore the global-quota boundary law is

    Pr[B = b] = [x^m z^b] (1 + Q(h))^W  /  C(W * 2^h, m).

At `z = 1` this normalizes to `C(W*2^h, m)`, the number of `m`-subsets of the
whole forest. The fixed-quota law of the credited note is instead the product
`prod_w F(h, m_w; z) / prod_w C(2^h, m_w)`; the two coincide only for `W = 1`
(or when every occupancy is forced to a constant).

## Mean check

For one wallet with `j` global draws, a specified depth-`d` node (subtree size
`2^{h-d}`) is a helper exactly when all draws miss that subtree but not all miss
its parent. Summing over the `2^d` nodes at depth `d` gives the expected boundary

    E[b] = sum_{d=1..h} 2^d [ (1 - 2^{-d})^m - (1 - 2^{1-d})^m ].

Under the global quota the per-wallet counts are random (multivariate
hypergeometric), so the block mean is obtained by averaging the single-wallet
formula over the occupancy law. Independent recomputation from the packed
coefficients agrees with this mean.

## Reproduction

Python 3, standard library only. coefficients are packed into fixed-width
integer digits; the width `C(64*2^20,64).bit_length()+2` exceeds every
coefficient, so no digit carries. The program asserts the histogram sums to
`C(W*2^20,64)` and prints the table above.

```python
from math import comb

def build(h, mleaf=64):
    width = comb(64*(1<<h), mleaf).bit_length() + 2
    radix = 1 << width
    z = radix
    Q = [0]*(mleaf+1); Q[1] = 1          # Q(0) = x
    for _ in range(1, h+1):
        nxt = [0]*(mleaf+1)
        for d in range(1, mleaf+1):
            nxt[d] = 2*z*Q[d]            # 2 z Q
        for i in range(1, mleaf+1):
            if not Q[i]: continue
            for j in range(1, mleaf+1-i):
                if not Q[j]: continue
                nxt[i+j] += Q[i]*Q[j]    # Q^2
        Q = nxt
    return Q, width, radix

def pow_forest(Q, W, mleaf=64):
    P = [0]*(mleaf+1); P[0] = 1
    for d in range(1, mleaf+1): P[d] = Q[d]
    def mul(A, B):
        C = [0]*(mleaf+1)
        for i in range(mleaf+1):
            if not A[i]: continue
            for j in range(mleaf+1-i):
                if not B[j]: continue
                C[i+j] += A[i]*B[j]
        return C
    R = P[:]; e = W-1; base = P
    while e:
        if e & 1: R = mul(R, base)
        e >>= 1
        if e: base = mul(base, base)
    return R[mleaf]

def unpack(v, width, n=1320):
    radix = 1 << width; out = []
    for _ in range(n):
        out.append(v & (radix-1)); v >>= width
    assert v == 0
    return out

def report(W, h=20, m=64):
    Q, width, _ = build(h)
    hist = unpack(pow_forest(Q, W), width)
    total = comb(W*(1<<h), m)
    assert sum(hist) == total
    def q(p):
        run = 0
        for b in range(len(hist)):
            run += hist[b]
            if 100*run >= p*total: return b
    mean = sum(b*c for b,c in enumerate(hist))/total
    nz = [b for b,c in enumerate(hist) if c]
    return (min(nz), round(mean,4), q(50), q(95), q(99), max(nz))

for W in (1, 4):
    print(W, report(W))
```

The identity `Q(h) = 2zQ(h-1) + Q(h-1)^2` and the `W=1` row were also checked by
exhaustive enumeration of subsets for heights 0..4 and all quotas.

## Prior art and attribution

The boundary object, minimality and fixed-quota counting polynomial are from the
credited note *Exact tail sizes for Merkle authentication across independent
wallets* (track `post-quantum-signatures`); the multiproof minimum is track PR
#41. Octopus / compact multiproofs are Aumasson–Endignoux and Ramabaja–Avdullahu.
The global-quota generating function, the `Q(h)` recurrence, the exact `W=4`
budgets and their difference from the fixed-quota row are original to this note.

## Limitations

Chain hashes and helper digests only; no signer header, key material, leaf
generation, parent-hash framing or transaction gas. Uniform sampling without
replacement across labelled wallets; it does not model address reuse, biased
selection or an adaptive verifier. Results are for height 20 and `m = 64`; the
recurrence is general but other workloads were not tabulated. No new security
or forgery bound is claimed. This is a counting statement about a fixed witness
size, not a complete signature scheme.
