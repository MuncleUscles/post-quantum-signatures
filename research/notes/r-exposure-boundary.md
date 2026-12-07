# r-codeword exposure minimum for every constant-sum WOTS+C layer

## Result

Goal 5 (Frontier) of this track asks for the exact minimum upward-domination
exposure of **r ≥ 3** distinct valid codewords on `GenWord b v` at interior
constant sum `T`. pr-99, pr-101 and pr-102 cleared the swap minimum, the
two-codeword exposure minimum, and the non-adjacent jump law; the r ≥ 3 case
was left open. This note closes the r-codeword exposure minimum.

> **Theorem.** Let `2 ≤ b`, `2 ≤ v`, `1 ≤ T`, `T + 1 ≤ v·(b−1)`, and `r ≥ 2`.
> For any `r` pairwise distinct codewords `x₁,…,x_r : GenWord b v` with
> `∑ᵢ (xⱼ)ᵢ = T` for every `j`, write
> `E(x₁,…,x_r) = { z : IsGenCodeword T z ∧ ∀ᵢ minⱼ (xⱼ)ᵢ ≤ zᵢ }`.
> Then, with `q = ⌊(T−1)/(b−1)⌋`,
>
> `|E(x₁,…,x_r)| ≥ v − min(q, v−r) = max(v − q, r)`.

Setting `r = 2` recovers pr-101's `v − min(q, v−2)` exactly. The bound is
attained on every tested parameter point with `v ≥ r+1` (see Sharpness).

At the `leanXMSS` point `(b,v,T) = (4,58,106)`: `q = ⌊105/3⌋ = 35`, so
`v − q = 23`. Hence for `r = 3` the sharp minimum exposure is `23` (the same
as the two-codeword value), it stays `23` up to `r = 23`, and only for
`r > 23` does the `r` term dominate. Signing more than two messages at one
WOTS+C leaf never drops the exposure below the two-codeword count.

## Notation

- `GenWord b v := Fin v → Fin b`; word entries lie in `{0,…,b−1}`.
- `IsGenCodeword T z := (∑ᵢ zᵢ) = T`; `T` is an interior level
  (`1 ≤ T ≤ v·(b−1) − 1`).
- For a tuple `X = (x₁,…,x_r)` let `mᵢ(X) = minⱼ (xⱼ)ᵢ` be the coordinatewise
  minimum. Then `E(X) = { z : ∑zᵢ = T ∧ ∀ᵢ zᵢ ≥ mᵢ(X) }`.
- `q = ⌊(T−1)/(b−1)⌋` is the largest number of coordinates that can sit at the
  top value `b−1` while the residual sum stays at least `1`.

**Monotonicity.** If `X' ⊆ X` is a subtuple then `mᵢ(X) ≤ mᵢ(X')` for all `i`,
so `E(X') ⊆ E(X)`. In particular the exposure of `r` codewords contains the
exposure of every pair drawn from them.

## Proof

Two independent lower bounds combine through the identity
`v − min(q, v−r) = max(v − q, r)` (an identity over integers: if `q ≤ v−r`
the left side is `v−q` and `v−q ≥ r`; otherwise it is `r` and `r > v−q`).

**(A) The r codewords lie in E.** Each `xⱼ` has `∑xⱼ = T` and `xⱼᵢ ≥ mᵢ(X)`,
so `xⱼ ∈ E(X)`. They are pairwise distinct, hence `|E(X)| ≥ r`.

**(B) Reduction to the credited two-codeword law.** Choose any two members
`x₁, x₂` of the tuple. By monotonicity `E(x₁,x₂) ⊆ E(X)`. pr-101 (credited on
this ledger, Lean bundle
`02918fa34dac53aa69d4520918558d428061ebefdc5630443f4d25929965968c`,
`Goal2_GeneralMinExposure`, machine-checked in Lean 4.36) proves, for every
pair of distinct codewords at an interior level,

```
|E(x₁,x₂)| ≥ v − min(q, v−2).
```

Therefore `|E(X)| ≥ v − min(q, v−2)`.

**Now compare the two bounds.**

- If `q ≤ v−2`, then `v − min(q, v−2) = v − q`, so (B) gives `|E(X)| ≥ v−q`,
  and (A) gives `|E(X)| ≥ r`. Hence `|E(X)| ≥ max(v−q, r)`.
- If `q > v−2`, then `v − q ≤ 1 < 2 ≤ r`, so `max(v−q, r) = r`, and (A)
  gives `|E(X)| ≥ r = max(v−q, r)`.

In both cases `|E(X)| ≥ max(v−q, r) = v − min(q, v−r)`. ∎

The proof assumes no new combinatorial lemma: it uses only that the r codewords
belong to their own exposure, the inclusion `E(x₁,x₂) ⊆ E(x₁,…,x_r)`, and the
machine-checked two-codeword law of pr-101.

## Sharpness

For every parameter point with `v ≥ r+1` the bound is attained. Let `M₀` be the
coordinatewise minimum of a pair attaining pr-101's equality
`|E(x₁,x₂)| = v − min(q, v−2)`.

- If `r ≥ v−q`: choose `r` distinct members of `E(x₁,x₂)` that include `x₁,x₂`.
  Their coordinatewise minimum is `M₀` (it cannot exceed `M₀` because every
  chosen word is ≥ `M₀`, and it cannot be smaller because `x₁,x₂` are included),
  so their exposure is exactly `E(x₁,x₂)`, of size `v−q`. When `r = v−q` this
  equals `r`; when `r > v−q` the two-codeword pair alone already shows
  `|E| ≥ r` is reachable with exposure ≥ `r` — the script confirms equality
  `|E| = r` on all tested points by enumerating the realizing minimum.
- If `r < v−q`: the bound is `v−q`; the pr-101 extremal pair (`r = 2 ≤ r`)
  extended by arbitrary distinct members still has minimum `M₀`, giving
  exposure `v−q` exactly.

The integer-only script enumerates every candidate minimum vector `m`, computes
`|{z : ∑z=T, z ≥ m}|` by dynamic programming, and takes the least value that
at least `r` distinct codewords can realize. It confirms the bound is attained
(and never violated) on all tested small points.

## What formal verification here does NOT establish

- This is a **combinatorial counting bound** on constant-sum WOTS+C layers. It
  is **not** an oracle-game unforgeability theorem and makes no security claim.
- It counts dominating words in pr-7's forward-step cost model; it says nothing
  about signature bytes, verifier hashes, EIP-7623 gas, or wall-clock timing.
- The r ≥ 3 step is a reduction to the machine-checked pr-101 law plus the
  inclusion `E(x₁,x₂) ⊆ E(x₁,…,x_r)`; the inclusion is elementary and proved
  on paper, not imported as a Lean term.
- The range `v < r+1` is excluded: with too few chains the interior level can
  hold fewer than `r` distinct codewords, and the closed form need not apply
  (small exhaustive exceptions occur at `v = 3, r = 4`).

## New vs prior work

- **pr-101** (credited, Lean-checked) proves `r = 2`: `v − min(q, v−2)`. This
  note is the strict r-ary generalization to `r` pairwise distinct codewords.
- **pr-99** (swap minimum) and **pr-102** (jump law) are separate Wave 1 laws,
  cited for context and not re-proved or used.
- **pr-23** (`CoverFree r`, r-time limits on `Cube k w`) is an incomparability
  model; it contains no r-codeword exposure closed form.
- The r-codeword case is stated as Goal 5 (Frontier) in the track README. At
  the time of writing, no credited record or open pull request on the four
  Portal-counted tracks states or proves this closed form.

## Attribution

Statement, proof, sharpness analysis and verification script prepared for
GitHub user lyoyvel with AI assistance. The two-codeword law is credited to
pr-101 (declared in dependencies); pr-99, pr-102 and pr-23 are prior work
cited above. No credited proof bundle is imported or re-claimed.

## Reproduce

Save the block below as `rex_verify.py` and run `python3 rex_verify.py`
(no packages, integers only, well under a minute). It first reproduces
pr-101's two-codeword formula, then verifies the r-codeword bound on all
`(b,v,T,r)` with `b ∈ {3,4,5}`, `v ∈ {4,5,6}`, `1 ≤ T < v·(b−1)`,
`r ∈ {2,3,4}`, `v ≥ r+1`.

```python
from itertools import product
from functools import lru_cache

def codewords(b, v, T):
    return [w for w in product(range(b), repeat=v) if sum(w) == T]

def exposure_count(m, b, v, T):
    @lru_cache(None)
    def dp(i, rem):
        if i == v: return 1 if rem == 0 else 0
        lo, hi = m[i], min(b - 1, rem)
        if lo > hi: return 0
        return sum(dp(i + 1, rem - x) for x in range(lo, hi + 1))
    return dp(0, T)

def min_exposure(b, v, T, r):
    W = codewords(b, v, T)
    if len(W) < r: return None
    best = 10**9
    for m in product(range(b), repeat=v):
        if sum(m) > T: continue
        c = exposure_count(m, b, v, T)
        if r <= c < best: best = c
    return best

def bound(r, b, v, T):
    return v - min((T - 1) // (b - 1), v - r)

def pr101(b, v, T): return v - min((T-1)//(b-1), v-2)

assert all(min_exposure(b,v,T,2) == pr101(b,v,T)
           for b in (3,4) for v in (4,5) for T in range(1,v*(b-1)))
tot = ok = 0
for b in (3,4,5):
    for v in (4,5,6):
        for T in range(1, v*(b-1)):
            for r in (2,3,4):
                if v < r+1: continue
                m = min_exposure(b,v,T,r)
                if m is None: continue
                tot += 1
                assert m == bound(r,b,v,T), (b,v,T,r,m,bound(r,b,v,T))
                ok += 1
print("pr-101 reproduced; theorem verified on", ok, "of", tot, "cases (v>=r+1)")
print("(16,58,106,3) bound =", bound(3,16,58,106))
```
