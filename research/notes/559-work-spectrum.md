# A bounded hash-work spectrum for the explicit 559-chain encoder

In the two-use, zero-error model of PRs #23, #53 and #55, a target codeword must exceed both rival codewords in a common coordinate, with repeated rivals allowed. We retain 559 radix-16 chains and the entire 256-bit message space. Let $V$ be the sum of the 559 digits and use #53's cost convention: verification takes $V$ forward chain hashes and signing takes $8385-V$. The following bounds count chain hashes separately from message encoding, framing and authentication.

| Encoder | Verification hashes | Maximum signing hashes | Encoding work |
| --- | ---: | ---: | --- |
| #55 | 1683–3342 | 6702 | Direct |
| New inner table | 2236–3026 | 6149 | Direct |
| Four free coefficients | 2536–2838 | 5849 | Direct path on over 99.891% of uniform digests |
| Fourteen-moment subfamily | 2608–2766 | 5777 | Existence and finite enumeration |

## Direct encoder

The 83 rows of seven digits below were obtained by altering individual entries of the credited #53 table, checking whether targets still beat each pair of rivals, and trading digits between coordinates to narrow the range of row sums. Each row is written as seven hexadecimal digits in coordinate order. The certificate checks every target against every unordered rival pair, including repeated rivals. New row sums range from 28 through 38.

For $0\le m<2^{256}$, use its 41 base-83 digits as the coefficients of a polynomial over the prime field. Its highest coefficient $a$ is binary and its next coefficient is $b$. Emit the table row for each of the 79 evaluations at $0,\ldots,78$. Append the six digits of #55's tag. For $a=0$ emit the positive triple indexed by $b$ followed by three zeros, and reverse the blocks for $a=1$. The triples are the first 83 lexicographically ordered triples in $\{1,\ldots,15\}^3$ of sum 24. This works throughout the larger family of $2\cdot83^{40}$ polynomial messages. The complete proof for #55's original table was formalized in #56.

Indeed, a distinct rival sharing $h$ leading coefficients with the target, truncated at two, agrees with it on at most $40-h$ finite inputs by the root bound. If the two agreement sets cover all 79 points, then $h_1+h_2\le1$. Either both rivals have the opposite bit, or one shares the bit and differs in its next coefficient. In the first case every target triple digit beats both zeros. In the second, two distinct equal-sum triples differ in a digit where the target is strictly larger, and the opposite-bit rival has zero there. If agreement sets do not cover the points, the new certified inner table separates both rivals. The direct endpoints are attained by constant polynomials taking a field value of minimum or maximum row sum.

## An injective bounded-work encoding with a short common path

Write $q=83$, let $r(x)$ be the sum of table row $x$, and put $Q=\sum_x r(x)=2798$. Fix all polynomial coefficients above degree three. The $N=q^4$ four-digit suffixes give four-wise independent, uniform field values at any four distinct finite points. The evaluation matrix on the four free coefficients has the Vandermonde determinant, which is nonzero for distinct points; fixed coefficients translate these values. The same argument applies to any $k$ distinct points when the lowest $k$ coefficients are free.

Set $Z(x)=qr(x)-Q$; its field-uniform mean is zero. For 79 evaluations set $Y=\sum_i Z(p(i))$. The fourth moment of $Y$ is that of 79 independent copies. Writing $s_j=\sum_x Z(x)^j$, its numerator with denominator $q^2$ is $79q s_4+3\cdot79\cdot78 s_2^2$. Only the equal-index and paired-index terms survive. If the evaluation-block digit sum is outside $[L,H]=[2512,2814]$, then $|Y|\ge d=\min(79Q-q(L-1),q(H+1)-79Q)$. The certificate applies Markov's inequality to $Y^4$ with exact integers. In *every* fixed prefix at most 51,538 suffixes are bad.

There are $P=2q^{36}$ high prefixes. Set $K=\lceil2^{256}/P\rceil=47,406,465$, leaving $N-K=51,856$ spare suffixes per prefix. Divide the digest by $K$ to get a high-prefix index and a primary suffix index $i<K$. Use $i$ if its work is in range. Otherwise map the $j$th bad primary suffix to the $j$th good spare suffix in increasing order. The bound on all bad suffixes guarantees that enough good spares exist. Good primaries, repaired primaries and distinct prefixes therefore give distinct words. Restricting the polynomial family preserves two-use separation.

The entire encoder needs at most $N=47,458,321$ suffix tests per input in the straightforward implementation. Among uniformly distributed digests the fraction requiring a spare is at most $51538\lceil2^{256}/K\rceil/2^{256}<0.00109$. The reference code prioritizes clarity; an exceptional call can be expensive. Its input-dependent running time may be relevant to applications. The signing and verification bounds refer only to the chain operations.

## A stronger existence bound

Alternatively fix just the leading bit and let all 40 remaining coefficients vary. The first 14 moments at 79 points equal the independent model by the same Vandermonde argument. If $T=2q^{40}$ and the evaluation-block digit sum falls outside $[2584,2742]$, Markov's bound for the fourteenth power gives a bad fraction at most $(T-2^{256})/T$. The program checks this exact inequality by a binomial moment recurrence. At least $2^{256}$ words remain. An ordering of them gives an injection, but the stated direct and four-suffix running-time bounds concern the first two new constructions.

## Reproduction

Run this one Python 3 block. It contains the complete modified table, the evaluator, the bounded encoder, all finite separation checks and both integer moment comparisons. For the direct encoder use `encode(coefficients(m,41))`.

```python
from itertools import combinations_with_replacement, product
from math import comb

TABLE = [tuple(int(d, 16) for d in row) for row in """
47a9323 826013d 08d5215 0293a56 110aa0b 286c621 32ac140 29c1116 2083b0a
f113535 b25034a 10050bc 934007c 56b9022 26f3203 c162268 11a2b54 0b5d113
4027d07 167f020 2074c18 303198c 110439e 80900b0 91731a7 0570e61 1ab1008
10140e9 73614b6 605063e 7ba1100 11e4941 34001f8 20207ad 82415a8 0190c83
6008b25 3e63530 2e18260 10c0a92 299b241 53021da 64523b7 6c91131 54110cb
c406930 8635770 6912970 4d002e0 36aa432 37e1204 c530129 33bb330 a703c10
204256f 1d7b002 70802c5 9724761 512b906 0481d71 a07030b 45ca021 1363f42
2f46430 a515842 5a87340 e410626 259d500 7506785 174e232 d025190 d202737
1c3c004 9006e03 9232499 418e400 e054080 b604a21 10d9151 62704d2 8821a50
7449814 b0170a0
""".split()]
q, n, M = 83, 79, 2**256
rows = [sum(w) for w in TABLE]
assert len(TABLE) == q and all(len(w) == 7 for w in TABLE)
assert (min(rows), max(rows), sum(rows)) == (28, 38, 2798)
checks = 0
for x, row in enumerate(TABLE):
    witnesses = [sum((u>v) << j for j,(u,v) in enumerate(zip(row,other)))
                 for y,other in enumerate(TABLE) if y != x]
    for a,b in combinations_with_replacement(witnesses,2):
        assert a & b
        checks += 1
assert checks == 282449

layer = [t for t in product(range(1,16),repeat=3) if sum(t)==24][:83]
def coefficients(m, count):
    ds = []
    for _ in range(count):
        m, d = divmod(m, q)
        ds.append(d)
    assert m == 0
    return ds

def symbols(ds):
    vals = []
    for i in range(n):
        v = 0
        for d in reversed(ds):
            v = (v*i+d) % q
        vals.append(v)
    return vals

def encode(ds):
    a,b = ds[40],ds[39]
    assert len(ds)==41 and a in (0,1)
    tag = layer[b]+(0,0,0) if a==0 else (0,0,0)+layer[b]
    return tuple(d for v in symbols(ds) for d in TABLE[v]) + tag

N = q**4
prefixes = 2*q**36
K = (M + prefixes - 1)//prefixes
assert (N,K,N-K) == (47458321,47406465,51856)
Q = sum(rows)
z = [q*r-Q for r in rows]
assert sum(z) == 0
def distance(lo, hi):
    return min(n*Q-q*(lo-1), q*(hi+1)-n*Q)
# Endpoints here count only the 79 evaluation blocks, excluding the tag.
lo, hi = 2512,2814
fourth_numer = n*q*sum(v**4 for v in z) + 3*n*(n-1)*sum(v*v for v in z)**2
bad_bound = (N*fourth_numer)//(q**2 * distance(lo,hi)**4)
assert bad_bound == 51538 <= N-K
assert 100000 * bad_bound * ((M+K-1)//K) < 109*M
def bounded(m):
    if not 0 <= m < M:
        raise ValueError("256-bit message required")
    p, slot = divmod(m,K)
    high = coefficients(p,37)
    assert high[-1] in (0,1)
    def good(s):
        return lo <= sum(rows[v] for v in symbols(coefficients(s,4)+high)) <= hi
    if not good(slot):
        rank = 1+sum(not good(s) for s in range(slot))
        for s in range(K,N):
            if good(s):
                rank -= 1
                if rank == 0:
                    slot = s
                    break
        else:
            raise AssertionError("exhausted reserved suffixes")
    return encode(coefficients(slot,4)+high)

# Compute the exact 14th moment, using numerators with denominator q^j
# after j independent draws.
order=14
mom=[1]+[0]*order
one=[sum(v**k for v in z) for k in range(order+1)]
for _ in range(n):
    mom=[sum(comb(k,j)*mom[k-j]*one[j] for j in range(k+1))
         for k in range(order+1)]
total=2*q**40
d=distance(2584,2742)
assert d>0 and total*mom[14] <= (total-M)*q**n*d**14
assert (79*28+24,79*38+24,15*559-79*28-24)==(2236,3026,6149)
assert (lo+24,hi+24,15*559-lo-24)==(2536,2838,5849)
assert (2584+24,2742+24,15*559-2584-24)==(2608,2766,5777)
# Message zero exercises the exceptional path.
assert not lo<=n*rows[0]<=hi
for m in (0,1,7,82,83,K,M-1):
    word=bounded(m)
    assert len(word)==559 and 2536<=sum(word)<=2838
print(checks,bad_bound,(2236,3026),(2536,2838),(2608,2766))
```

## Sources and scope

[PR #53](https://github.com/MuncleUscles/post-quantum-signatures/pull/53) supplies the search seed, seven-digit field-symbol interface and chain-cost convention. [PR #55](https://github.com/MuncleUscles/post-quantum-signatures/pull/55) supplies the 79-evaluation architecture and six-digit tag. [PR #56](https://github.com/MuncleUscles/post-quantum-signatures/pull/56) formalizes the original full 559-chain encoder. [Schmidt, Siegel and Srinivasan (1995)](https://doi.org/10.1137/S089548019223872X) treat tail bounds under limited independence. The present thresholds use exact moments of this specific table. The construction addresses combinatorial two-use separation and chain work. It does not evaluate a full signature security reduction or an end-to-end aggregation system.
