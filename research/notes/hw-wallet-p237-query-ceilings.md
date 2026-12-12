# Exact 128-Bit Query Ceilings and Finite-h Dispersion for the Seven PR #237 Hardware-Wallet FORS+C Profiles

## Summary

Credited record `pr-237-c2e0f6317b8f-b3b57a02d1b6` (`hardware-wallet-envelope-fors-profiles`) certifies seven SPHINCS- (WOTS+C + FORS+C) parameter profiles **P1-P7** whose expected signing cost is at most 50,000 hashes and whose verification gas is under 500,000 gas in the track's model, at nominal signing budgets $q_s = 2^{16}$ (P1, P2, P3, P6) or $q_s = 2^{20}$ (P4, P5, P7). Subsequent credited work proved that P1 (27,646 signing hashes) and P4 (44,414 signing hashes) are globally signing-minimal in the benchmark box (`hardware-wallet-envelope-min-signing`), and certified 99% / 99.9% signing-hash deadline budgets for P1-P7 (`bitctrl-hardware-signing-deadlines`), but **none of these records states how many signatures beyond $2^{16}$ or $2^{20}$ each profile sustains before violating the track's 128-bit FORS+C security predicate**.

Using exact integer arithmetic (scale-$2^{320}$ bracketed binary exponentiation, exact integer hit powers, and an exact geometric tail bound at $R = 70$) together with monotonicity of the binomial FORS+C occupancy risk in $q$, we certify the exact maximum query budget $q^*$ (PASS at $q^*$, FAIL at $q^*+1$) for all five distinct $(h, k, a, z)$ geometries covering P1-P7:

| Profiles | $(h, k, a, z)$ | Certified $q_s$ | Exact ceiling $q^*$ | Headroom ($q^* - q_s$) | Headroom % | $-\log_2(2^{-z} S(q^*))$ | $-\log_2(2^{-z} S(q^*+1))$ | $q^*/2^h$ |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| P1, P6 | $(16, 28, 7, 7)$ | 65,536 | **68,544** | +3,008 | +4.59% | 128.000062 | 127.999850 | 1.04589844 |
| P2 | $(15, 31, 7, 8)$ | 65,536 | **68,338** | +2,802 | +4.28% | 128.000122 | 127.999857 | 2.08551025 |
| P3 | $(15, 24, 8, 9)$ | 65,536 | **68,193** | +2,657 | +4.05% | 128.000121 | 127.999898 | 2.08108521 |
| P4, P7 | $(20, 28, 7, 7)$ | 1,048,576 | **1,096,639** | +48,063 | +4.58% | 128.000003 | 127.999989 | 1.04583645 |
| P5 | $(20, 27, 7, 11)$ | 1,048,576 | **1,126,408** | +77,832 | +7.42% | 128.000005 | 127.999993 | 1.07422638 |

## Predicate and Exact Certification Method

Under `pr-109` (`ConditionalSec128`) and `pr-237` (`prof`), a FORS+C tuple $(h, k, a, z)$ with $h = d \cdot u$ and $z \ge a$ satisfies the compressed $(k-1)$-tree, $2^{-z}$ occupancy predicate at query count $q$ iff
$$S(q) := \sum_{r=1}^{q} \binom{q}{r} 2^{-hr} (1 - 2^{-h})^{q - r} \left(1 - (1 - 2^{-a})^r\right)^{k-1} \le 2^{z - 128}.$$

Since $f(r) = (1 - (1 - 2^{-a})^r)^{k-1}$ is strictly increasing in $r \ge 0$ and $\mathrm{Binom}(q+1, 2^{-h})$ stochastically dominates $\mathrm{Binom}(q, 2^{-h})$, $S(q)$ is strictly increasing in $q$. Therefore a single PASS certificate at $q^*$ and FAIL certificate at $q^*+1$ uniquely determine the exact query ceiling $q^*$.

To certify both adjacent endpoints without floating-point rounding:
1. Fix scale $S = 2^{320}$ and compute integer brackets $L_0 \le S (1 - 2^{-h})^q \le U_0$ via floor/ceil binary exponentiation.
2. Step $r = 1, \dots, R$ ($R = 70$) via the exact binomial recurrence $P(r) = P(r-1) \frac{q-r+1}{r(2^h-1)}$, maintaining certified integer lower/upper brackets $(L_r, U_r)$, and multiply by the exact rational $f(r) = \frac{(2^{ar} - (2^a-1)^r)^{k-1}}{2^{ar(k-1)}}$ with floor/ceil rounding.
3. Bound the remaining tail $r > R$ using $f(r) \le 1$ and the strictly decreasing binomial ratio $\rho = \frac{q-R}{(R+1)(2^h-1)} < 1$:
   $$\sum_{r=R+1}^{q} P(r) f(r) \le \frac{P(R+1)}{1 - \rho} \le \left\lceil \frac{U_{R+1} \cdot (R+1)(2^h-1)}{(R+1)(2^h-1) - (q-R)} \right\rceil.$$
   Across all five geometries, $\rho \le 0.0294$, so the tail upper bound at $R = 70$ is negligible compared to $2^{z-128}$.
4. **PASS** is certified when $\sum_{r=1}^R U_r^{\text{term}} + T_{\text{hi}} \le 2^{320 - (128 - z)}$. **FAIL** is certified when $\sum_{r=1}^R L_r^{\text{term}} > 2^{320 - (128 - z)}$.

### Cross-Check Against PR #314

Running the same exact integer checker at $R = 70$ on the `pr-187` 3,044-byte witness $(h, k, a, z) = (13, 9, 17, 20)$ reproduces PR #314's exact ceiling: `69,436` PASS ($-\log_2(2^{-20} S) = 128.000061$) and `69,437` FAIL ($127.999931$).

## Structural Findings

1. **Finite-$h$ binomial dispersion vs. naive $16\times$ scaling (P1/P6 vs. P4/P7):** Profiles P1/P6 ($h=16$) and P4/P7 ($h=20$) share the exact same $(k, a, z) = (28, 7, 7)$ and nominal mean $\lambda = q_s / 2^h = 1$. Naive $16\times$ scaling of P1/P6's ceiling predicts $16 \times 68,544 = 1,096,704$, which **overstates** P4/P7's actual ceiling ($1,096,639$) by **65 signatures** ($q^*/2^{16} = 1.04589844$ vs. $q^*/2^{20} = 1.04583645$). Because $\mathrm{Var}(\mathrm{Binom}(q, 2^{-h})) = \lambda(1 - 2^{-h})$ increases toward the Poisson($\lambda$) variance $\lambda$ as $h$ grows, finite-$h$ concentration slightly tightens risk at $h=16$ relative to $h=20$.
2. **Trade-off inversion against signing-deadline headroom:** In `bitctrl-hardware-signing-deadlines`, P5 had the highest 50,000-hash signing-deadline overrun probability (19.75%). Conversely, in query-budget headroom, **P5 has the largest margin of all seven profiles (+7.42%, +77,832 signatures)**, whereas the lowest-gas profile P3 (266,720 gas) has the tightest margin (+4.05%, +2,657 signatures).

## Limitations

This is a computational research note verified by exact integer arithmetic in Python 3, not a 6-checker Lean 4.36 proof. It evaluates only the track's conditional FORS+C occupancy predicate `ConditionalSec128` for the seven credited PR #237 profiles; it is not a QROM or multi-user reduction and makes no claim about signing-hash, verifier-hash, or gas optimality.

## Appendix: Reproducible Exact Integer Checker (Python 3 stdlib)

```python
#!/usr/bin/env python3
from decimal import Decimal, getcontext
getcontext().prec = 80

def exact_certify(q, h, k, a, z, R=70, B=320):
    t, M, A, S = k - 1, 1 << h, 1 << a, 1 << B
    lo, hi = S, S
    b_lo, b_hi, e = ((M - 1) * S) // M, ((M - 1) * S + M - 1) // M, q
    while e > 0:
        if e & 1:
            lo = (lo * b_lo) // S
            hi = (hi * b_hi + S - 1) // S
        e >>= 1
        if e > 0:
            b_lo = (b_lo * b_lo) // S
            b_hi = (b_hi * b_hi + S - 1) // S
    pmf_lo, pmf_hi = lo, hi
    sum_lo = sum_hi = 0
    Ar = Am1r = 1
    for r in range(1, R + 1):
        num, den = q - r + 1, r * (M - 1)
        pmf_lo = (pmf_lo * num) // den
        pmf_hi = (pmf_hi * num + den - 1) // den
        Ar *= A
        Am1r *= (A - 1)
        f_num, f_den = (Ar - Am1r) ** t, Ar ** t
        sum_lo += (pmf_lo * f_num) // f_den
        sum_hi += (pmf_hi * f_num + f_den - 1) // f_den
    rn = R + 1
    p_next = (pmf_hi * (q - rn + 1) + rn * (M - 1) - 1) // (rn * (M - 1))
    rho_n, rho_d = q - R, rn * (M - 1)
    assert rho_n < rho_d
    tail_hi = (p_next * rho_d + (rho_d - rho_n) - 1) // (rho_d - rho_n)
    thresh = 1 << (B - (128 - z))
    return (sum_hi + tail_hi) <= thresh, sum_lo > thresh

CASES = [
    ("pr-187", 13, 9, 17, 20, 69436),
    ("P1/P6",  16, 28, 7, 7, 68544),
    ("P2",     15, 31, 7, 8, 68338),
    ("P3",     15, 24, 8, 9, 68193),
    ("P4/P7",  20, 28, 7, 7, 1096639),
    ("P5",     20, 27, 7, 11, 1126408),
]
for name, h, k, a, z, qs in CASES:
    p_ok, p_bad = exact_certify(qs, h, k, a, z)
    f_ok, f_bad = exact_certify(qs + 1, h, k, a, z)
    assert p_ok and not p_bad and not f_ok and f_bad
    print(f"{name:6s} q*={qs:>7d} PASS / {qs+1:>7d} FAIL")
```
