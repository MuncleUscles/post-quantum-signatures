# Research note: the FORS+C floors under the study's own `exp_search` grinding budget

Date: 2026-12-07. Track: `post-quantum-signatures`. Predicate: compressed
$(k-1)$-tree $\times\,2^{-z}$ `FORS+C` (`SECURITY-ANALYSIS.md` §3 `C13-X-f1`),
$z = a$ throughout. This note answers the one question pr-135 explicitly
flagged and left open: **what are the exact size and gas floors when the
$2^{18}$ grinding budget is charged the way `costs.sage` itself charges it —
as the single combined counter `exp_search` — instead of as two separate
caps?**

## The convention at issue

pr-135's sweep (credited, 300 points) imposed the grinding budget as two
separate caps, $w^l/\nu \le 2^{18}$ and $2^a \le 2^{18}$. But
`costs.sage`'s `compute_signing_time` for `W+C_F+C` returns one combined
quantity,

$$\text{exp\_search} \;=\; d\cdot\lceil w^l/\nu \rceil \;+\; 2^{a+1},$$

the expected WOTS+C counter search over $d$ layers (each attempt costs one
counter hash) plus the FORS+C message-grinding search ($2^a$ attempts at
$2$ hashes each: `Hmsg` + `PRFmsg`). pr-135 itself computed this number
for its 3,092-byte point — $279{,}138 > 2^{18}$ — and wrote: *"Which
convention the $2^{18}$ budget binds is therefore material to this point
and is flagged, not hidden."* Nobody has recomputed the floors under the
combined convention. That is this note. Everything else — model, box,
envelopes — is pr-135's, unchanged.

## Model and validation (identical to pr-135 except one envelope)

Tuple $(n,h,d,k,a,z,w,l,T,q_s)$, $n = 16$, $z = a$; `SPHINCS-` = WOTS+C +
FORS+C, study model of `nconsigny/EVM-SPHINCs-Parameters @ 00d42449`
reimplemented exactly (Sage not run):

- $\text{sigBytes} = 32 + 16(k-1)(a+1) + d((l + h/d)\cdot 16 + 4)$, $d \mid h$.
- $\text{verifierHashes} = 2 + ((k-1) + (k-1)a + 1) + d((w-1)l - T + 2) + h$
  ($=$ `costs.sage` ops).
- $\text{TotalGas} = \max(16B + \mathrm{round}(36117.58 + 194.204\,H),\ 40B)$.
- $\nu(w,l,T)$: exact integer count of digit vectors with sum $T$
  (inclusion–exclusion, `costs.sage` `compute_nu`); capacity $\nu \ge 2^{112}$.
- signing (`costs.sage` hashes) $= d\,(2^{h/d}(lw+1) + 2^{h/d} - 1)
  + d\lceil w^l/\nu\rceil + (k-1)(3\cdot 2^a - 1) + 1 + 2^{a+1} \le 10^7$.
- ConditionalSec128 (compressed): $S = \sum_r \binom{q_s}{r} (2^{-h})^r
  (1-2^{-h})^{q_s-r} \cdot 2^{-z} (1-(1-2^{-a})^r)^{k-1} \le 2^{-128}$.
- Envelopes: $\nu \ge 2^{112}$, verifierHashes $\le 450$, signing $\le 10^7$,
  and the grinding budget — **here:** $\text{exp\_search} \le 2^{18}$;
  **pr-135:** $w^l/\nu \le 2^{18}$ and $2^a \le 2^{18}$ separately.
- Sweep box (pr-135's): $h \in [12,40]$, $d \mid h$, $d \le 6$,
  $k \in [2,16]$, $a \in [8,24]$, $w \in [3,64] \cup \{256\}$,
  $l \in [\lceil 128/\log_2 w\rceil, +18]$. For each $(w,l)$ the chosen $T$
  is the largest meeting all caps simultaneously (the most permissive
  choice; it minimizes verifier hashes for that $(w,l)$).

Validation is exact. All four credited anchors reproduce bit-for-bit
(C13: 3,704 B / 450 H / 182,773 gas / signing 4,341,828; pr-111: 3,288 /
436 / 173,399; pr-119: 3,272 / 385 / 163,238; pr-132: 3,204 / 316 /
148,750 / signing 6,170,357; $\log_2 S$ at both budgets to $< 0.01$ bits).
Under pr-135's own envelope my sweep reproduces pr-135's minima and both
complete 11-point Pareto frontiers exactly (feasible counts 118,978 /
72,530 under my most-permissive $T$ rule vs their 117,109 / 71,189 under
their fixed-$T$ rule; the floors and frontiers coincide).

## Results

**All four pr-135 headline tuples are inadmissible under `exp_search`.**
Their combined search costs are $279{,}138$ (3,092 B point),
$401{,}121$ (136,356-gas point), $642{,}556$ ($2^{20}$ size point) and
$802{,}242$ ($2^{20}$ gas point), all $> 262{,}144$. In fact every tuple
with $a \ge 17$ is automatically inadmissible: $2^{a+1} \ge 2^{18}$ already
exhausts the budget before the positive WOTS+C search term is added. Both
of pr-135's frontier families ($a = 17$ at $2^{16}$, $a = 18$ at $2^{20}$)
die on this alone.

**$q_s = 2^{16}$ — 88,162 feasible tuples.** The size floor *survives* the
convention change, at a new witness; the gas floor does not.

- Size floor $\mathbf{3{,}092}$ **bytes** at $(h,d,k,a,w,l,T) =
  (13,1,10,16,35,25,603)$: 5-tuple $(3092,\ 418,\ 166767,\ 9160912,\
  2^{16})$, $\text{exp\_search} = 207{,}065$, $\nu = 2^{112.019}$,
  $\log_2 S = -128.692$. (pr-135's $w = 36$, $T = 629$ witness at the same
  byte count is the inadmissible one.)
- Gas floor $\mathbf{140{,}152}$ at $(13,1,10,16,6,50,173)$: 5-tuple
  $(3492,\ 248,\ 140152,\ 4472151,\ 2^{16})$, $\text{exp\_search} =
  228{,}704$. This is $3{,}796$ above pr-135's separate-caps floor.
- Full (bytes, gas) Pareto frontier, all at $(h,d,k,a) = (13,1,10,16)$ —
  (B, gas, $w$, $l$, $T$, H): (3092, 166767, 35, 25, 603, 418),
  (3108, 162556, 31, 26, 556, 395), (3124, 159122, 27, 27, 497, 376),
  (3140, 156271, 24, 28, 455, 360), (3156, 154002, 22, 29, 433, 347),
  (3172, 152316, 20, 30, 404, 337), (3188, 150242, 18, 31, 373, 325),
  (3204, 148750, 16, 32, 335, 316) — pr-132's credited tuple itself,
  (3220, 147258, 15, 33, 326, 307), (3236, 146543, 14, 34, 311, 302),
  (3252, 145634, 13, 35, 295, 296), (3268, 144531, 12, 36, 278, 289),
  (3300, 144266, 11, 38, 266, 285), (3316, 142774, 10, 39, 246, 276),
  (3348, 142121, 9, 41, 229, 270), (3380, 141079, 8, 43, 210, 262),
  (3428, 140488, 7, 46, 192, 255), (3492, 140152, 6, 50, 173, 248).

**$q_s = 2^{20}$ — 51,283 feasible tuples.** Both floors move.

- Size floor $\mathbf{3{,}352}$ **bytes** at $(24,2,8,16,16,32,335)$:
  5-tuple $(3352,\ 440,\ 175199,\ 5836276,\ 2^{20})$,
  $\text{exp\_search} = 249{,}340$, $\log_2 S = -129.368$ —
  $80$ bytes above pr-135's separate-caps floor.
- Gas floor $\mathbf{158{,}780}$ at $(24,2,8,16,6,50,171)$: 5-tuple
  $(3928,\ 308,\ 158780,\ 4080118,\ 2^{20})$, $\text{exp\_search} =
  229{,}886$ — $3{,}416$ above pr-135's floor.
- Full frontier, all at $(h,d,k,a) = (24,2,8,16)$ — (B, gas, $w$, $l$,
  $T$, H): (3352, 175199, 16, 32, 335, 440), (3384, 173769, 15, 33, 322,
  430), (3416, 172339, 14, 34, 307, 420), (3448, 170132, 13, 35, 292,
  406), (3480, 167926, 12, 36, 275, 392), (3544, 167396, 11, 38, 263,
  384), (3576, 164412, 10, 39, 243, 366), (3640, 163106, 9, 41, 226, 354),
  (3704, 161023, 8, 43, 207, 338), (3800, 159451, 7, 46, 190, 322),
  (3928, 158780, 6, 50, 171, 308).

**The credited frontier mostly survives.** Under `exp_search`: C13 costs
131,148, pr-111 costs 249,340, pr-132 costs 190,206 — all admissible.
Only pr-119 fails, as it already did on signing grounds
($w^l/\nu \approx 1.6\times 10^{13}$). So the combined convention
invalidates pr-135's *candidate* points, not the credited ones — except
pr-119, which was already flagged.

**Certification standard.** $\nu$, bytes, hashes, gas, signing and
`exp_search` are exact integers throughout. The security sums of the two
winner families, $(h,k,a) = (13,10,16)$ at $2^{16}$ and $(24,8,16)$ at
$2^{20}$, are certified in pure integer arithmetic (exact window sum plus
a Chernoff tail $< 2^{-243}$): both satisfy $S \le 2^{-128}$. Every other
security decision in the sweep was made by float64 logsumexp, and every
$(h,k,a)$ within $0.6$ bits of the $-128$ boundary (33 triples at
$2^{16}$, 35 at $2^{20}$) was re-evaluated at 120-digit precision —
zero flips.

## Limitations

This is an exact computation inside the study's own predicate and
calibrated cost model, over pr-135's stated sweep box — not a Lean proof
and not a cryptographic security theorem. Tuples outside the box
($d > 6$, $l$ more than 18 above its minimum, $h > 40$) are not covered;
inside the box the floors are exact for the stated $T$ rule, which is the
most permissive one (any other admissible-$T$ rule can only shrink the
feasible set and raise the floors). The formal floors on this ledger
(3,044 B / 134,547 gas) are stated under the track's Lean predicate with
its own signing model and $z \ge a$; they neither imply nor contradict
these numbers, which answer the different question pr-135 flagged: the
floors under the study's *own* combined search accounting, with $z = a$
pinned and the $2^{18}$ budget charged as `exp_search`.
