<!-- SPDX-License-Identifier: CC0-1.0 OR MIT OR Apache-2.0 -->
# The record's pattern counting cannot carry the whole-word DAG lower bound from 90 to 91

**Finding (diagnostic counterexample).** The live `lower-generality-1` record (90 compressions,
`OptimalOTS@8b140a99`, `LowerBoundGenerality1`) bounds the number of distinct reconstruction
patterns of every scheme in its hypothesis class, then runs a class-collision forgery. At 91 that
count would have to stay below `1.9628e34 = 0.9451 * 2^114` for the record's own calibration. We
exhibit an explicit whole-word DAG scheme in that hypothesis class with **exactly
20,625,158,803,828,454,824,056,411,691,626,076 = 0.993065 * 2^114** patterns:

- every `verifyCost` is at most 90;
- every disclosure has at most 42 hash origins (42 payload words);
- key generation is 131 compressions.

A simpler uniform design already has 0.980278 * 2^114. So no sharpening of the pattern count lets
the record's argument reach 91. With lossless constants the count would have to be pinned to
within 0.7% of the truth, while the best known upper bound is 18% above 2^114. The 91 milestone
(`ots-lower-generality1-91`) needs a new ingredient, unless a lossless attack is paired with a maximum
count pinned below 2^114 (§3). This note gives the construction, the exact
counts with a self-contained checker, the cases that counting still closes, and two candidate
ingredients.

## 1. The counting argument and its exact threshold at 91

Facts from the model (`Dag.lean`, `WholeWords.lean`):

- a word is 128 bits and a hash output is two words;
- hashing up to 4 words costs 1 compression, and the index query costs 1;
- `verifyCost i = 1 + reconstructCost (sets i)`;
- the payload is at most 5376 bits (42 words), and there are 2^115 valid indices out of 2^128;
- a hash origin is the first hash reached backwards through deterministic nodes. A payload has at
  most 42 origins (the record's `DisclosureBound 42`). Sources have no origin.

The record's proof (`DisclosurePatterns.lean`, `OrderedCounting.lean`, `Averaged*`):

1. With every cost ≤ 89, a reconstruction pattern (`hashPattern i`, the evaluated hash nodes
   without the root) has at most 87 nodes.
2. The largest node of `P \ Q` is a disclosed origin of `Q`, so Pascal's recursion gives
   `K ≤ C(129, 42)`.
3. The forgery searches `T = 2^122` nonces for a fresh message whose index has the signed index's
   pattern, and converts the disclosure (`Conversion.lean`). Cauchy-Schwarz and the freshness
   factors give success at least `(99/100)^2 (256/257) M/(64K + M)` with `M = 2^115`. This beats
   the allowance `B/2^127` with `B = 2^20 + 2^20 + 2^122 + 2*88 + 2`.

At claim 91 (every cost ≤ 90, so at most 88 non-root nodes per pattern), the same inequality
holds iff `K < 1.9628e34 = 0.9451 * 2^114`, while Pascal only gives `C(130,42) = 1.1948 * 2^114`
(the docs page says this estimate "fails at 91"; #388 formalized that arithmetic). More generally,
for any nonce budget the class-collision attack's success over allowance tends to `M/(2K)` times
the loss factors. Assigning indices to patterns evenly, `K > 2^114` defeats it outright
(`sum |C|^2 ≤ 3M − 2K < 2M`).

## 2. The construction

Hash nodes `h_1 < ... < h_130` and a root.

- **Inputs.** `h_m` hashes the concatenation of the **low halves** of `h_{m-o}` for `o` in its
  offset set (offsets reaching below `h_1` are dropped). The uniform design uses offsets
  `{3,4,5,6}` everywhere. The root hashes the low halves of `h_130, h_129, h_128, h_127`.
- **Nodes and costs.** Every hash input is at most 4 words, so every node costs 1. `h_1, h_2, h_3`
  have no hash inputs; each hashes one public constant word. Each consumer of `h_p` uses the same
  low-half selector node `l_p`. All nodes are `WholeWords` (constants, half selections,
  concatenations). There are no sources, so `no_hidden_source` holds vacuously.
- **Patterns as cuts.** Let `P` be a root-connected set of non-root hash nodes and
  `O(P) = (inputs of P and the root) \ P`. The cut `{l_p : p in O(P)}` has evaluated hash set
  exactly `P ∪ {root}`: walking back from the root, a node is reached iff its selector is not cut.
  So `reconstructCost = |P| + 1` and the payload is `|O(P)|` words, with origins exactly `O(P)`.
  Every `P` with `|P| ≤ 88` and `|O(P)| ≤ 42` is therefore a pattern of a scheme with every
  `verifyCost ≤ 90` and `DisclosureBound 42`. Assign the 2^115 indices to the patterns
  surjectively.
- **Exact counts** (decide nodes top-down; the frontier lives in a window of 8 positions):

| Design | Patterns K | K / 2^114 | exactly 88 evaluations |
|---|---:|---:|---:|
| uniform `{3,4,5,6}` | 20359586333849826352032663840674371 | 0.980278 | 0.534900 |
| non-uniform (below) | 20625158803828454824056411691626076 | 0.993065 | 0.557931 |

The non-uniform design keeps `{3,4,5,6}` except at these positions:

| position | offsets | position | offsets | position | offsets |
|---|---|---|---|---|---|
| 1 | {1,7} (a leaf) | 5 | {1,2,3,8} | 125 | {4,6,7,8} |
| 2 | {1,4} | 6 | {2,3,4,5} | 127 | {1,2,5,7} |
| 3 | {1,2,4,8} | 7 | {1,2,3,5} | 130 | {4,6,7,8} |
| 4 | {1,2,3} | 8 | {1,3,5,6} | | |

Patterns with exactly 88 evaluations are pairwise incomparable under inclusion.

Three independent implementations agree: a bitmask DP, the checker of §7, and a brute-force
enumerator (which validated the DP on 40 random banded DAGs). Both counts exceed `1.9628e34`.

## 3. What this rules out, and what it does not

- **Rules out:** any proof of 91 that, like the record, bounds the number of distinct hash patterns
  of every scheme with `DisclosureBound 42` and costs ≤ 90 and then applies the record's calibrated
  class-collision forgery. The bound such a proof needs at cost 90, `K < 0.9451 * 2^114`, is false: the scheme
  above is a counterexample.
- **Leaves a sliver under lossless constants.** With optimal nonce budget, an exact signing law
  and near-1 freshness, the attack needs `K < 2^114`. The best constructions found reach
  `0.9931 * 2^114`, and local search was still improving them. The best upper bound we know
  (§5) is `1.182 * 2^114`. A counting proof would have to establish the maximum within 0.7%.
- **Does not refute 91.** With constant leaves every node value is public. Even with secret
  leaves, one full-depth signature reveals every value. So these schemes are insecure for other
  reasons, and a proof may exploit that.

## 4. Cases that counting still closes

Split per scheme on the root's cost and on `s`, the number of hash origins of the root's input.

- **Root cost ≥ 2:** at most 87 non-root nodes, so `K ≤ C(129,42) = 0.8088 * 2^114` (the record's
  `card_le_choose 87 42`).
- **Root cost 1, `s = 0`:** `K = 1`.
- **Root cost 1, `s = 1`:** let `u` be the unique origin. Every pattern but the empty one contains
  `u`. Removing `u` keeps the witness property and leaves at most 87 nodes, so
  `K ≤ C(129,42) + 1`, for any node costs.

All three are below `0.9451 * 2^114`. The construction has `s = 4`. The open counting cases are
`s ∈ {2,3,4}`.

## 5. Why counting is nearly tight

Decide the frontier (pending hash inputs) in decreasing order. An evaluation removes the node and
adds its `k ≤ 4` new inputs; a disclosure removes it and uses one origin. If the designer may pick
`k` in every state, the number of decision paths `N(s, 88, 42)` bounds the number of patterns of
every DAG:

| s | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|
| `N(s,88,42) / 2^114` | 0.7999 | 1.0667 | 1.1540 | 1.1821 |

Allowing multi-block nodes (`k ≤ 4c` for cost `c`) gave the same values in a computation with the
frontier capped at 60. Capping the frontier at 8 still gives `1.174` at `s = 4`, so small frontiers
suffice.

Real DAGs nearly attain the relaxation through **shared inputs**. Exact hill-climbing optima over
explicit DAGs at small budgets `(A, B)`:

| (A, B), s, in-degree | best DAG / relaxation | best tree / relaxation |
|---|---:|---:|
| (8,4), 2, 2 | 0.927 | 0.350 |
| (10,5), 2, 3 | 0.973 | 0.247 |
| (12,6), 4, 4 | 0.984 | 0.091 |
| (12,6), 2, 4 | 0.894 | 0.172 |

At full scale the DAG's bottom (depth `A + B = 130`) is a free terminator. Choosing `k` from the
frontier size alone gives only 0.02 * 2^114.

## 6. What a proof of 91 could use instead

- **(a) Charge disclosed source words.** If an evaluated leaf must disclose its secret source (one
  payload word, not an origin), the uniform design drops to `1949845866161127189452282994779818
  = 0.0939 * 2^114`. But a single-leaf design re-optimized for this accounting still has exactly
  `12746520968789509203659773851374894 = 0.6137 * 2^114` (`count(..., leaf_word=True)` of §7),
  against the same 1.18 upper bound. Alone this lever is weak. That design is base `{3,4,5,6}`,
  root `{1,2,3,4}`, with overrides `{1:(3,5), 2:(1,2,3,7), 3:(1,3,5,7), 4:(1,5,7,8),
  5:(1,2,6,8), 6:(1,2,8), 7:(2,3,4), 8:(1,2,8), 10:(1,2,5,7), 11:(2,3,7,8), 12:(2,4,5,6),
  13:(4,5,6,7), 14:(1,3,4,5), 15:(2,3,4,5), 16:(1,5,6,8), 19:(2,3,5,7), 97:(3,5,6,7),
  122:(1,3,4,6), 125:(4,6,7,8), 127:(1,2,5,7), 130:(4,6,7,8)}`.
- **(b) A stronger forgery: knowledge closure.** After one signature the adversary knows every
  value computable from it (free deterministic work, at most 2^20 extra hash queries). Index `j`
  is servable when all its disclosed values are known.
  - Servability is a preorder that contains equal patterns and inclusion.
  - In trees it equals inclusion. In the near-extremal DAGs it is almost total: on the small
    optimal DAGs, a pattern serves about 80% of all patterns on average, and greedy servability
    antichains have 1-7 elements out of 1,870-18,171 patterns.
  - The open theorem: the servability width of every admissible DAG at cost 90 is below 2^113 (or
    its quadratic-form analogue).

## 7. Reproduce (pure Python 3, about 0.2 s)

```python
# SPDX-License-Identifier: CC0-1.0 OR MIT OR Apache-2.0
def count(n, offs_of, root_offs, A=88, B=42, leaf_word=False):
    S, R = 128, B + 2                      # packed slot (a, b) at bit S*(a*R + b)
    keep = sum(1 << (S * (a * R + b)) for a in range(A + 1) for b in range(B + 1)) * ((1 << S) - 1)
    m0 = sum(1 << (o - 1) for o in root_offs)
    states, done = {m0: 1}, 0              # bit j of a mask: h_{m-j} is pending
    for m in range(n, 0, -1):
        ins = sum(1 << o for o in offs_of(m) if m - o >= 1)
        new = {}
        for mask, t in states.items():
            if mask & 1:                   # h_m pending: evaluate (a+1) or disclose (b+1)
                rest = mask & ~1
                e = (t << (S * R + (S if leaf_word and not ins else 0))) & keep
                d = (t << S) & keep
                for nm, v in (((rest | ins) >> 1, e), (rest >> 1, d)):
                    if v:
                        if nm: new[nm] = new.get(nm, 0) + v
                        else: done += v
            else:
                new[mask >> 1] = new.get(mask >> 1, 0) + t
        states = new
    assert not states
    total = 0
    while done:
        total, done = total + (done & ((1 << S) - 1)), done >> S
    return total

assert count(130, lambda m: (3, 4, 5, 6), (1, 2, 3, 4)) == 20359586333849826352032663840674371
over = {1: (1, 7), 2: (1, 4), 3: (1, 2, 4, 8), 4: (1, 2, 3), 5: (1, 2, 3, 8), 6: (2, 3, 4, 5),
        7: (1, 2, 3, 5), 8: (1, 3, 5, 6), 125: (4, 6, 7, 8), 127: (1, 2, 5, 7), 130: (4, 6, 7, 8)}
assert count(130, lambda m: over.get(m, (3, 4, 5, 6)), (1, 2, 3, 4)) == 20625158803828454824056411691626076
```

## References

- `ots.golf-submissions` record `lower-generality-1` = 90 (TomWambsgans, PRs 1, 12),
  `formal/Submissions/LowerGenerality1`.
- `ots.golf-dev@8b140a99` (`Model`, `Dag`, `WholeWords`, `docs/lower-generality-1.md`).
- This track: #388 (record envelope at 91 with Pascal's count; not accepted) and #420
  (dominance antichains at 90; open).
