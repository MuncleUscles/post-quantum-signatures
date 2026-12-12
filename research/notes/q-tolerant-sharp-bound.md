# The q-tolerant trade-off is sharp: |F| ≤ C(n, ⌊n/2⌋) + q(F)/(⌊n/2⌋+1)

## Result

PR #19 asked whether every codeword beyond the Sperner bound costs at least n/2+1 comparable pairs, i.e. whether |F| ≤ C(n, n/2) + q(F)/(n/2+1) in integer division. This note answers yes, and shows that #19's two adjacent middle layers attain the bound, so the trade-off is sharp.

**Theorem.** Let n ≥ 0 and let F be any family of subsets of [n]. Write q(F) for the number of ordered pairs (A, B) ∈ F × F with A a proper subset of B (the function q of #19). Then

|F| ≤ C(n, ⌊n/2⌋) + q(F) / (⌊n/2⌋ + 1).

#19 already computed that the two-level family L_r ∪ L_{r+1}, r = ⌊n/2⌋, has size C(n, r) + C(n, r+1) and q = C(n, r+1) · (r+1). Substituting gives equality. Adding the first t sets of L_{r+1} to a full middle layer L_r likewise meets equality with t · (r+1) pairs.

The inequality is the first-order form of Kleitman's 1966 resolution of the Erdős–Katona conjecture on the minimum number of comparable pairs in a family of given size. Kleitman's Tihany note omitted the shifting calculations; we follow the write-up of Das, Gan and Sudakov (2014) and specialise it to the inequality, which is all #19 asked for. No characterisation of every extremal family is claimed.

## Notation

Write W = C(n, ⌊n/2⌋) and d = ⌊n/2⌋ + 1, and L_k for the k-subsets of [n]. Complement, A ↦ [n] \ A, preserves |F| and q(F). Let c(s) be the minimum of q over families of size s.

## Two adjacent middle layers

Let r = ⌊n/2⌋ and F ⊆ L_r ∪ L_{r+1}, and write F_k = F ∩ L_k and e = q(F). Only adjacent pairs occur. Each B ∈ F_{r+1} has r+1 subsets in L_r, so

e = (r+1) |F_{r+1}| − ∑_{A ∈ L_r \ F_r} |F_{r+1} ∩ {supersets of A in L_{r+1}}|.

Each missing A has at most n−r supersets of size r+1, hence e ≥ (r+1)|F_{r+1}| − (n−r)(W − |F_r|). The choice of r gives n−r ≤ r+1 = d, so

e ≥ d |F_{r+1}| − d (W − |F_r|) = d(|F| − W).

Thus |F| ≤ W + e/d, which is the theorem in this case (if |F| ≤ W the right-hand side of the displayed line may be negative, but e ≥ 0 still gives the claim).

## The general case

The two-level construction shows c(W+t) ≤ d t for 0 ≤ t ≤ C(n, r+1). We prove c(s) ≥ d (s−W)_+ by induction on s. For s ≤ W, Sperner's theorem gives c(s) = 0.

Now let s > W and let F be a family of size s with q(F) = c(s). Complement F if needed so that the farthest set from the middle lies on the large side: n/2 − min |C| ≤ max |A| − n/2. Let A ∈ F have maximum size and set m = |A| − n/2, so m ≥ 0.

If max |A| ≤ ⌈n/2⌉, the orientation forces min |C| ≥ ⌊n/2⌋, so F is contained in the two middle layers L_r ∪ L_{r+1} and the previous section applies.

Otherwise m ≥ 1. The shifting proposition below says every proper subset B ⊂ A with |B| ≥ n/2 − m + 1 is in F. There are ∑_{i=1}^{2m−1} C(|A|, i) such subsets, which is at least C(|A|, 1) = n/2 + m ≥ d. Those pairs all have upper end A, so they are not among the pairs in F \ {A}. Hence c(s) = q(F) ≥ c(s−1) + d ≥ d(s−1−W)_+ + d = d(s−W).

## Shifting proposition

Let F minimise q at size s > W, and let A ∈ F have maximum size |A| = n/2 + m with m ≥ 1. Then every B ⊂ A with |B| ≥ n/2 − m + 1 lies in F.

Suppose not. Let ℓ ≤ 2m−1 be minimal such that some maximum-size set has an ℓ-shadow member outside F. Let 𝒜 be the family of all A' ∈ F of size n/2+m whose ℓ-shadow is not contained in F, and let ℬ = ∂^ℓ 𝒜 \ F. Form the bipartite inclusion graph on 𝒜 ∪ ℬ.

**Matching case.** If there is a matching M : 𝒜 → ℬ, replace each A' ∈ 𝒜 by M(A') to obtain F̃ of the same size. New sets are subsets of the sets they replace, so the only pairs whose count can increase are the intermediate pairs between levels n/2+m and n/2+m−ℓ.

If ℓ > 1, minimality of ℓ puts every i-shadow of 𝒜 in F for 1 ≤ i ≤ ℓ−1. The intermediate pairs lost are at least |𝒜| ∑_{i=1}^{ℓ−1} C(n/2+m, i). The intermediate pairs gained involve only levels n/2+m−1 down to n/2+m−ℓ, at most |𝒜| ∑_{i=1}^{ℓ−1} C(n/2−m+ℓ, i). The hypothesis ℓ ≤ 2m−1 gives C(n/2−m+ℓ, i) < C(n/2+m, i) for each such i, so q drops, a contradiction.

If ℓ = 1 and some A' ∈ 𝒜 has a neighbour B ∈ F in L_{n/2+m−1}, the shift loses that pair and gains none. So we may take ℬ = ∂𝒜. If some C ∈ F, C ⊂ A' ∈ 𝒜, pick x ∈ C and match A' to A' \ {x} (which is not in F). The remaining 𝒜 \ {A'} still satisfies Hall's condition toward ∂𝒜 \ {A'\{x}}: each leftover top vertex has degree at least n/2+m−1 in the reduced graph, each bottom vertex has degree at most n/2−m+1, and n/2+m−1 ≥ n/2−m+1 because m ≥ 1. The shift loses C ⊂ A' and q drops. Thus no set of 𝒜 lies in a comparable pair in F. After the shift, no set of ∂𝒜 does either. But s > W, so Sperner gives some comparable pair C ⊂ D in F. Since m ≥ 1 we have |∂𝒜| > |𝒜|, and we may shift D into ∂𝒜, losing that pair and gaining none, again a contradiction.

**No matching.** The inclusion graph then satisfies the following lemma, with Δ_ℬ = C(n/2−m+ℓ, ℓ) < C(n/2+m, ℓ).

**Lemma.** In a bipartite graph on U ∪ V with minimum degree at least 1 on U and maximum degree Δ on V, if there is no matching from U into V, then there are nonempty U_1 ⊂ U and V_1 ⊂ V with a perfect matching U_1 → V_1 and e(U_1, V) + e(U \ U_1, V_1) ≤ |U_1| Δ.

*Proof of the lemma.* Hall's theorem gives a minimal U_0 ⊆ U with |N(U_0)| < |U_0|. The degree hypothesis forces |U_0| ≥ 2. For U_1 = U_0 \ {u}, u ∈ U_0 arbitrary, minimality gives |N(U_1)| = |U_1|, and Hall on subsets of U_1 gives a perfect matching onto V_1 := N(U_1). Then e(U_1, V) + e(U \ U_1, V_1) = e(U, V_1) ≤ |V_1| Δ = |U_1| Δ.

Shift the corresponding 𝒜_1 along that matching. As in the matching case, intermediate pairs strictly decrease when ℓ > 1. The new pairs at distance ℓ are exactly e(𝒜 \ 𝒜_1, ℬ_1), while the lost pairs between 𝒜_1 and ∂^ℓ 𝒜_1 ∩ F number |𝒜_1| C(n/2+m, ℓ) − e(𝒜_1, ℬ). The lemma and the strict binomial comparison give that more pairs are lost than gained, so q drops, a contradiction.

## What is not proved

This is a written note, not Lean. The argument uses Sperner's theorem and Hall's marriage theorem (both in the track's pinned Mathlib, and used in #19). It establishes the inequality, not the complete list of equality cases (Das–Gan–Sudakov, Theorem 1.2). The model is #19's two-position chain product (the Boolean lattice). Nothing is claimed about products of longer chains, about a security reduction, or about aggregation.

## Prior work

PR #19 posed the question, defined q, proved |F| ≤ W + 2 q(F), and computed q on the two-level family. Kleitman, *A conjecture of Erdős–Katona on commensurable pairs among subsets of an n-set*, Theory of Graphs (Proc. Colloq. Tihany, 1966), Akadémiai Kiadó, 1968, pp. 215–218, proved the minimum-pair theorem. Das, Gan and Sudakov, Combin. Probab. Comput. 24 (2015), arXiv:1302.5210, supplied the shifting calculations and the extremal characterisation; we use only the former. Sperner 1928; Hall 1935.

## Reproduce

Save the block as `check.py` and run `python3 check.py` (standard library, under a second). It checks two-level equality and the mid+t families for n = 1..12, and enumerates every family on n ≤ 4 (including all 2^{16} families for n = 4). It prints `PASS: two-level tightness and mid+t for n=1..12; exhaustive all families for n=1..4.`

```python
from math import comb
from itertools import combinations, chain
def q(F):
    return sum(1 for B in F for A in F if A < B)
def ok(n, F):
    mid, den = comb(n, n//2), n//2 + 1
    return len(F)*den <= mid*den + q(F)
def two_level(n, r):
    els = range(n)
    return [frozenset(A) for A in chain(combinations(els, r), combinations(els, r+1))]
def all_sets(n):
    return [frozenset(A) for r in range(n+1) for A in combinations(range(n), r)]
def main():
    for n in range(1, 13):
        r = n//2
        F = two_level(n, r)
        assert q(F) == comb(n, r+1)*(r+1)
        mid, den = comb(n, r), r+1
        assert len(F)*den == mid*den + q(F)
        assert ok(n, F)
        midF = [frozenset(A) for A in combinations(range(n), r)]
        nxt = [frozenset(A) for A in combinations(range(n), r+1)]
        for t in list(range(0, min(8, len(nxt)+1))) + ([len(nxt)] if len(nxt) > 8 else []):
            G = midF + nxt[:t]
            assert ok(n, G)
            assert q(G) == t*(r+1)
    for n in range(1, 5):
        U = all_sets(n)
        N = len(U)
        for mask in range(1 << N):
            F = [U[i] for i in range(N) if mask >> i & 1]
            assert ok(n, F)
    print('PASS: two-level tightness and mid+t for n=1..12; exhaustive all families for n=1..4.')
if __name__ == '__main__':
    main()
```
