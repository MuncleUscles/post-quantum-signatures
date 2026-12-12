# Research note (CONDENSED DRAFT): the FORS+C last-tree omission tradeoff

Date: 2026-12-05. Track: `post-quantum-signatures`, Wave 2 Target 1,
FORS+C last-tree omission, `SPHINCS-` C13 baseline. Status:
**condensed draft for human review; not submitted** (from the
17,178-byte full draft, to fit the 12,000-byte note limit; claims,
numbers, and limitations unchanged).

## Claim

Against standard (vanilla) FORS at identical parameters
$(n, h, d, k, a, w, v, T, q_s)$, FORS+C with last-tree omission is a
strict Pareto improvement **if and only if $z \ge a$** ($z$ = forced-
zero digest bits, $a$ = FORS tree height). The omission always saves
exactly $a \cdot n$ signature bytes and exactly $a$ verifier hashes
(`pr-109` accounting), and costs an additive
expected $2^z$ signer grinding hashes. The FORS+C conditional-
security sum is term-by-term $\le$ the vanilla sum exactly when
$z \ge a$: at $r = 1$ the summand ratio is $2^{a-z}$, and for
$r \ge 2$ the FORS+C summand is smaller still. At C13
$(n{=}16, h{=}24, d{=}2, k{=}8, a{=}16, z{=}16, w{=}8, v{=}43, T{=}151)$,
exactly on the boundary $z = a$: saving 256 bytes (3,704 vs 3,960),
16 verifier hashes (450 vs 466), 6,496 calibrated gas (127,000 vs
133,496), bought with $2^{16} = 65{,}536$ expected grinding hashes, a
1.69% increase in the model's signing-hash total; the security sum is
$2^{-135.68}$ vs $2^{-135.41}$ (vanilla) at $q_s = 2^{16}$: FORS+C is
0.27 bits *better*, not merely equal.
Dropping the eighth tree without forced zeros (vanilla, $k = 7$)
nearly matches the byte count but fails the 128-bit predicate
by 8.32 bits: the $2^{-z}$ factor buys the tree back.

## Model and setup

All accounting is the track model from the credited `pr-109` bundle
(`Sphincs8288`, bundle hash
`5e0ae90849d337d4cb8af38a943d1892068c1fedf2bfd4a8da46a414d9ea0c3a`):

- `fNodes = (k - 1)(a + 1) + 1` (FORS+C) vs `vNodes = k(a + 1)`
  (vanilla); one omitted-tree node is still transmitted, so
  the saving is the $a$-node path.
- `sigBytes = n + fNodes * n + htB`, `htB = d * ((v + h/d) * n + 4)`;
  `verifierHashes = 2 + fNodes + htH`,
  `htH = d * ((v * (w - 1) - T) + h/d + 2)`.
- `signingHashes = k * 2 * 2^a + d * 2^(h/d) * (v * w + 1) + 2^z`
  ($2^z$ = grinding charge, absent for vanilla);
  `rawEvmGas = 236 + 16 * sigBytes + 150 * verifierHashes`.
- Conditional security (`ConditionalSec128`, README and `pr-109`):

$$\sum_{r=1}^{q_s} \binom{q_s}{r} (2^{-h})^r (1 - 2^{-h})^{q_s - r} \cdot 2^{-z} \cdot \big(1 - (1 - 2^{-a})^r\big)^{k - 1} \;\le\; 2^{-128}.$$

The vanilla counterpart is the same sum with $k$ trees and no
$2^{-z}$ factor; *derived in this note*, not itself a credited
definition (see Limitations).

Background. **Standard FORS**: the digest is split into $k$ chunks of
$a$ bits, each selecting a leaf in a height-$a$ tree; per tree the
signature carries the leaf secret and its $a$-node path. **FORS+C**
(ePrint 2025/055, as adopted by the EF `SPHINCS-` study) grinds the
randomizer until the top $z$ digest bits are zero; those zeros pin
the last tree's chunk to index 0, so its path is omitted and only
$k - 1$ trees carry the security factor, compensated by the $2^{-z}$
factor. **C13** is the study's deployed row: 3,704 bytes, 450
verifier hashes, $\approx$127,000 gas at $q_s = 2^{16}$ (`pr-109`).

## The four axes

**1. Bytes.** $\Delta_{\text{bytes}} = (vNodes - fNodes) \cdot n =
a \cdot n$ exactly (`htB` and the leading $n$ cancel). At C13:
$16 \cdot 16 = 256$ bytes, 3,960 down to 3,704.

**2. Verifier hashes.** $\Delta_{\text{hashes}} = vNodes - fNodes =
a$. At C13: 466 down to 450, and the gas model gives
$\Delta_{\text{gas}} = 16 \cdot 256 + 150 \cdot 16 = 6{,}496$ gas
(133,496 down to 127,000), calibrated arithmetic from
`rawEvmGas`, not measured EVM execution.

**3. Signer work.** Grinding only: success probability per trial is
$2^{-z}$, so the expected trial count is $2^z$, charged additively.
At C13: $+65{,}536$ on a vanilla total of 3,874,816, i.e. $+1.69\%$,
for a model total of 3,940,352. Caveats: geometric mean, unbounded
tail, charged per signature ($q_s$ times at budget $q_s$).

**4. Security, termwise.** With $B_r = \binom{q_s}{r} (2^{-h})^r
(1-2^{-h})^{q_s-r}$ and $g(r) = 1 - (1 - 2^{-a})^r$, the sums are
$S_{+} = 2^{-z} \sum_r B_r \, g(r)^{k-1}$ and $S_{\text{van}} =
\sum_r B_r \, g(r)^{k}$; the summand ratio is $2^{-z} / g(r)$. Since
$g$ increases with $g(1) = 2^{-a}$: if $z \ge a$, every FORS+C
summand is $\le$ the vanilla summand ($S_+ \le S_{\text{van}}$,
equality only at $r = 1, z = a$); if $z < a$, the $r = 1$ summand is
larger by $2^{a-z}$ and dominance fails (the total may still pass
given margin; dominance $\ne$ admissibility). This is the boundary
`ValidParams` in `pr-109` already encodes (`forsHeight <=
forcedZeroBits`); the contribution here is the *reason*: $a \le z$
is the precise termwise-dominance threshold, not a formalization
artifact.

Numerical evaluation at C13 ($h = 24$, $a = 16$, $k = 8$, $z = 16$),
$\log_2$ of each sum, in log-space (summands beyond $r = 51$ do not
move the third decimal):

| Budget | FORS+C | Vanilla |
|---|---|---|
| $q_s = 2^{16}$ | $-135.68$ | $-135.41$ |
| $q_s = 2^{20}$ | $-129.37$ | $-128.28$ |

At $q_s = 2^{16}$ the $r = 1$ summands coincide exactly (both
$2^{-136.01}$) and every $r \ge 2$ summand is strictly smaller for
FORS+C, giving the 0.27-bit gain; the gain grows with budget (1.08
bits at $q_s = 2^{20}$). Only the $q_s = 2^{16}$ FORS+C figure is
kernel-proved (`pr-109`); the rest are numerical (see Limitations).

**Control.** Vanilla FORS with $k = 7$ (drop the tree, no grinding)
transmits $7 \cdot 17 = 119$ nodes, 3,688 bytes: 16 bytes *smaller*
than C13. Its sum at $q_s = 2^{16}$ is $2^{-119.68}$, failing 128-bit
security by 8.32 bits. At essentially equal bytes FORS+C passes
with 7.68 bits of margin where the naive drop fails by 8.32 bits; the
$2^{-z}$ factor is worth almost exactly one tree of security
exponent ($a(k-1) + z = 128$ vs $a k = 128$ at $r = 1$).

## The dominance regime

FORS+C strictly dominates vanilla at the same $(k, a, h, q_s)$ **iff
$z \ge a$**, subject to affordable grinding: the **signer ceiling** (`signing_hashes <= 10,000,000`)
leaves $2^z \le 6{,}125{,}184$ at the C13 shape, i.e. $z \le 22$; the
**Goal 4 budget** ($\le 2^{18}$ attempts) gives $z \le 18$; and
**GoalW2_1's cap** (open goal in `pr-109`, only $(k, a, z)$ move) is
$k \cdot 2^{a+1} + 2^z \le 1{,}114{,}112$, saturated exactly by C13
($8 \cdot 2^{17} + 2^{16} = 1{,}114{,}112$), which constrains
GoalW2_1's claimed 443-hash minimum; this note does
**not** close GoalW2_1. The usable window
is $a \le z \le 18$, and
C13's $z = a = 16$ is its minimum-grinding point: any $z > a$ buys
margin at 1 bit per doubling of signer work, changing neither bytes
nor hashes. Since $z$ enters the predicate only via $2^{-z}$,
$z = 14, 15$ still pass here but fail *dominance* and are outside
`ValidParams`.

## Contrast anchor: leanSPHINCS

The README contrasts C13 with `EthLib` `leanSPHINCS`
$(b, v, T) = (4, 64, 128)$ at $q = 2^{30}$; no omission accounting
for it exists on this ledger.
Conditionally, the criterion $z \ge a$ and the identities
$\Delta_{\text{bytes}} = a n$, $\Delta_{\text{hashes}} = a$ are
parameter-free in the `pr-109` model, so they would govern any
leanSPHINCS-shaped instantiation *if* expressed in it.
**[Assumption to verify: that leanSPHINCS's FORS layer can be cast
into the `SphincsMinusParams` shape without changing its security
predicate. Not verified.]**

## Relation to prior credited work

- **`pr-109`** (300/300, formal) proves the C13 point, the predicate
  at $q_s = 2^{16}$, and the coarse universal omission law (saving
  `forsHeight * nBytes` bytes, `forsHeight` hashes, grinding $\ge
  2^{\text{forsHeight}}$), and registers GoalW2_1..GoalW2_5 as open.
  Not re-proved here; the additions are the termwise ratio
  analysis, the iff $z \ge a$, the vanilla-side numbers (466 hashes,
  3,960 bytes, $2^{-135.41}$), the $k = 7$ control, the $q_s = 2^{20}$
  evaluations, and the GoalW2_1 cap arithmetic.
- **`pr-111`** (520/600) and **`pr-119`** (240/300) move the Pareto
  frontier to (3,288, 436) and (3,272, 385); both keep $z = a$.
- **`pr-125`** (520): global lower bounds 3,100 / 2,950 bytes;
  orthogonal to this identity.
- **`pr-127`** (300/300, research note) audits the pr-111/pr-119
  ladder and names GoalW2_1 as a separate lane; this note is that
  lane and proves no new parameter point.
- **GoalW2_5** is off-objective (rejected as `pr-107`), not touched.

## Limitations and open questions

1. **Model scope (mandatory honesty).** Everything above is a
   statement about the `SPHINCS-` study's published predicate and
   cost model (`costs.sage` / `SECURITY-ANALYSIS.md`, as formalized
   in `pr-109`), not a full cryptographic or QROM reduction.
   `ConditionalSec128` is a combinatorial predicate over a binomial
   leaf-interleaving model; gas figures are calibrated arithmetic.
2. **The vanilla predicate is derived, not credited.** Deleting the
   $2^{-z}$ factor and restoring $k$ trees is the natural standard-
   FORS reading of the same model, but no credited bundle defines
   `ConditionalSec128` for vanilla FORS; a reviewer who disputes the
   counterpart disputes the comparison, not the FORS+C side.
3. **Numerical, not kernel-checked.** The $\log_2$ sums were
   evaluated in floating point in log-space, truncated at $r = 51$
   with a stated tail bound. The $q_s = 2^{16}$ FORS+C value agrees
   with `pr-109`'s proved $\le 2^{-128}$; the vanilla, $k = 7$, and
   $q_s = 2^{20}$ values have no kernel proof. A formal closure
   would need the same De Moivre / binomial-sum machinery `pr-109`
   used, extended to the ratio argument. Independent reproduction
   note (2026-12-05): a separate recomputation in Python (log-space,
   `lgamma`) matched all six $\log_2$ values in this note to two
   decimals, confirmed the $r = 1$ summands of both variants coincide
   at $-136.01$, and found the $r = 51$ tail bound conservative (the
   summand there is $-716.21$, some 580 bits below the maximum). This
   is a numerical cross-check, not a kernel proof, and this
   limitation stands.
4. **Grinding cost is an expectation.** The model charges $2^z$
   flat; real grinding is geometric with an unbounded tail, and the
   per-trial cost (one full digest computation) is taken from the
   study's model, not measured.
5. **The residual node.** The model's `fNodes` keeps one node for
   the omitted tree. This note takes that accounting as given from
   `pr-109`'s definitions; the encoding-level reason (the last
   tree's leaf element is still transmitted while its path is
   reconstructible from the forced index) is the study's design, and
   pinning it to a specific section of `variants.md` remains to be
   verified before submission. **[Assumption to verify.]**
6. **Open questions.** (a) Does the termwise criterion survive the
   study's *exact integer* predicate unchanged when $q_s$ approaches
   $2^h$ (the binomial weight concentrates at large $r$, where the
   ratio is most favorable, but the integer form in `pr-109` should
   be rechecked)? (b) Can GoalW2_1's 443-hash split be attained inside
   the window $a \le z$, $k \cdot 2^{a+1} + 2^z \le 1{,}114{,}112$?
   (c) Is there an analogous forced-zero omission for the *first*
   hypertree layer's WOTS+C chains, or does the constant-sum
   constraint block it?

## References

- Track README, `MuncleUscles/post-quantum-signatures`: flagship
  predicate, C13 row, envelopes.
- `pr-109` (full id `pr-109-5ff65687b88d-8cb8c4b00e52`, bundle above):
  the `Sphincs8288` definitions used throughout.
- `pr-111` (3,288 B, 436 hashes); `pr-119` (3,272 B, 385 hashes);
  `pr-125` (global byte floors); `pr-127` (Pareto ladder audit).
- Consigny, SPHINCS- study, ethresear.ch/t/25165; `costs.sage`,
  `security.sage`, `SECURITY-ANALYSIS.md` (`nconsigny/SPHINCs-`).
