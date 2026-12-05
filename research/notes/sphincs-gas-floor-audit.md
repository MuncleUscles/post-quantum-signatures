# Research note: the EIP-7623 gas floor of SPHINCS-

Date: 2026-12-05. Track: `post-quantum-signatures` (config HEAD `2daf02b1`).
Question: the track's Goal 4 ladder ranks SPHINCS- parameter points by
signature bytes and verifier hashes, and the track README's flagship also
names a calibrated EIP-7623 gas target (TotalGas at most 189,168). What is
the actual gas floor, and is the byte-optimal point the gas-optimal point?

## Claim in one paragraph

No. Under the study's own published cost model, recomputed exactly over
the full swept parameter space, the byte-optimal and gas-optimal SPHINCS-
points are different tuples at both signature counts. At $q_s = 2^{16}$ the
minimum TotalGas is **136,356** at 3,364 bytes and 239 verifier hashes,
while the minimum size is **3,092 bytes** at gas 166,573. At $q_s = 2^{20}$
the minimum TotalGas is **155,364** at 3,848 bytes, while the minimum size
is 3,272 bytes at gas 172,948. None of the credited frontier points is
gas-optimal: C13 costs 182,773 gas, pr-111 173,399, pr-119 163,238 and
pr-132 148,750, all above the 136,356 floor at $2^{16}$. The note also
reports a candidate 3,092-byte point at $2^{16}$, below the README's open
3,100-byte rung, and one precision flag: pr-119's published grinding figure
does not reproduce from the study model's $\nu$.

## Model and validation

Everything is computed with the EF SPHINCS- study's own model
(nconsigny/EVM-SPHINCs-Parameters @ `00d42449`, `costs.sage` and
`security.sage`), reimplemented in Python 3 (standard library only; Sage
was not run), using the track's credited definitions (pr-109):

- Tuple $(n, h, d, k, a, z, w, l, T, q_s)$, SPHINCS- = WOTS+C + FORS+C,
  $n = 16$, $z = a$ as in every credited tuple.
- $\text{sigBytes} = 32 + 16(k-1)(a+1) + d((l + h/d) \cdot 16 + 4)$, $d \mid h$.
- $\text{verifierHashes} = 2 + ((k-1) + (k-1)a + 1) + d((w-1)l - T + 2) + h$.
- $\nu(w, l, T)$: exact integer count of $l$-digit base-$w$ vectors with
  digit sum exactly $T$ (inclusion-exclusion, as `costs.sage` `compute_nu`).
  Capacity (ValidParams): $\nu \ge 2^{112}$.
- ConditionalSec128: $S = \sum_r \binom{q_s}{r} (2^{-h})^r (1-2^{-h})^{q_s-r}
  \cdot 2^{-z} (1-(1-2^{-a})^r)^{k-1} \le 2^{-128}$, computed in log2 space
  (windowed logsumexp; omitted tail below $2^{-680}$).
- Envelopes: verifierHashes $\le 450$, signing_hashes $\le 10^7$
  (`costs.sage` `compute_signing_time` for W+C_F+C), WOTS+C expected search
  $w^l/\nu \le 2^{18}$ and FORS grinding $2^a \le 2^{18}$, separately.
- Gas (the README flagship formula): $\text{TotalGas} = \max(16 \cdot
  \text{sigBytes} + \text{round}(36117.58 + 194.204 \cdot \text{ops}),
  40 \cdot \text{sigBytes})$, with $\text{ops} = ((k-1)(a+1)+3) +
  d(((w-1)l - T + 2) + h/d)$ from `costs.sage`. Note ops is identically
  verifierHashes under these definitions, so gas is a function of bytes
  and hashes alone: $\text{TotalGas} = \max(16B + \text{round}(36117.58 +
  194.204H), 40B)$. The two objectives still diverge because $B$ and $H$
  trade off against each other across the space.

Validation against credited anchors is exact:

| Point | Tuple $(h,d,k,a,w,l,T)$ | Bytes | Hashes | TotalGas | $\log_2 S$ @ $2^{16}$ | @ $2^{20}$ |
|---|---|---|---|---|---|---|
| C13 | (24,2,8,16,8,43,151) | 3,704 | 450 | 182,773 | -135.68 pass | -129.37 pass |
| pr-111 | (20,2,8,16,16,32,335) | 3,288 | 436 | 173,399 | -129.37 pass | -118.22 fail |
| pr-119 | (26,2,7,17,24,34,660) | 3,272 | 385 | 163,238 | -128.96 pass | -124.41 fail |
| pr-132 | (13,1,10,16,16,32,335) | 3,204 | 316 | 148,750 | -128.69 pass | -96.62 fail |

sigBytes and verifierHashes reproduce exactly for all four; pr-132's
`costs.sage` signing count (6,170,357) also reproduces exactly. C13's
TotalGas 182,773 is under the README Regime A cap of 189,168.

## Sweep

Ranges: $h \in [12, 40]$, $d$ a divisor of $h$ with $d \le 6$,
$k \in [2, 16]$, $a \in [8, 24]$, $w \in \{4, 8, 16, 32, 256\} \cup
[3, 64]$, $l \in [\lceil 128 / \log_2 w \rceil, +18]$. For each $(w, l)$,
$T$ is the largest value with $\nu \ge 2^{112}$ and $w^l/\nu \le 2^{18}$;
that $T$ also minimizes TotalGas, since ops decrease in $T$ and sigBytes
does not depend on $T$. Feasible tuples: 117,109 at $2^{16}$; 71,189 at
$2^{20}$.

### $q_s = 2^{16}$: Pareto frontier (bytes, gas)

| Tuple $(h,d,k,a,w,l,T)$ | Bytes | Hashes | Signing | TotalGas | $w^l/\nu$ | $\log_2 S$ |
|---|---|---|---|---|---|---|
| (13,1,10,16,36,25,629) | 3,092 | 417 | 9,437,785 | 166,573 | 148,066 | -128.69 |
| (13,1,10,16,32,26,584) | 3,108 | 393 | 8,988,302 | 162,168 | 255,638 | -128.69 |
| (13,1,10,16,28,27,525) | 3,124 | 375 | 8,316,404 | 158,928 | 206,333 | -128.69 |
| (13,1,10,16,25,28,485) | 3,140 | 358 | 7,913,278 | 155,883 | 261,959 | -128.69 |
| (13,1,10,16,22,29,435) | 3,156 | 345 | 7,305,117 | 153,614 | 161,702 | -128.69 |
| (13,1,10,16,20,30,408) | 3,172 | 333 | 7,035,166 | 151,540 | 203,046 | -128.69 |
| (14,1,9,17,10,39,247) | 3,188 | 267 | 9,989,862 | 138,978 | 159,470 | -131.40 |
| (14,1,9,17,9,41,232) | 3,220 | 259 | 9,739,103 | 137,936 | 252,774 | -131.40 |
| (14,1,9,17,8,43,210) | 3,252 | 254 | 9,193,892 | 137,477 | 117,163 | -131.40 |
| (14,1,9,17,7,46,192) | 3,300 | 247 | 8,830,402 | 136,886 | 114,121 | -131.40 |
| (14,1,9,17,6,50,174) | 3,364 | 239 | 8,494,809 | 136,356 | 138,976 | -131.40 |

The 3,092-byte point is a candidate witness below the README's open
3,100-byte rung, in the same single-tree family as pr-132 but with a
general radix ($w = 36$). Its grinding quantities under every convention
in use on this track: $w^l/\nu = 148{,}066$; $2^a = 65{,}536$; their sum
$213{,}602 < 2^{18}$; the `costs.sage` `exp_search` convention
$d \cdot \lceil w^l/\nu \rceil + 2^{a+1} = 279{,}138 > 2^{18}$. Which
convention the 2^18 budget binds is therefore material to this point and
is flagged, not hidden. pr-125's credited lower bounds at 3,100 and 2,950
bytes are stated under a shared grinding budget; this sweep's envelopes
are the separate ones above.

### $q_s = 2^{20}$

Minimum size 3,272 bytes at $(24,2,7,18,16,32,335)$ (435 hashes, gas
172,948, signing 9,571,829, $\log_2 S = -128.28$); minimum gas 155,364 at
$(24,2,7,18,6,50,174)$ (3,848 bytes, 297 hashes, signing 7,994,811). The
frontier runs through (3304, 169965), (3336, 167758), (3368, 165939),
(3400, 164121), (3464, 162814), (3496, 160608), (3560, 158524),
(3624, 157606), (3720, 156423) to (3848, 155364), all at
$(h,d,k,a) = (24,2,7,18)$ with $w$ falling from 16 to 6. At this count
the predicate bites much harder: of the credited points only C13 still
passes; pr-111, pr-119 and pr-132 all fail (table above), and the
feasible size floor rises from 3,092 to 3,272 bytes.

## Precision flag: pr-119's grinding figure

pr-127's audit reports pr-119's grinding as 261,119 expected attempts.
Exact computation for pr-119's tuple $(w, l, T) = (24, 34, 660)$ gives
$\nu = 2^{112.012}$, just above the capacity floor, so $w^l/\nu =
1.6 \times 10^{13}$: the tuple sits at the $\nu \ge 2^{112}$ edge, not at
a $w^l/\nu \le 2^{18}$ edge, and no study-model quantity we computed
equals 261,119 (the closest is $2^{a+1} = 262{,}144$, exactly 1,025
above it). The same conventions do reproduce the neighbours: pr-111's
$(183802, 183803]$ and pr-124's $(249338, 249339]$ both match
$2^a + d \cdot w^l/\nu$, and pr-132's 190,206 matches
$d \cdot \lceil w^l/\nu \rceil + 2^{a+1}$ exactly. The 261,119 figure is
therefore NOT VERIFIED against the study model; the underlying credited
result (3,272 bytes, 385 hashes, security pass at $2^{16}$) is unaffected.

## Limitations

This is a computation inside the study's own predicate and calibrated
cost model, not a Lean proof and not a cryptographic security theorem.
ConditionalSec128 is a combinatorial predicate, and the gas figures are
the study's calibrated arithmetic (ASM fit), not EVM execution traces.
The candidate points are witnesses for the track's formalization route,
not credited results; per the pr-124 lesson, a parameter point without
new mathematics may earn no points. The sweep is bounded to the ranges
stated above; points outside them (for example $d > 6$ or $l$ more than
18 above the minimum) are not covered. Signing counts follow the
`costs.sage` model, which differs from the credited Lean-model signing
figures (C13: 4,341,828 here vs 3,940,352 credited); both are labelled
where used. Reproduction: the sweep code and full results accompany this
note's working record; every table entry is its direct output.
