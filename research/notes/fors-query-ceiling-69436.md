# Exact query ceiling of the 3,044-byte FORS+C floor witness: 69,436 signatures

## Result

The credited 3,044-byte FORS+C floor witness of pr-187 keeps 128-bit
conditional security for signing budgets up to exactly **69,436** queries,
and fails at 69,437. That is 3,900 queries (5.95%) of headroom above the
2^16 = 65,536 budget at which the witness is certified.

## The witness and the predicate

pr-187 certifies the pure FORS+C signature-size floor of 3,044 bytes at
q_s = 2^16 with the attaining single-tree tuple
(d, u, k, a, z, w, l, S) = (1, 13, 9, 17, 20, 18, 31, 375), i.e. hypertree
height h = d*u = 13, k = 9 FORS trees of height a = 17, z = 20 forced-zero
bits, radix-18 WOTS+C layer of 31 chains at target sum 375; 5-tuple
(3,044 B, 314 ledger verifier hashes, 145,802 EIP-7623 gas, 9,989,400
signing hashes, 2^16), certified at 2^16 only. The FORS predicate is the
compressed (k - 1)-tree x 2^-z form of SECURITY-ANALYSIS.md, as the exact
rational occupancy sum (pr-109 `ConditionalSec128`, pr-132 `riskOK`):

S(q) = sum_{r=1}^{q} C(q,r) 2^{-13 r} (1 - 2^{-13})^{q-r}
       * 2^{-20} * (1 - (1 - 2^{-17})^r)^8  <=  2^{-128}.

All other Regime A box conditions (verifier hashes <= 450, signing hashes
<= 10,000,000, w^l >= 2^128) are independent of q, so the query ceiling of
this witness is decided by this sum alone.

## Theorem

Let S(q) be the sum above. Then S(q) <= 2^{-128} if and only if
q <= 69,436. In bits, -log2 S(69,436) = 128.000061 and
-log2 S(69,437) = 127.999931.

Monotonicity (so the two endpoint checks settle every q): write
R_q ~ Bin(q, 2^{-13}) and f(r) = (1 - (1 - 2^{-17})^r)^8, so
S(q) = 2^{-20} E[f(R_q)]. Couple R_{q+1} = R_q + B with B ~ Bernoulli
independent of R_q; f is nondecreasing in r, hence E[f(R_{q+1})] >=
E[f(R_q)] and S is nondecreasing in q.

## Exact integer certificate

Put H = 2^13, A = 2^17, m = 8. The exact integer form of the predicate is

2^128 * sum_r term_r <= 2^{20 + 149 q},
term_r = C(q,r) (H-1)^{q-r} (A^{q-r} (A^r - (A-1)^r))^m,

which is pr-132's `riskOK` (multiply S(q) by H^q A^{mq} 2^z). Every
summand is a nonnegative integer. I evaluate the partial sum over
r = 0..60 exactly and bound the tail by a geometric series. For r >= 60,

term_{r+1} / term_r = ((q-r)/(r+1)) (1/(H-1)) (g(r+1)/(A g(r)))^m
  <= ((q-r)/(r+1)) (1/(H-1)) ((r+1)/r)^m,

where g(r) = A^r - (A-1)^r, using (1 - x^{r+1})/(1 - x^r) <= (r+1)/r
for x = (A-1)/A in (0,1): the numerator sum 1 + x + ... + x^r exceeds
the denominator sum by x^r, which is at most the denominator sum divided
by r. The bound decreases in r, and at r = 60, q = 69,436 it is exactly
851683308561691/5374115100000000 = 0.15848 <= rho = 4/25. Hence the
r > 60 tail is at most term_61/(1 - rho), and term_61 itself is only
1.2e-25 of the partial sum. The two boundary checks, in exact integer
arithmetic (Appendix script), are:

- q = 69,436: 2^128 (21 P + 25 term_61) <= 21 * 2^{20 + 149*69436},
  where P is the exact r <= 60 partial sum: S <= 2^{-128} holds.
- q = 69,437: 2^128 P > 2^{20 + 149*69437} already for the partial sum
  alone (all terms nonnegative): S > 2^{-128}.

The margins are 0.000061 bits below the threshold at 69,436 and 0.000069
bits above it at 69,437, while the tail bound contributes under 1e-24
relative error, so the endpoints are decided with wide clearance.

## Independent verification

The ceiling was re-derived by a second, independently written exact
checker using the probability-mass form
S(q) = 2^{-20} sum_r C(q,r) 2^{-13r} (1 - 2^{-13})^{q-r}
(1 - (1 - 2^{-17})^r)^8 with a common denominator 2^{13q + 136*60} and
exact Fraction ratios u_61/u_60 = 0.15847, decreasing to 0.13360 at
r = 70. It agrees: pass at 69,436, fail at 69,437, bits 128.000061 /
127.999931. A third computation (mpmath, 80-digit direct binomial sum,
and a Poisson approximation as a sanity check) gives the same bits to
six decimals. The same exact-integer method also reproduces the
neighbouring credited ceilings: pr-132's compressed ceiling 70,256
(h = 13, k = 10, a = 16, z = 16) and pr-111's plain-predicate ceiling
71,401 (h = 20, k = 8, a = 16), each passing at the ceiling and failing
at ceiling + 1. The scripts are in the submission package.

## Scope and novelty

Prior-art search (2026-12-07): the full track ledger via `pnp list`
(175 records: 154 credited, 19 rejected, 1 expired, 1 submitted) contains
no query ceiling for this witness and no record mentioning 69,436; the
open PRs against `research` contain exactly two query ceilings, PR #269
(one-tree PORS+FP, 1,081,390) and PR #170 (split-height PORS+FP,
1,050,596), both a different family and geometry; GitHub code and issue
search for 69436 over this repository returns nothing; PR #274's audit
note mentions neither a ceiling nor this witness. The number 69,436 is
new: pr-187 certifies its witness at 2^16 only and never states how far
past 2^16 it survives. This note computes exactly that, for one credited
witness, under the track's own exact predicate. It is the FORS+C analogue
of the PORS+FP query ceilings in PRs #269 and #170.

## Limitations

Research note, not a Lean proof: the certificate is exact integer
arithmetic reproducible from the Appendix script, not checked by the six
Lean checkers. The claim concerns only the stated conditional occupancy
predicate for this one witness; it is not a QROM or multi-user security
reduction, and it does not bound the universal query ceiling over all
FORS+C geometries (a different, open problem). The 2^-128 threshold and
the Regime A box are the track's conventions. No claim is made about
other witnesses: pr-132's tuple ceilings at 70,256 and pr-111's plain
ceiling at 71,401 are consistency checks only.

## Reproduce

Run the Appendix script with Python 3 (stdlib only, ~15 s): it prints
`69436 PASS no-fail` and `69437 no-pass FAIL`, i.e. the upper-bound
certificate holds at 69,436 and the partial sum alone already exceeds
the threshold at 69,437.
The package also holds the two full verification scripts
(`verify_exact.py`, `verify_independent.py`) and their logs.

## Appendix: exact ceiling check

```python
# ceiling_check.py -- Python 3, stdlib only. Prints PASS at 69436, FAIL at 69437.
from math import comb
from fractions import Fraction
H, A, M, Z, Q = 2**13, 2**17, 8, 20, 69436
R, rho = 60, Fraction(4, 25)
def g(r): return A**r - (A-1)**r
def term(q, r):
    return 0 if r == 0 else comb(q, r) * (H-1)**(q-r) * (A**(q-r) * g(r))**M
def rb(q, r):
    return Fraction(q-r, r+1) * Fraction(1, H-1) * Fraction(r+1, r)**M
for q in (Q, Q+1):
    P = sum(term(q, r) for r in range(R+1)); t = term(q, R+1)
    assert rb(q, R) <= rho and rb(q, R+5) <= rb(q, R)
    e = Z + (13 + 17*M) * q
    print(q, 'PASS' if 2**128 * (21*P + 25*t) <= 21 * 2**e else 'no-pass',
          'FAIL' if 2**128 * P > 2**e else 'no-fail')
```
