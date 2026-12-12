# SLH-DSA frontier bundle tail quantiles at batch 1,024

For 1,024 independently uniform same-key SLH-DSA signatures in the frontier
(Octopus) bundle format, the sharp 99% payload budget is **15,831,360 bytes**
for SLH-DSA-128f and **46,661,760 bytes** for SLH-DSA-256f. This note
computes the full payload distribution by an exact occupancy Markov chain,
giving sharp quantiles that the credited mean (pr-259), variance/maximum
(pr-302) and minimum (pr-319) records explicitly leave unclaimed. The
minimum itself is pr-319's kernel-checked result and is not claimed here.

| Profile | Minimum | 0.1% | 1% | 5% | Median | Mean | 95% | 99% | 99.9% | Maximum |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 128f total B | 3,814,464 | 15,783,616 | 15,790,736 | 15,797,008 | 15,811,664 | 15,811,549.68 | 15,825,712 | 15,831,360 | 15,837,552 | 15,940,992 |
| 128f B/sig | 3,725.06 | 15,413.69 | 15,420.64 | 15,426.77 | 15,441.08 | 15,440.97 | 15,454.80 | 15,460.31 | 15,466.36 | 15,567.38 |
| 256f total B | 11,540,192 | 46,529,568 | 46,549,248 | 46,566,688 | 46,607,360 | 46,607,100.35 | 46,646,208 | 46,661,760 | 46,679,040 | 46,917,120 |
| 256f B/sig | 11,269.72 | 45,439.03 | 45,458.25 | 45,475.28 | 45,515.00 | 45,514.75 | 45,552.94 | 45,568.13 | 45,585.00 | 45,817.50 |

Quantiles are the smallest attainable payload whose CDF is at least the stated
probability. The minimum column is pr-319's credited result and the maximum
column is pr-302's, both shown for scale; every quantile column is new here. Ordinary unbundled sizes
are 17,088 and 49,856 bytes per signature, so even the 99.9% bundle budget
saves about 9.5% and 8.6% respectively, while the typical fluctuation is tiny:
standard deviations are only 8.53 and 23.63 bytes per signature (pr-302).

## Model and linear form

Use pr-259's model. A batch is $b=1024$ leaf indices drawn independently and
uniformly from one hypertree of height $h$, with $d$ layers of height
$t=h/d$, digest size $n$, WOTS+ length $L=2n+3$, and per-signature head
$c=1+k(a+1)$ digest units (randomizer plus full FORS signature). Let $U_j$ be
the number of occupied prefixes at depth $j$, $U_0=1$. The frontier payload is

$$F/n = bc + L\sum_{i=1}^{d} U_{it} + \sum_{j=1}^{h}(2U_{j-1}-U_j).$$

Telescoping the sibling sum gives the linear form used throughout:

$$F/n = bc + 2 + \sum_{j=1}^{h} \alpha_j U_j,\qquad
\alpha_j=\begin{cases}1+L & t\mid j,\ j<h\\ 1 & t\nmid j\\ L-1 & j=h.\end{cases}$$

Parameters: 128f is $(n,h,d,a,k)=(16,66,22,6,33)$, so $t=3$, $L=35$, $c=232$;
256f is $(32,68,17,9,35)$, so $t=4$, $L=67$, $c=351$ (FIPS 205 Table 2).

## Prior-art endpoints

The support endpoints are already credited: pr-319 proves the exact minima
3,814,464 bytes (128f) and 11,540,192 bytes (256f), attained exactly when all
1,024 indices coincide, and pr-302 proves the sharp maxima. Neither record
claims any tail quantile; pr-319's novelty and limitations state this
explicitly. This note claims only the distribution between those endpoints.

## Occupancy Markov law

The new content is the full distribution. The occupied-prefix counts form a
Markov chain: conditional on $U_{j-1}=u$, the $b$ labelled balls occupy the
$2u$ child bins of the $u$ occupied parents, conditioned on every parent pair
being nonempty, and by symmetry this conditional law depends only on $u$.
For $u\le v\le\min(2u,b)$, exactly $v-u$ parents have both children occupied
and $2u-v$ have one, so counting child-bin choices and onto assignments gives

$$\Pr[U_j=v\mid U_{j-1}=u] =
\frac{\binom{u}{v-u}2^{\,2u-v}\, v!\, S(b,v)}
{\sum_{v'} \binom{u}{v'-u}2^{\,2u-v'} v'!\, S(b,v')},$$

where $S(b,v)$ is a Stirling number of the second kind. Dynamic programming
over states $(U_j, \sum_{i\le j}\alpha_i U_i)$ with this kernel therefore
evaluates the exact law of $F$; no normal, Poisson or Chebyshev approximation
is involved. The DP is evaluated in double precision with log-domain Stirling
numbers and a $\pm7000$-unit window around the running mean. Discarded mass
is below $10^{-16}$ for both profiles, and every reported quantile's CDF
margin over its threshold (smallest: $5.4\times10^{-8}$ at the 128f 0.1%
point, comparing CDF just below and at the quantile) exceeds the discarded
mass and rounding error by orders of magnitude, so the integer quantiles are
sharp.

Checks: the DP mean reproduces pr-259's exact rational mean
(15,440.96648343 and 45,514.74643679 bytes per signature) and the DP variance
reproduces pr-302's exact values (72.70448178 and 558.31172223, per-signature
variance) to the digits shown. The transition kernel and payload formula were
also checked against exhaustive enumeration of all batches at small height
and against Monte Carlo simulation of the occupancy process at $b=1024$,
agreeing within sampling error.

## Mandatory 5-tuple and FORS predicate

No new signature profile is proposed. The underlying scheme is FIPS 205
SLH-DSA, whose FORS is the **plain $k$-tree predicate**; no FORS+C
compression, forced-zero grinding or compressed $(k-1)$-tree predicate is
used or claimed. For mandatory reporting, with `sig_bytes` the ceiling of the
99% per-signature bundle payload, `verifier_hashes` and `signing_hashes`
worst-case hash-call counts for one restored ordinary signature under the
counting stated below, gas by the track formula
$\max(16B+\mathrm{round}(36117.58+194.204H),40B)$, and $q_s=1024$ the batch
size (not a security budget):

- 128f: $(15461,\ 11871,\ 2588889,\ 117516,\ 1024)$
- 256f: $(45569,\ 17522,\ 4168064,\ 364063,\ 1024)$

Counting: verification is one message hash, $k(a+1)+1$ FORS hashes, and per
layer at most $L(w-1)+1$ WOTS+ hashes ($w=16$) plus $t$ tree hashes. Signing
counts two message/randomizer hashes, $k(3\cdot2^a-1)+1$ FORS hashes, and per
layer full XMSS tree generation ($2^t$ WOTS+ keypairs at $L+L(w-1)+1$ hashes
each, plus $2^t-1$ internal nodes) plus at most $L+L(w-1)$ to sign. These are
convention-labelled upper bounds for reporting only; the bundle results are
payload accounting and do not depend on them. The gas figures show a full
bundle is not an L1 verification object; they are not a gas-floor claim.

## Relation to prior work

PR #37 defines the dictionary/frontier layouts and derives mean costs;
pr-259 kernel-checks the frontier identity, occupancy expectation and mean;
pr-302 kernel-checks the second moment and sharp maximum; pr-319
kernel-checks the exact minimum, equality characterization and stability
gap, and states that tail quantiles are not claimed. This note takes exactly
that remaining declared gap: it computes the entire distribution, of which
the mean and variance are only two summaries. It does not restate
pr-259/pr-302/pr-319 results as its own; they are declared dependencies and
used as numerical anchors. The occupancy Markov kernel, linear-form
reduction and quantile table are the new material.

## Limitations

Payload bytes only, excluding framing, messages, keys and contexts, in
pr-259's model: one public key, fixed profile, honest signatures, independent
uniform leaf indices (a model assumption, not a proved property of the hash).
Decoder byte-equality and FIPS 205 address derivation are not re-proved.
Quantiles are evaluated by exact-kernel DP in double precision with the
discarded-mass and margin bounds above, not kernel-checked in Lean. Only
128f/256f at $b=1024$ are instantiated; the Markov law holds for all $h,d,b$. No security, unforgeability or gas-floor claim is made.
