# A fixed 559-chain encoder for two uses and all 256-bit messages

PR #53 gives a deterministic 567-coordinate radix-16 construction. We reuse its certified seven-coordinate encoder for the 83 field symbols. We replace two of its 81 finite polynomial evaluations with a six-coordinate encoding of the two highest coefficients. This gives $79\cdot7+6=559$ coordinates and a direct evaluator for every digest.

## Construction

Write a digest integer $m\in[0,2^{256})$ in base 83, least significant digit first. Regard its 41 digits as coefficients of $p_m(X)$ in the prime field $\mathbb F_{83}$, including leading zeroes. The integer inequalities $83^{40}<2^{256}<2\cdot83^{40}$ imply $\deg p_m\le40$ and $a=[X^{40}]p_m\in\{0,1\}$. Put $b=[X^{39}]p_m$, represented in $\{0,\ldots,82\}$. Distinct messages give distinct polynomials.

For each $i=0,\ldots,78$, emit the seven digits of the certified #53 row for $p_m(i)$. Take the first 83 triples in lexicographic order from the 169 triples in $\{1,\ldots,15\}^3$ of sum 24; call triple number $b$ (starting at zero) $T_b$. All entries are positive and distinct triples are incomparable. Finally emit $(T_b,0,0,0)$ if $a=0$, or $(0,0,0,T_b)$ if $a=1$, where each expression contains six digits.

## Two-use proof

Fix a target polynomial $p$ and two rivals $u,v$ distinct from $p$. The rivals may be identical, so this also includes the one-rival case. For each rival $w$, let $h_w\in\{0,1,2\}$ count the common leading prefix of the coefficient pairs $(a_p,b_p)$ and $(a_w,b_w)$, truncated at two. The nonzero polynomial $p-w$ has degree at most $40-h_w$. It can agree with the target on at most $40-h_w$ finite inputs.

If some finite evaluation separates the target field symbol from *both* rival symbols, the certified property of the #53 table supplies a digit where the target is strictly larger than both. Otherwise the two finite agreement sets cover all 79 points. The union bound implies $79\le80-h_u-h_v$, so $h_u+h_v\le1$.

If both rivals have the opposite leading bit, every positive digit of the target's active triple beats both rival zeroes. In the only other case one rival shares the target's bit and differs in its next coefficient, while the other rival has the opposite bit. The two triples in the shared group are different and have equal sums. The target strictly exceeds the same-group rival in some coordinate; there the opposite-group rival has zero. This proves strict separation in every case. In particular different messages have different encodings, and no codeword is below the coordinatewise maximum of one or two distinct other words.

More generally, for degree at most $D$, two distinct rivals and $2D+1-t$ finite evaluations, failure to separate at a finite point forces the sum of the two common leading-prefix lengths, each truncated at $t$, to be at most $t-1$. This follows by the same root bound for nonzero differences when $1\le t\le D$ and the field provides enough distinct finite points. The six-digit tag solves the residual problem at $D=40,t=2$ because the first coefficient is binary. Directly protecting two independent unrestricted field symbols would miss that saving.

## Verification and costs

Run the following standard-library Python 3 block at the repository root. It checks the SHA-256 of the credited table artifact, decodes its bit planes, checks every target against every unordered rival pair including repeated rivals, checks every admissible triple of coefficient tags, and implements the message encoder. The finite checks verify the tables. The degree argument handles the full message space.

```python
import hashlib
import itertools
import json
import re
from pathlib import Path

artifact = Path("research/artifacts/explicit-two-use-code.json").read_bytes()
assert hashlib.sha256(artifact).hexdigest() == "2a02aed50e43dfc7d09d6fc3275c74f9fc61bfcd156988cd4d64301ded07c34c"
source = json.loads(artifact)["source"]
packed = int(re.search(r"def packed : Nat := (0x[0-9a-fA-F]+)", source)[1], 16)
table = [
    tuple(sum(((packed >> (83*(4*j+k)+x)) & 1) << k for k in range(4))
          for j in range(7))
    for x in range(83)
]
triples = [v for v in itertools.product(range(1,16), repeat=3) if sum(v)==24]
assert len(triples) == 169
zeros = (0,0,0)
tags = [triples[b] + zeros if a == 0 else zeros + triples[b]
        for a in range(2) for b in range(83)]

def wins(x, y):
    return sum((u>v) << i for i,(u,v) in enumerate(zip(x,y)))

def prefix(x, y):
    if x//83 != y//83:
        return 0
    return 2 if x == y else 1

inner_tests = tag_tests = 0
for x, row in enumerate(table):
    masks = [wins(row, rhs) for y, rhs in enumerate(table) if x != y]
    for u,v in itertools.combinations_with_replacement(masks, 2):
        assert u & v
        inner_tests += 1
for x, row in enumerate(tags):
    masks = [wins(row, rhs) for rhs in tags]
    lengths = [prefix(x,y) for y in range(len(tags))]
    for y,z in itertools.combinations_with_replacement(range(len(tags)),2):
        if lengths[y]+lengths[z] <= 1:
            assert masks[y] & masks[z]
            tag_tests += 1
assert (inner_tests, tag_tests) == (282449,1708472)
assert 83**40 < 2**256 < 2*83**40

def encode(m):
    if not 0 <= m < 2**256:
        raise ValueError("256-bit digest required")
    digits = []
    for i in range(41):
        m, digit = divmod(m, 83)
        digits.append(digit)
    assert m == 0 and digits[40] <= 1
    out = []
    for point in range(79):
        value = 0
        for digit in reversed(digits):
            value = (value*point + digit) % 83
        out.extend(table[value])
    return tuple(out) + tags[83*digits[40]+digits[39]]

assert (min(map(sum,table)), max(map(sum,table))) == (21,42)
probes = [0,1,82,83,83**39,83**40-1,83**40,2**256-1]
images = [encode(m) for m in probes]
for i,target in enumerate(images):
    assert len(target)==559 and all(0<=v<16 for v in target)
    other = [v for j,v in enumerate(images) if j!=i]
    for left,right in itertools.combinations_with_replacement(other,2):
        assert wins(target,left) & wins(target,right)
print(inner_tests, tag_tests, len(images[0]))
```

With a 32-byte value per chain, the chain payload is 17,888 bytes, 256 bytes fewer than #53. From the #53 table's row-sum extrema of 21 and 42 and the fixed tag sum of 24, every output has digit sum between $79\cdot21+24=1683$ and $79\cdot42+24=3342$. Constant polynomials realizing the minimum and maximum row sums attain both endpoints. These counts exclude framing and authentication. The 477-chain nonconstructive bound in #49 remains smaller. This result gives a combinatorial two-use encoder. A signature-security reduction and block-aggregation performance remain separate questions.

## Lean check of the six-coordinate tag

The following self-contained lemma passed Lean 4.19 with `--trust=0`. It derives a witnessing digit from the two root budgets and the assumption that the finite evaluation agreements cover all 79 points. Its axiom report lists `propext` and `Quot.sound`. The polynomial root bounds are hypotheses of this lemma.

```lean
import Init

namespace PQ559

abbrev Digits := Fin 16 × Fin 16 × Fin 16
abbrev Layer := {v : Digits //
  0 < v.1.val ∧ 0 < v.2.1.val ∧ 0 < v.2.2.val ∧
  v.1.val + v.2.1.val + v.2.2.val = 24}
abbrev Word := Bool × Layer

def digit (p : Layer) (j : Fin 3) : Nat :=
  if j = 0 then p.val.1.val else if j = 1 then p.val.2.1.val else p.val.2.2.val

def tag (w : Word) (j : Bool × Fin 3) : Nat :=
  if w.1 = j.1 then digit w.2 j.2 else 0

def matching (x y : Word) : Nat :=
  if x.1 = y.1 then (if x.2 = y.2 then 2 else 1) else 0

private theorem positive (p : Layer) (j : Fin 3) : 0 < digit p j := by
  unfold digit
  split
  · exact p.property.1
  · split
    · exact p.property.2.1
    · exact p.property.2.2.1

private theorem layer_separates (p q : Layer) (ne : p ≠ q) :
    ∃ j : Fin 3, digit q j < digit p j := by
  by_cases hx : q.val.1.val < p.val.1.val
  · exact ⟨0, by simpa [digit] using hx⟩
  by_cases hy : q.val.2.1.val < p.val.2.1.val
  · exact ⟨1, by simpa [digit] using hy⟩
  by_cases hz : q.val.2.2.val < p.val.2.2.val
  · exact ⟨2, by simpa [digit] using hz⟩
  have wp := p.property.2.2.2
  have wq := q.property.2.2.2
  exact False.elim (ne (Subtype.ext (Prod.ext (Fin.ext (by omega))
    (Prod.ext (Fin.ext (by omega)) (Fin.ext (by omega))))))

private theorem shares_group (x y : Word) (h : x.1 = y.1) : 1 ≤ matching x y := by
  simp only [matching, if_pos h]
  split <;> decide

private theorem same_group_case (x y z : Word) (same : x.1 = y.1) (opp : x.1 ≠ z.1)
    (budget : matching x y ≤ 1) :
    ∃ j : Bool × Fin 3, tag y j < tag x j ∧ tag z j < tag x j := by
  have ne : x.2 ≠ y.2 := by
    intro he
    simp [matching, same, he] at budget
  obtain ⟨j, h⟩ := layer_separates x.2 y.2 ne
  exact ⟨(x.1, j), by simpa [tag, same.symm] using h,
    by simpa [tag, Ne.symm opp] using positive x.2 j⟩

/-- If two finite root sets cover 79 evaluation points and each difference
has root budget 40 including its matching leading coefficients, one of the
six flag-and-layer digits of the target exceeds the digits of both rivals. -/
theorem residual_separates (target left right : Word) (leftRoots rightRoots : Nat)
    (covered : 79 ≤ leftRoots + rightRoots)
    (leftBudget : leftRoots + matching target left ≤ 40)
    (rightBudget : rightRoots + matching target right ≤ 40) :
    ∃ j : Bool × Fin 3, tag left j < tag target j ∧ tag right j < tag target j := by
  have prefixBudget : matching target left + matching target right ≤ 1 := by omega
  by_cases l : target.1 = left.1
  · have r : target.1 ≠ right.1 := by
      intro hr
      have := shares_group target left l
      have := shares_group target right hr
      omega
    exact same_group_case target left right l r (by omega)
  by_cases r : target.1 = right.1
  · obtain ⟨j, hr, hl⟩ := same_group_case target right left r l (by omega)
    exact ⟨j, hl, hr⟩
  · exact ⟨(target.1, 0), by simpa [tag, Ne.symm l] using positive target.2 0,
      by simpa [tag, Ne.symm r] using positive target.2 0⟩

end PQ559

#print axioms PQ559.residual_separates
```

## Sources and attribution

- [Track PR #53](https://github.com/MuncleUscles/post-quantum-signatures/pull/53) supplies the fixed 83-symbol inner encoder, its certificate, and the 567-chain construction. [PR #49](https://github.com/MuncleUscles/post-quantum-signatures/pull/49) supplies the earlier existence comparison. [PR #23](https://github.com/MuncleUscles/post-quantum-signatures/pull/23) specifies the track's order and coalition model.
- [Reed and Solomon, Polynomial Codes Over Certain Finite Fields (1960)](https://doi.org/10.1137/0108018) and [Kautz and Singleton, Nonrandom Binary Superimposed Codes (1964)](https://doi.org/10.1109/TIT.1964.1053689) precede the polynomial evaluation and concatenation methods.
- [Vontobel and Ganesan, An Explicit Construction of Universally Decodable Matrices (2005)](https://arxiv.org/abs/cs/0508098) use multiplicities and ordered coefficient information in a broader coding setting. The change here is the six-coordinate positive-antichain tag for the binary leading coefficient and the particular two-rival condition left by 79 finite points.
