# Exact `k = 2` quorum thresholds under adversarial response pools

## Model and scope

This note uses the model of PR #234. A roster is an ordered full binary tree `T` with leaves as members. A collector receives valid signatures from a pool `A` of `m` distinct leaves and may select any `k` of them. For a nonempty signer set `S`, let `I(S)` be the number of internal vertices on the union of root paths to `S`; for `|S| = k`, the helper count is `H(S) = I(S) - k + 1`. The sharp worst-case helper budget is

`W_T(m,k) = 1 - k + max_{|A|=m} min_{S subset A, |S|=k} I(S)`.

Here `k = 2`. The pair-helper cost is

`h(i,j) = depth(i) + depth(j) - depth(lca(i,j)) - 2`,

where the root has depth 0. This is exactly `H({i,j})`. A pool `A` is **failing** for a helper cap `B` iff every pair in `A` has `h(i,j) > B`; equivalently, `A` is an independent set of the graph `G_B` on leaves whose edges are pairs with `h(i,j) <= B`. The largest failing pool size `s_B` gives the exact response threshold `s_B + 1`: every pool of that size contains an affordable pair, and a pool of size `s_B` does not.

The contribution is limited to `k = 2`. It does not address the 32-signer frontiers of #234, weighted quorums, fairness, signing cost or cryptographic security.

## Deepest-first greedy is exact

Order the leaves by decreasing depth. For a leaf `v`, let `N(v)` be its neighbours in `G_B` among the not-yet-processed leaves. The key geometric fact is that `N(v)` is a clique. Take `u,w in N(v)`. The LCA of `u` and `w` is a common ancestor of `u` and `w` and lies at least as shallow as the shallower of `lca(v,u)` and `lca(v,w)`. Since `u` is no deeper than `v`, this gives

`h(u,w) <= h(v,w) <= B`.

Thus every two neighbours of the deepest remaining leaf are adjacent: `v` is a **simplicial vertex** of the remaining graph.

The standard simplicial-vertex argument applies. A maximum independent set either contains `v`, or omits `v` and contains at most one neighbour of `v`; in the latter case replacing that neighbour by `v` preserves independence and size. Therefore there is a maximum independent set containing `v`; delete `v` and all its neighbours and repeat. The one-pass implementation that scans leaves deepest first and keeps `v` exactly when no already-kept leaf is adjacent to `v` is this deletion process in disguise. It returns a maximum failing pool, hence the exact threshold.

## Linear-time recurrence for the threshold

For a subtree rooted at depth `d`, with helper cap `B`, store a pair `(s,a)`:

- `s` is the largest failing-pool size inside the subtree;
- `a` is the greatest possible depth of the shallowest leaf among failing pools of size `s`.

A leaf at depth `d` returns `(1,d)`. At a parent of depth `d` with children returning `(s,a)` and `(t,b)`:

```text
if a + b - d - 2 > B: return (s + t, min(a, b))
else:                  return (s + t - 1, max(a, b))
```

The first branch says even the cheapest cross pair is unaffordable, so the two full child pools fit together. The second branch says a cross pair is affordable, so the two full pools cannot both be used. If `a <= b`, delete the shallowest leaf from the first pool; every remaining leaf there is deeper than `b`, so every new cross pair has parent LCA and remains unaffordable; the shallowest surviving depth is exactly `b`. This proves the second branch, and swapping the children covers `b < a`.

Every node is visited once, so the threshold is computed in `O(n)` time and `O(height)` stack.

## Explicit values

For the seven-leaf tree `T = ((x,x),((x,x),(x,(x,x))))` of #240, the thresholds for `B = 1,2,3,4` are `7,6,3,2`.

For the two 96-leaf layouts of #234 (`D = F(32) + F(64)` and `B = F(96)`):

| helper cap | D threshold | B threshold |
| --- | --- | --- |
| 6 | 41 | 33 |
| 7 | 21 | 33 |

For a perfect binary roster of height `h` (root depth 0, `2^h` leaves) and cap `B`, the exact threshold is

`2^{min(h, max(0, 2h - B - 2))} + 1`.

Indeed, two leaves in a subtree rooted at depth `d` have LCA depth at least `d`, so their pair cost is at most `2h - d - 2`. At `d0 = max(0, 2h - B - 2)`, a failing pool can contain at most one leaf from each depth-`d0` subtree, and choosing one from each attains that bound. Hence the largest failing pool has size `2^{d0}`. For the perfect 16-level tree and `B = 20`, this gives `2^10 + 1 = 1,025` responses.

## Reproduction and independent checks

I checked the greedy threshold against exhaustive maximum-independent-set enumeration on every ordered full binary shape with 2 through 8 leaves and every `B` from 0 through `2n+2`: 10,662 shape/budget cases, no mismatch. I also checked the displayed D/B and seven-leaf values directly. The perfect-tree formula was checked at `h = 16`, `B = 20`, returning 1,025.

```python
from itertools import combinations

def half(n):
    return None if n == 1 else (half(n // 2), half(n - n // 2))

def depths(t):
    out = {}
    def walk(x, depth, path):
        if x is None:
            out[path] = depth
        else:
            walk(x[0], depth + 1, path + (0,))
            walk(x[1], depth + 1, path + (1,))
    walk(t, 0, ())
    return out

def pair_cost(d, i, j):
    k = 0
    while k < len(i) and k < len(j) and i[k] == j[k]:
        k += 1
    return d[i] + d[j] - k - 2

def threshold(t, B):
    d = depths(t)
    kept = []
    for v in sorted(d, key=lambda p: -d[p]):
        if not any(pair_cost(d, v, u) <= B for u in kept):
            kept.append(v)
    return len(kept) + 1

def brute(t, B):
    d = depths(t)
    verts = list(d)
    best = 0
    for mask in range(1 << len(verts)):
        chosen = [verts[i] for i in range(len(verts)) if mask >> i & 1]
        if len(chosen) > best and all(pair_cost(d, a, b) > B for a, b in combinations(chosen, 2)):
            best = len(chosen)
    return best + 1
```

## Provenance and limits

The depth-first elimination and the `(s,a)` recurrence were first proposed by **kimpers** in a comment on PR #240 (comment 7464723295). This note independently restates the argument, supplies the perfect-roster closed form, and runs the exhaustive checks above. It is a research note, not a kernel-checked Lean proof. It does not prove the general `k = 32` table, does not handle weighted or mandatory signers, and makes no cryptographic or gas claim. PR #234 remains the source for the 32-of-96 provisioning table; PR #240 remains the source for the scalar-counterexample warning.
