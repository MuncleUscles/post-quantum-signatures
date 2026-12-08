# Reconciling the two signing-hash models: `compute_signing_time`, `fSign`, and the README table's ledger figures

## Summary

The track publishes signing-hash figures under (at least) two labels — "study"
(`costs.sage compute_signing_time`) and "ledger" (track Lean integer-ceiling
model) — and the README's 5-tuple table lists both for the C7 baseline
(3,940,352 ledger vs 4,341,828 study). This note pins down, by exact integer
reproduction, what each label actually computes. The headline result: the
track's current formal cost function `fSign` **is** the study's function, and
the two published "ledger" signing figures cannot be reproduced from it. The
gap sits in the deterministic part of the count, not in search or rounding, so
it matters for the exact floors: a floor stated under one convention is not a
floor under the other.

## What I verified exactly

I ported the study's W+C_F+C signing model to exact Python integer arithmetic
(`study_port.py`, kept with this note's working files) and reproduced every
published study figure exactly:

| tuple | study / `fSign` | published study figure | match |
|---|---|---|---|
| C7 (h=24,d=2,a=16,k=8,w=8,l=43,s=151) | 4,341,828 | 4,341,828 | yes |
| pr-132 (h=13,d=1,a=16,k=10,w=16,l=32,s=335) | 6,170,357 | 6,170,357 | yes |
| height-14 companion (h=14, rest as pr-132) | 10,381,045 | 10,381,045 | yes |
| single-tree note (h=14,d=1,a=16,k=10,w=16,l=30,s=267) | 9,797,873 | 9,797,873 | yes |

The study's model, for WOTS+C + FORS+C, is

    signing = d*(2^u*(l*w+2) - 1) + d*ceil(w^l/nu)
              + (k-1)*(3*2^a - 1) + 1 + 2^a*2,

where u = h/d and nu = #{x in [0,w-1]^l : sum x = s}, counted exactly by
inclusion-exclusion. The deterministic part D = d*(2^u*(l*w+2)-1) +
(k-1)*(3*2^a-1) + 1 dominates; the two search terms are small
(C7: WOTS+C search 76, FORS grinding 131,072).

## The track's `fSign` is the same function

The track's current formal definition (pr-237 bundle, `fSign`):

    fSign(d,u,k,a,z,w,l,s) =
      d*(2^u*(l*w+2) - 1 + attempts(w,l,s)) + (k-1)*(3*2^a-1) + 1 + 2*2^z,

with attempts(w,l,s) = ceil(w^l/nu). For every tuple above, `fSign` equals
the study figure exactly. The two models agree; the only differences are
notation (2*2^z vs 2^a*2, identical when z = a) and the placement of the
search term inside the d*(...) bracket, which is algebraically identical.

One subtlety: `costs.sage` computes l internally as floor(128/log2 w)
(l = 42 for w = 8), but the published study figure for C7 (4,341,828) uses
l = 43, the track's ceil convention. With l = 42 the study model gives
4,276,294. So the README's attribution "costs.sage compute_signing_time"
is imprecise: the figure is `compute_signing_time` with the track's l
substituted. The l convention must be stated alongside every figure.

## The verifier side is fully consistent (up to a systematic +1)

The track's `fVer` equals the study's `compute_verification_time` 'hashes'
exactly:

    fVer = 2 + d*u + (k-1)*(a+1) + d*((w-1)*l - s + 2).

The records' "ledger verifier hashes" equal the study's
`estimate_contract_verify_gas` 'ops' count, which is exactly `fVer + 1` in
every case checked:

| tuple | fVer (study hashes) | ops ("ledger" verifier) |
|---|---|---|
| C7 | 449 | 450 |
| pr-132 | 315 | 316 |
| height-14 companion | 316 | 317 |
| single-tree note | 354 | 355 |

The +1 is systematic (the contract model counts the root compression once
more than the hash-count model). Bytes agree exactly too (`fBytes`:
3,704 / 3,204 / 3,220 / 3,188), and `tgas(B, ops)` reproduces C7's
published gas 182,773 exactly.

## The ledger signing figures do not match `fSign`

Two published "ledger" signing figures cannot be reproduced from `fSign`
for the same tuples:

| tuple | fSign (= study) | published "ledger" signing | gap | total search term |
|---|---|---|---|---|
| C7 | 4,341,828 | 3,940,352 (README table) | 401,476 | 131,148 |
| single-tree height-14 | 9,797,873 | 9,256,960 (single-tree note) | 540,913 | 131,322 |

The gap exceeds the entire expected-search term in both cases
(401,476 > 131,148; 540,913 > 131,322). Therefore the difference cannot be
explained by search accounting, rounding, or the l convention — it is in
the deterministic part of the count (hypertree leaves/internal nodes or the
FORS fixed term). The "ledger" signing convention is not defined in the
current bundles (pr-237's `fSign` is the study's function), so these two
figures are currently unreproducible from the track's own formal
definitions. Either they come from an older model that should be
documented, or the table and the note need correcting.

## Open gas discrepancy (pr-132)

The pr-132 record's published gas 154,499 for (3,204 B, 316 ops) matches
neither tgas(3204,316) = 148,750 nor sgas(3204,316) = 148,944. Candidate:
the study's `compute_verification_time` keccak-gas (byte-size-dependent)
rather than the ASM linear model. This should be pinned down alongside the
signing convention, since the 5-tuple's gas column feeds the 500,000-gas box.

## Recommendation

1. Canonize `fSign` / `fVer` / `ops` / `tgas` as the single
   signing/verifier/gas quadruple for the 5-tuple table, and state the l
   convention (ceil) with every figure.
2. Correct the README table's C7 "ledger" signing figure (3,940,352 ->
   4,341,828 under `fSign`), or document the older model that produces
   3,940,352 / 9,256,960 and say which records use it.
3. State per record whether "verifier hashes" means 'hashes' (`fVer`) or
   'ops' (`fVer`+1); the +1 is small but the exact floors are stated to the
   hash.
4. Pin down the pr-132 gas figure (154,499) the same way.

## Reproducibility

`study_port.py` (exact Python integers, no floating point): `nu` by
inclusion-exclusion, `attempts` = ceil(w^l/nu), study signing, `fSign`,
`fVer`, `fBytes`, `tgas`. Run `python3 study_port.py`; it prints the
verification table for all four tuples plus the l = 42 control
(4,276,294, not the published figure).
