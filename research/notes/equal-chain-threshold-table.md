# Exact worst-case verifier thresholds for equal-length hash-chain encodings across Winternitz parameters, vs. the WOTS+ checksum

## Summary

pr-7 proved that 2^256 digests fit an incomparable encoding on 66 chains of 16 positions with worst-case verifier work exactly 442 forward hash steps. This note computes the same exact threshold for the other common Winternitz parameters:

- digest lengths n ∈ {128, 256};
- chain lengths w ∈ {2, 4, 8, 16, 256};
- every chain count k from the smallest feasible one up to the WOTS+ length plus 8.

Each threshold is compared with the RFC 8391 WOTS+ checksum encoding at the same (n, w), counted in the same unit: verifier forward chain steps. All ten (n, w) pairs show the same three findings:

1. **Fewer chains.** k_min, the fewest chains that admit an incomparable encoding, is 0 to 4 below the WOTS+ length.
2. **Lower worst case at equal size.** At k = WOTS+ length, the optimal worst case b* is 2.36 to 3.16 times below the WOTS+ worst case. For n = 256, w = 16 it is 400 against 990.
3. **Below the WOTS+ average.** Already at k_min, b* is below the exact WOTS+ mean over uniform digits. For n = 256, w = 16 it is 442 against 505.923.

All values are exact big-integer computations. The script below checks each one twice, by convolution and by an independent inclusion–exclusion formula.

## Model and argument

**Codewords and costs.** A codeword is x ∈ {0..w−1}^k. The verifier walks vcost(x) = Σ (w−1−x_i) steps, pr-7's forward-steps-remaining convention, and the signer walks k(w−1) − vcost(x). An encoding is a deterministic injection of the 2^n digests into an antichain of the product order. Let N_k(b) be the number of codewords with vcost = b, the coefficient of t^b in (1+…+t^(w−1))^k. Define b*(n,w,k) = min{b : N_k(b) ≥ 2^n}. It is used only where b* ≤ ⌊k(w−1)/2⌋.

- **Achievability.** The layer vcost = b* is an antichain of size at least 2^n. A ranked injection into it, such as pr-16's verified rank/unrank, costs exactly b* for every digest.
- **Lower bound.** Take an antichain A ⊆ {vcost ≤ b} with b at or below the middle layer. LYM for chain products (formally verified in pr-14) gives Σ_c |A_c|/N_k(c) ≤ 1. N_k is symmetric and unimodal, so N_k(c) ≤ N_k(b) for c ≤ b, and hence |A| ≤ N_k(b). Since N_k(b*−1) < 2^n, no encoding has worst case below b*. This is pr-7's argument applied to new parameters. The new parameters are computations, not new mathematics.
- **Feasibility.** The middle layer is a maximum antichain, by the symmetric chain decomposition of de Bruijn, Tengbergen and Kruyswijk (1951). So k chains suffice exactly when the middle layer has at least 2^n codewords, which defines k_min.

**WOTS+ baseline.** RFC 8391 §3.1 sets len1 = ⌈n/log2 w⌉ and len2 = ⌊log2(len1(w−1))/log2 w⌋ + 1, with checksum C = Σ(w−1−m_i) written base w on the len2 checksum chains. Verifier work is C + Σ_j (w−1−c_j). The worst case is the maximum over all attainable C ∈ [0, len1(w−1)], reached at the all-zero message. The mean weights each C by its exact multiplicity over uniform digits. RFC 8391 standardizes only w = 4 and w = 16; the w = 2, 8 and 256 rows apply the same formulas as a WOTS-style baseline.

## Results

| n | w | WOTS+ k (len1+len2) | WOTS+ worst / mean | k_min | b*(k_min) | b*(WOTS+ k) | b*(WOTS+ k + 8) |
|--:|--:|--:|--:|--:|--:|--:|--:|
| 128 | 2 | 136 (128+8) | 135 / 68.544 | 132 | 64 | 55 | 48 |
| 128 | 4 | 68 (64+4) | 201 / 102.469 | 67 | 88 | 82 | 65 |
| 128 | 8 | 46 (43+3) | 308 / 163.205 | 45 | 134 | 122 | 87 |
| 128 | 16 | 35 (32+3) | 510 / 267.123 | 34 | 211 | 185 | 117 |
| 128 | 256 | 18 (16+2) | 4335 / 2415.029 | 18 | 1372 | 1372 | 341 |
| 256 | 2 | 265 (256+9) | 264 / 133.044 | 261 | 123 | 112 | 103 |
| 256 | 4 | 133 (128+5) | 396 / 200.016 | 131 | 182 | 166 | 141 |
| 256 | 8 | 90 (86+4) | 623 / 317.546 | 88 | 271 | 242 | 195 |
| 256 | 16 | 67 (64+3) | 990 / 505.923 | 66 | 442 | 400 | 285 |
| 256 | 256 | 34 (32+2) | 8415 / 4447.061 | 34 | 3106 | 3106 | 1203 |

The unit is forward chain steps. At 32 bytes per chain element, a signature takes 32·k bytes. For example, at (256, 16), k_min = 66 gives 2,112 B against 2,144 B for WOTS+.

**Full frontier.** Each line gives b* for consecutive k, the exact trade-off between size and worst-case verification:

- (128, 2), k = 132…144: 64 60 58 56 55 53 52 52 51 50 49 49 48
- (128, 4), k = 67…76: 88 82 78 76 73 71 69 68 66 65
- (128, 8), k = 45…54: 134 122 114 108 103 99 96 92 90 87
- (128, 16), k = 34…43: 211 185 169 157 148 140 133 127 122 117
- (128, 256), k = 18…26: 1372 1043 837 691 583 500 435 383 341
- (256, 2), k = 261…273: 123 119 116 114 112 111 109 108 107 106 104 103 103
- (256, 4), k = 131…141: 182 172 166 161 157 154 151 148 146 143 141
- (256, 8), k = 88…98: 271 254 242 233 226 219 213 208 203 199 195
- (256, 16), k = 66…75: 442 400 374 354 339 325 313 303 293 285
- (256, 256), k = 34…42: 3106 2582 2235 1972 1761 1586 1438 1312 1203

**Cross-checks.**

- (256, 16, 66) → 442 reproduces pr-7.
- (128, 16, 34) → 211 matches pr-17's TS L_211 row on [16]^34.
- (256, 16, 67) → 400 is the best worst case with one extra chain. This is a different question from open PR #10, which fixes the cap at 442 and minimizes signing work with unequal chains.

**Observations.**

- **Extra chains help steeply, then flatten.** At (256, 16), going from k = 66 to k = 75 lowers b* from 442 to 285. At w = 256, eight extra chains cut b* by 2.6 to 4 times.
- **Chain length dominates verifier work.** For n = 256 at k_min, b* = 123, 182, 271 and 442 for w = 2, 4, 8 and 16.
- **Use the right baseline.** The WOTS+ worst case comes from the all-zero message, so the fairer comparison is the WOTS+ mean. Finding 3 shows b* beats that too.

## Reproduce

Run the script with Python 3.8 or later and no dependencies; it finishes in under a second. It asserts the inclusion–exclusion check on every row and the infeasibility of k_min − 1. It then prints the SHA-256 of its JSON output, `7a8c4a5233856783b78574d12a69a1aabfa8e2816d4175f3fe28c9a26b59444f` on the author's run, followed by the JSON.

```python
import math, json, hashlib
from math import comb
def mul(p, w):  # multiply by 1+t+...+t^(w-1)
    q = [0]*(len(p)+w-1); a = 0
    for s in range(len(q)):
        if s < len(p): a += p[s]
        if s >= w: a -= p[s-w]
        q[s] = a
    return q
def ie(k, w, s):  # independent inclusion-exclusion count
    return sum((-1)**j*comb(k,j)*comb(s-j*w+k-1,k-1) for j in range(s//w+1))
def wots(n, w):
    lw = int(math.log2(w)); l1 = math.ceil(n/lw); l2 = math.floor(math.log2(l1*(w-1))/lw)+1
    dist = [1]
    for _ in range(l1): dist = mul(dist, w)
    best = tot = 0
    for C in range(l1*(w-1)+1):
        x = C; t = 0
        for _ in range(l2): t += w-1-x % w; x //= w
        best = max(best, C+t); tot += dist[C]*(C+t)
    return l1, l2, best, tot/w**l1
out = {}
for n in (128, 256):
  for w in (2, 4, 8, 16, 256):
    M = 2**n; l1, l2, wv, wm = wots(n, w); L = l1+l2; p = [1]; k = 0; rows = []
    while k < L+8:
        p = mul(p, w); k += 1; mid = k*(w-1)//2
        if p[mid] < M: continue
        b = next(b for b in range(mid+1) if p[b] >= M)
        assert ie(k, w, b) == p[b] and ie(k, w, b-1) < M
        rows.append([k, b])
    assert ie(rows[0][0]-1, w, (rows[0][0]-1)*(w-1)//2) < M
    out[f"n{n}_w{w}"] = {"wots": [l1, l2, wv, round(wm, 3)], "rows": rows}
s = json.dumps(out, sort_keys=True)
print(hashlib.sha256(s.encode()).hexdigest()); print(s)
```

## Prior art and originality

**Original:** only the exact parameter sweep and the like-for-like worst-case and mean comparison with WOTS+.

**Not original:**

- the threshold argument (pr-7, pr-14, LYM / normalized matching);
- the middle-layer maximum antichain (de Bruijn–Tengbergen–Kruyswijk 1951);
- constant-sum Winternitz encodings and their parameter choice (Zhang–Cui–Yu, ePrint 2023/850, crediting Bos–Chaum);
- top-of-hypercube trade-offs (Khovratovich–Kudinov–Wagner, ePrint 2025/889);
- target sum (Drake et al., ePrint 2025/055).

Those PDFs were not read in full, so individual numbers here may already appear in them.

## Limitations

- **Combinatorics only.** There is no classical or quantum security reduction, and no measured timings or proof sizes.
- **Narrow encoding class.** Only deterministic injective encodings on equal-length chains are covered. Unequal chains (PR #10, pr-16, pr-17) and randomized or target-sum encodings with retries are outside the model.
- **Chain steps only.** Encoder cost (ranking takes O(Σw) big-integer table operations, per pr-16), message hashing and tree paths are not modelled. WOTS+ needs only a checksum.
- **No formal proof.** The results are exact computations, not a Lean proof. The lower bound applies pr-14's verified LYM on paper.
- **Limited coverage.** Only the listed (n, w, k) points are covered.

Sources: track PRs #7, #10, #14, #16 and #17 (github.com/MuncleUscles/post-quantum-signatures); RFC 8391; de Bruijn, van Ebbenhorst Tengbergen and Kruyswijk, Nieuw Arch. Wisk. (2) 23 (1951) 191–193; ePrint 2023/850, 2025/889 and 2025/055.
