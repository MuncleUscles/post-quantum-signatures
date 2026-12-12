# Two-use chain encodings: 477 suffice; two-level encodings need at least 775

Let M=2²⁵⁶. Coordinates are the remaining steps on ordered hash chains. For every distinct target and one or two other messages, some target coordinate must strictly exceed all the others there. This is the track's deterministic zero-error CoverFree 2 criterion. We prove three finite achievability results, not a new chain lower bound of 477:

|16-position chains|Result for all M messages|Verifier chain steps per signature|
|---:|---|---:|
|477|A deterministic code exists; no efficient indexing is supplied.|2,057|
|712|A deterministic code exists with a polynomial-time encoder and three small field elements as advice; no specific good key is certified.|3,066|
|830|Same encoder, and an honestly sampled public key is globally bad with probability less than 2⁻¹²⁸.|3,560|

By contrast **every binary two-cover-free code needs at least 775 coordinates** at this message count. At one 32-byte digest per chain, 477 entries occupy 15,264 bytes versus at least 24,800 binary-chain payload bytes. This does NOT compare against a stateful scheme, ordinary one-time signatures, an aggregate proof, or total computation. Longer chains buy the reduction. Track PRs 23 and 32 give converse results; PRs 43–45 argue that 131 chains are insufficient. Nothing here settles 132. This note has a mathematical proof and executable exact-integer checks, not a Lean certificate.

## One probability, computed without independence between coordinates

Fix a histogram h with n digits in all. Its type class has T=n!/∏hᵢ! words. Distinct words have the same sum, so neither covers the other. With x fixed and y,z independent uniform type words, write p=Pr[x≤max(y,z)]. This is independent of x by permutation symmetry.

Sort positions by increasing x. View y,z as independent permutations of labeled digit tokens; forgetting token labels gives uniform type words. For inclusion–exclusion select rows where both tokens must be strictly below x. Their allowed token sets are nested. If j rows were already selected and a tokens are below the new threshold, selecting this row gives (a−j)² choices when j<a, none otherwise. Skip or select, processing j in descending order: D[0]=1 initially; D[j+1]+=D[j](a−j)². For k selected rows the unconstrained tokens have (n−k)!² completions. Hence p=Σ(−1)ᵏ D[k](n−k)!²/(n!)². This counts equality as failure to escape. The checker independently enumerates every ternary histogram of lengths 1 through 6.

## Existence in 477 coordinates

On the type H477 below, put one hyperedge on each unordered triple of distinct words in which some word is covered by the other two. An independent set is exactly a two-cover-free family since singleton domination is impossible. There are at most pT³/2 edges: counting ordered triples with replacement overcounts each edge at least twice. By coordinate symmetry every vertex has the same degree d≤3pT²/2.

Use the Caro–Tuza random-priority argument. Give every vertex an independent continuous uniform priority; keep it unless it is last in an incident edge. The retained set contains no edge. Conditional on a vertex priority t, its eligibility events for the incident edges are increasing events in the independent neighboring priorities. Harris's inequality gives retention probability ≥(1−t²)ᵈ. Put I_d=∫₀¹(1−t²)ᵈdt, so some independent set has size ≥TI_d. By integration by parts I_d/I_(d−1)=2d/(2d+1); √d I_d increases because 4d³−(d−1)(2d+1)²=3d+1. For d≥2, I₂=8/15 gives an independent set whose squared size is at least T²·128/(225d)≥256/(675p). For d≤1 use I_d≥2/3 and T≥2M. The integer certificate verifies 675M²p<256. Choose any M surviving words and bijectively label them by digests. This last step need not be computationally feasible.

## Succinct encoding without expurgation

Use the prime P=2³²¹⁷−1 (Lucas–Lehmer check below). Interpret each digest as an integer m<M<P. Independently sample three uniform field elements a,b,c once; they are public encoder parameters. Map m to ((am²+bm+c) mod P) mod T, then unrank that index lexicographically in its type. The three coefficients fit in 1,207 packed bytes. Unranking tries at most 16 symbols per position using integer arithmetic on multinomial counts, not a message lookup table. Uniform field sampling can use rejection from uniform 3217-bit draws. There is no per-signature randomness.

For three distinct digest inputs, their polynomial values are independent uniform field elements: the 3×3 Vandermonde matrix has nonzero determinant. Reduction modulo T gives each type word probability at most ceil(P/T)/P≤(1+T/P)/T. Therefore the probability of a covered designated target on this triple is at most p(1+T/P)³. Union over M·C(M−1,2) choices. A collision between two message words is included: with any third distinct message it yields a covered target. Distinct same-type words cannot dominate singly. Thus absence of all bad triples proves injectivity and zero-error coverage for the entire domain, even if the two messages are chosen after seeing the public key.

For H712 the exact union bound is <1, giving a good succinct key; for H830 it is <2⁻¹²⁸. These are **key-generation probabilities**, not average-message guarantees or claims that any particular key is good. The latter construction can be evaluated efficiently, but we give neither efficient certification for a particular key nor a production signature system. Signature chain steps are Σi·hᵢ; signing from the opposite end needs 15n−Σi·hᵢ, excluding the other protocol costs.

## Why two-level coordinates cannot match 477

Partition a binary family by weight w. In an odd class append one common point, giving even weight 2s=w+(w mod 2) on k+(w mod 2) points. In each member X pair its s-subsets with their complements in X. At least one half of every pair belongs to no other class member: otherwise the two owners cover X. A private half counts for only one owner. The class size is therefore at most floor(2·C(k+(w mod 2),s)/C(2s,s)); this loose bound also holds when w=0. At k=774 the sum over all weights is strictly below M by integer arithmetic. Padding by zeros covers smaller lengths. This is a finite application of the classical private-subset method, not a new asymptotic binary theorem.

## Prior work and limits

Kautz–Singleton, [Nonrandom Binary Superimposed Codes](https://doi.org/10.1109/TIT.1964.1053689); Erdős–Frankl–Füredi, [cover-free families](https://doi.org/10.1007/BF02772959); D'yachkov et al., [constant-weight random coding for disjunctive codes](https://doi.org/10.1134/S0032946014010037); Caro–Tuza, [hypergraph independent sets](https://doi.org/10.1002/jgt.3190150110). Polynomial limited-independence hashing, enumerative coding, inclusion–exclusion and Lucas–Lehmer are standard. The contribution is the finite radix-16 parameter certificate, its chain-count separation, and the global good-key bound for a compact encoder. No claim of global historical priority, optimality, EUF-CMA security, or performance against other post-quantum schemes. Hash collisions, preimages, message hashing, public-key authentication, and aggregation are outside the combinatorial result.

## Reproduce (Python 3, standard library, assertions enabled)

```python
from collections import Counter
from fractions import Fraction
from itertools import permutations, product
from math import comb, factorial, prod

H477 = (113,55,44,38,34,30,27,25,22,20,17,15,13,11,8,5)
H712 = (169,82,66,57,50,45,41,37,33,29,26,22,19,16,12,8)
H830 = (197,96,77,67,59,53,47,43,38,34,30,26,22,18,14,9)
M = 2**256
P = 2**3217 - 1

def count(h):
    n = sum(h)
    d = [1] + [0]*n
    smaller = 0
    for mult in h:
        for row in range(mult):
            for j in reversed(range(smaller)):
                d[j+1] += d[j]*(smaller-j)**2
        smaller += mult
    den = factorial(n)**2
    num = sum((-1)**j * v * factorial(n-j)**2 for j,v in enumerate(d))
    return Fraction(num, den)

def ways(h):
    return factorial(sum(h)) // prod(factorial(k) for k in h)

def unrank(h, rank):
    h = list(h)
    size = ways(h)
    if not 0 <= rank < size:
        raise ValueError('rank outside type class')
    word = []
    for left in range(sum(h), 0, -1):
        for j,c in enumerate(h):
            block = size*c//left
            if rank < block:
                word.append(j)
                h[j] -= 1
                size = block
                break
            rank -= block
    return tuple(word)

def encode(h, key, msg):
    if not 0 <= msg < M or len(key)!=3 or not all(0<=x<P for x in key):
        raise ValueError('bad message or key')
    a,b,c = key
    return unrank(h, (((a*msg+b)*msg+c)%P)%ways(h))

def run():
    for n in range(1,7):
        for k in range(n+1):
            for j in range(n-k+1):
                h = [k,j,n-k-j]
                x = tuple(v for v,m in enumerate(h) for _ in range(m))
                W = sorted(set(permutations(x)))
                assert [unrank(h,i) for i in range(len(W))] == W
                hits = sum(all(a<=max(b,c) for a,b,c in zip(x,y,z)) for y,z in product(W,repeat=2))
                assert count(h) == Fraction(hits,len(W)**2)
    assert all(3217 % i for i in range(2,57))
    s=4
    for _ in range(3217-2):
        s=(s*s-2)%P
    assert s==0
    p=count(H477)
    binary = sum(2*comb(774+w%2,(w+1)//2)//comb(w+w%2,(w+1)//2) for w in range(775))
    assert binary < M
    assert ways(H477) >= 2*M
    assert 256*p.denominator > 675*M*M*p.numerator
    assert sum(H477)==477 and sum(i*x for i,x in enumerate(H477))==2057
    for h,n,risk,steps in [(H712,712,1,3066),(H830,830,2**128,3560)]:
        T=ways(h)
        p=count(h)
        assert T<P and risk*M*comb(M-1,2)*p*(1+Fraction(T,P))**3 < 1
        assert sum(h)==n and sum(i*x for i,x in enumerate(h))==steps
        v=encode(h,(123,456,789),M-1)
        assert [Counter(v)[i] for i in range(16)]==list(h)
    print('PASS: 83 small types; binary needs >=775; radix-16 suffices at 477; succinct 712; 830 global failure < 2^-128.')

if __name__ == '__main__':
    run()
```
