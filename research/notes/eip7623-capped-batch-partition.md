# Optimal capped partitions for EIP-7623-priced signature aggregates

A one-proof crossover does not determine how to partition claims when an
aggregate proof has a hard batch cap. Under an explicit affine execution
and calldata model, the gas-optimal policy uses the minimum number of
transactions and distributes claims as evenly as integer sizes permit.
Filling batches to the cap before placing the remainder can cost more.

## Model

There are N independent signature claims for the proof-friendly aggregation
setting of [PR #109](https://github.com/MuncleUscles/post-quantum-signatures/pull/109).
The validated backend can prove any group of b claims, 1 <= b <= M.
There is one proof transaction per group. Claim ordering, cancellation,
and signature verification are handled by the backend's existing rules.
Use a homogeneous workload with T(b) = u + v*b EIP-7623 calldata tokens
and execution gas E(b) = e + d*b. All parameters are nonnegative. Fixed
proof bytes, framing and verification overhead are included in u and e.
The EIP-7623 rule for these non-creation transactions is

    G(b) = 21000 + max(E(b) + 4*T(b), 10*T(b)).

Calldata tokens count one per zero byte and four per nonzero byte. The
formulas apply to exact counts under the assumptions, or to the upper
bound model if those counts are upper bounds. This is not a measurement
of the deployed block circuit. In particular, the proof transactions
are a stated settlement model, not a proposal to change EIP-8288's
block-level proof rules.

## Optimal partition

Let m be the number of transactions. For fixed m, let q = floor(N/m)
and r = N - m*q. The optimum is

    (m-r)*G(q) + r*G(q+1),

with r copies of q+1 and m-r copies of q. To see this, note that the
maximum of affine functions is convex, so the finite differences
G(b+1)-G(b) are nondecreasing. If two groups have sizes x<y-1, moving
one claim from y to x cannot increase cost. The sum of squared sizes
strictly decreases under this move, so repeated moves reach the
balanced sizes. They are feasible whenever m >= ceil(N/M) and m <= N.

It remains to compare different feasible values of m. Let P be the
piecewise-linear interpolation of G at integer batch sizes. Every
linear piece of P has nonnegative intercept. Indeed, write G as the
maximum of two affine functions with nonnegative intercepts, including
the transaction base in each. If a branch with slope s and intercept a
is active at the right endpoint k+1, then
G(k) >= a + s*k and G(k+1) = a + s*(k+1). Consequently the secant slope
d_k = G(k+1)-G(k) is at most s. The interpolated intercept
G(k+1)-d_k*(k+1) is at least a >= 0.

On each interpolation interval P(x)/x is therefore nonincreasing,
and continuity gives the same globally. The balanced cost equals
m*P(N/m) = N*[P(N/m)/(N/m)], so it is nondecreasing as m increases.
Thus the minimum feasible m = ceil(N/M), with balanced sizes, is
globally optimal. If M=1 there is just one feasible count and the
conclusion is immediate. Including the strictly positive base gas
makes the comparison strict when distinct feasible counts exist.

If each proof's failure probability is bounded by the same epsilon_p
and each signature has error at most epsilon_s in the stated security
model, a union bound gives m*epsilon_p+N*epsilon_s without independence.
A minimum-transaction partition also minimizes that bound. This does
not establish either error parameter or a block proof soundness theorem.

## Strict improvement example

Take N=76, M=64, 1,024 nonzero proof/framing bytes per transaction,
96 nonzero calldata bytes per claim, and an illustrative fixed 110,000
execution gas, with no execution slope. The two active lines are
126384+1536*b and 40960+3840*b before base gas. The cap-first partition
(64,12) consumes 473,536 gas. The optimal sizes (38,38) consume
415,760 gas, saving 57,776 (about 12.2%). This example is a model
calculation, with no throughput or gas benchmark claim.

The proof explains why cap-first can be optimal inside a single affine
pricing regime yet lose when one group is calldata-floor dominated and
another is execution dominated. A builder can compute the exact optimum
in constant time under this model by using the quotient and remainder.

## Reproduce

The Python checker enumerates every feasible next group with dynamic
programming and checks the predicted total against the exact optimum.

```python
from functools import cache
from itertools import product

def optimal(n, cap, gas):
    m = (n + cap - 1) // cap
    q, r = divmod(n, m)
    return (m - r) * gas(q) + (r * gas(q + 1) if r else 0)

for u, v, e, d in product((0, 2, 11), repeat=4):
    def scaled_gas(b):
        tokens = u + v*b
        return 1 + max(e + d*b + 4*tokens, 10*tokens)

    for cap in range(1, 9):
        @cache
        def brute(n):
            if n == 0:
                return 0
            return min(scaled_gas(b) + brute(n-b)
                       for b in range(1, min(n, cap) + 1))

        for n in range(1, 26):
            assert optimal(n, cap, scaled_gas) == brute(n)

def example(b):
    tokens = 4096 + 384*b
    return 21000 + max(110000 + 4*tokens, 10*tokens)

assert example(64) + example(12) == 473536
assert optimal(76, 64, example) == 415760
```

## Prior art and boundaries

[EIP-7623](https://eips.ethereum.org/EIPS/eip-7623) specifies token pricing
and the floor. The batch crossover in PR #109 and the multi-profile
analysis in [PR #148](https://github.com/MuncleUscles/post-quantum-signatures/pull/148)
compare a single aggregate against standalone signatures. The present
result answers a different question: how to distribute an already
chosen aggregate workload across multiple capped proof transactions
when each incurs its own EIP-7623 floor. The result is an algebraic and
integer-optimization argument with an exhaustive small-instance check.
Heterogeneous claim costs, variable proof sizes, and nonaffine
execution are outside the theorem.
