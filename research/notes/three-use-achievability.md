# Three-use chain encodings: 1,118 chains suffice, and 1,484 admit a succinct deterministic encoder

Let M=2²⁵⁶. Coordinates are the remaining steps on ordered radix-16 hash chains. In the track's deterministic zero-error `CoverFree 3` model (PR #23), no codeword may lie coordinatewise below the maximum of one, two or three other codewords, so one key can sign up to three digests without enabling a forgery of a fourth. The track's credited bracket for the minimum number of chains is **196 ≤ K₃ ≤ 2,314**: the lower bound is the block-split bound 65r+1 (pr-32), and the upper bound is the explicit mixed-degree curve-evaluation encoder of pr-71, which improved our explicit Reed–Solomon concatenated encoder on 3,136 chains (pr-68). This note lowers the upper side by an existence argument with exact certificates:

|16-position chains|Result for all M digests, three uses|Verifier chain steps per signature (Σ i·hᵢ)|
|---:|---|---:|
|1,118|A CoverFree 3 family of M words exists (nonconstructive).|3,833|
|1,484|A deterministic encoder exists: one cubic polynomial over F_P (four field elements of advice), then unranking in a fixed type class.|5,086|
|1,670|The same encoder with an honestly sampled key fails anywhere on the whole 256-bit domain with probability < 2⁻¹²⁸.|5,743|

So K₃ ≤ 1,118, about 2.07 times fewer chains than the explicit 2,314 of pr-71. This is existence only: no concrete 1,118-chain family and no concrete good 1,484-chain key is given, whereas pr-71's 2,314-chain encoder is fully explicit and directly evaluable. The gap to 196 stays open. The method is the r = 2 argument of the credited note pr-49 (albert-mr), generalized to three uses: an exact nested-threshold count with cubed token choices, the Caro–Tuza bound on a 4-uniform hypergraph, and 4-wise independent polynomial hashing. Everything decisive is an exact integer or rational comparison in the script below.

## 1. Exact cover probability for three uses

Fix a digit histogram h=(h₀,…,h₁₅) with n=Σhᵢ. Its type class C_h has T=n!/∏hᵢ! words. Distinct words of one type have the same digit sum, so none lies below another. Fix x∈C_h and draw y,z,w independently and uniformly from C_h. Put p₃(h)=Pr[x ≤ max(y,z,w)] coordinatewise. By permutation symmetry this does not depend on x.

The complement event for one row i is that x_i strictly exceeds y_i, z_i and w_i. Inclusion–exclusion over the set S of rows forced to escape gives p₃=Σ_S(−1)^{|S|}Pr[all rows in S escape]. Sort rows by increasing x_i and view each of y,z,w as a uniformly random arrangement of n labelled digit tokens. If a tokens have digit below the current threshold and j rows are already selected, a new selected row has (a−j) choices for each of the three words, so (a−j)³ in total. The allowed token sets are nested, so the recursion D[j+1] += D[j]·(a−j)³ (j descending) counts the selections, and

p₃ = Σ_k (−1)^k D[k]·((n−k)!)³ / (n!)³.

Equality at a coordinate counts as covered, matching the model. The script checks this formula exactly against brute-force enumeration of all 124 types with three digits and n ≤ 5, and with four digits and n ≤ 4.

## 2. Existence in 1,118 chains

Take H₁₁₁₈=(388,126,96,81,70,61,53,49,42,37,30,26,22,18,12,7). Build a 4-uniform hypergraph on C_h with an edge on each set of four distinct words in which some word lies below the maximum of the other three.

**It suffices to avoid these edges.** A same-type word never lies below a single other word. If x ≤ max(y,z) inside a family of at least four words, then adding any fourth member w gives x ≤ max(y,z,w), which is an edge. So an independent set of size ≥ 4 is a CoverFree 3 family.

**Edge count and degree.** Ordered tuples (x,y,z,w)∈C_h⁴ with x ≤ max(y,z,w) number exactly p₃T⁴. Each edge yields at least 3!=6 of them: fix a covered member, then permute the other three. So the edge count is E ≤ p₃T⁴/6. Coordinate permutations act transitively on C_h and preserve the relation, so the hypergraph is regular, of degree d=4E/T ≤ (2/3)p₃T³.

**Selection.** This is the Caro–Tuza random-priority argument. Give every word an independent uniform priority and delete it if it has the largest priority in some incident edge. No edge survives. Conditional on a vertex's priority t, the events that it is not the largest in each incident edge are increasing in the neighbours' priorities. By Harris's inequality it survives with probability ≥ (1−t³)^d. So some independent set has size ≥ T·I_d with I_d=∫₀¹(1−t³)^d dt.

For d ≥ 1, Bernoulli's inequality gives (1−t³)^d ≥ 1−dt³. Integrating over [0,d^{−1/3}] gives I_d ≥ (3/4)d^{−1/3}. Hence the set has size ≥ M whenever (27/64)T³ ≥ M³d. That follows from 81 > 128·M³·p₃, and T cancels. For d=0 the whole class (T ≥ M) works. The script verifies **128·M³·p₃(H₁₁₁₈) < 81** in exact rationals. Choose any M survivors and label them bijectively by digests. This last step is not claimed to be efficient.

## 3. A succinct deterministic encoder in 1,484 chains

Let P=2⁹⁶⁸⁹−1, prime by the Lucas–Lehmer test in the script. Sample four uniform field elements a,b,c,e once as public parameters. Encode a digest m<M<P as unrank_h(((am³+bm²+cm+e) mod P) mod T), where unrank_h is lexicographic unranking in the type class: at most 16 trial symbols per position, using integer multinomial counts. There is no per-signature randomness and no lookup table.

For four distinct digests, the values of a uniformly random cubic are independent and uniform on F_P (the 4×4 Vandermonde determinant is nonzero). Reduction mod T gives each word probability at most ⌈P/T⌉/P ≤ (1+T/P)/T. So for a designated target m₀ and three other distinct digests, Pr[enc(m₀) ≤ max of the other three] ≤ p₃(1+T/P)⁴. Take a union over the M·C(M−1,3) choices.

If no bad event occurs, the encoder is injective, since a collision makes the target covered together with any two further digests. Its image is CoverFree 3: smaller coalitions are covered by padding with extra distinct digests, and the guarantee holds over the entire domain, even for digests chosen after seeing the key. The script verifies M·C(M−1,3)·p₃·(1+T/P)⁴ < 1 for H₁₄₈₄=(515,167,128,107,94,80,71,65,55,49,40,35,29,24,16,9), so a good key exists. For H₁₆₇₀=(577,188,144,121,105,91,80,73,62,56,46,39,33,27,18,10) the same quantity is < 2⁻¹²⁸. These are key-generation probabilities over the choice of (a,b,c,e), not average-message guarantees, and no concrete good key is certified here.

## 4. Context and costs

- The explicit encoders use 3,136 chains (pr-68, concatenated Reed–Solomon) and 2,314 chains (pr-71, mixed-degree evaluation on a Hermitian quotient with every digit at most 14). Open PR #72 proposes 2,122, still above 1,118. The existence bound 1,118 shows that the best explicit construction is still within a factor of about 2.07 of what random selection achieves, a concrete target for shorter explicit encoders (cf. the r=2 sequence pr-49 note → pr-53 explicit 567-chain encoder). The 1,484-chain encoder is not explicit: no good key is exhibited.
- Verifier steps are Σ i·hᵢ (pr-49's convention); signing from the opposite end costs 15n−Σ i·hᵢ.
- At one 32-byte digest per chain, 1,118 chains are 35,776 bytes per signature, versus 15,264 bytes for two uses (pr-49, 477 chains) and 2,112 bytes for one use (66 chains, pr-7). The marginal price of the third use is large; this quantifies the few-time trade-off the track asks about.

## Prior work and limits

PR #23, pr-32, pr-49 (albert-mr; the r=2 method generalized here), pr-53, pr-68, pr-71; Kautz–Singleton, [Nonrandom Binary Superimposed Codes](https://doi.org/10.1109/TIT.1964.1053689); Erdős–Frankl–Füredi, [cover-free families](https://doi.org/10.1007/BF02772959); D'yachkov et al., [constant-weight random coding for disjunctive codes](https://doi.org/10.1134/S0032946014010037); Caro–Tuza, [hypergraph independent sets](https://doi.org/10.1002/jgt.3190150110). The contribution is the r=3 count, the finite radix-16 parameter certificates and the resulting chain counts. There is no claim of optimality of the histograms (found by a parametric search), of a new hypergraph theorem, of EUF-CMA security or of comparison against stateful schemes. Hash collisions, preimages, message hashing, key authentication and aggregation are outside the combinatorial model. This is a research note with exact Python certificates, not Lean verification.

## Reproduce (Python 3, standard library, assertions enabled; about 3 seconds)

```python
from collections import Counter
from fractions import Fraction
from itertools import permutations, product
from math import comb, factorial, prod

H_EX = None  # existence type (filled below)
H_SU = None  # succinct encoder type
H_GL = (577,188,144,121,105,91,80,73,62,56,46,39,33,27,18,10)
M = 2**256
E = 9689
P = 2**E - 1

def count(h, r=3):
    n = sum(h)
    d = [1] + [0]*n
    smaller = 0
    for mult in h:
        for _ in range(mult):
            for j in reversed(range(smaller)):
                if d[j]:
                    d[j+1] += d[j]*(smaller-j)**r
        smaller += mult
    num = sum((-1)**j * v * factorial(n-j)**r for j, v in enumerate(d))
    return Fraction(num, factorial(n)**r)

def ways(h):
    return factorial(sum(h)) // prod(factorial(k) for k in h)

def unrank(h, rank):
    h = list(h); size = ways(h)
    if not 0 <= rank < size: raise ValueError('rank outside type class')
    word = []
    for left in range(sum(h), 0, -1):
        for j, c in enumerate(h):
            block = size*c//left
            if rank < block:
                word.append(j); h[j] -= 1; size = block; break
            rank -= block
    return tuple(word)

def encode(h, key, msg):
    if not 0 <= msg < M or len(key) != 4 or not all(0 <= x < P for x in key):
        raise ValueError('bad message or key')
    a, b, c, e = key
    return unrank(h, ((((a*msg + b)*msg + c)*msg + e) % P) % ways(h))

def small_checks():
    tested = 0
    for alphabet, nmax in ((3, 5), (4, 4)):
        for n in range(1, nmax+1):
            for h in product(range(n+1), repeat=alphabet):
                if sum(h) != n: continue
                x = tuple(v for v, m in enumerate(h) for _ in range(m))
                W = sorted(set(permutations(x)))
                assert [unrank(h, i) for i in range(len(W))] == W
                hits = sum(all(a <= max(b, c, d) for a, b, c, d in zip(x, y, z, w))
                           for y, z, w in product(W, repeat=3))
                assert count(h) == Fraction(hits, len(W)**3), h
                tested += 1
    return tested

def lucas_lehmer(p):
    m = 2**p - 1; s = 4
    for _ in range(p-2): s = (s*s - 2) % m
    return s == 0

def run():
    t = small_checks()
    assert all(E % i for i in range(2, 99)) and lucas_lehmer(E)
    p = count(H_EX); T = ways(H_EX)
    assert T >= M and 128*M**3*p < 81
    rows = [('exist', H_EX, None)]
    for name, h, risk in (('succinct', H_SU, 1), ('global', H_GL, 2**128)):
        T = ways(h); q = count(h)
        assert M < P and T < P
        assert risk * M * comb(M-1, 3) * q * (1 + Fraction(T, P))**4 < 1, name
        v = encode(h, (123, 456, 789, 1011), M-1)
        assert [Counter(v)[i] for i in range(16)] == list(h)
        rows.append((name, h, risk))
    for name, h, _ in rows:
        print(f'{name}: n={sum(h)} chains, verifier steps sum(i*h_i)={sum(i*x for i, x in enumerate(h))}, '
              f'log2|type|={ways(h).bit_length()-1}')
    print(f'PASS: {t} small types brute-forced; M{E} prime; three-use certificates hold.')

H_EX = (388,126,96,81,70,61,53,49,42,37,30,26,22,18,12,7)
H_SU = (515,167,128,107,94,80,71,65,55,49,40,35,29,24,16,9)
H_GL = (577,188,144,121,105,91,80,73,62,56,46,39,33,27,18,10)

if __name__ == '__main__':
    run()
```
