# Exact fee coverage for laminar signature aggregates with a merge-work budget

The [pinned EIP-8288 draft](https://github.com/Marchhill/EIPs/blob/87000095e49d539ea818daadcfaacc42fdb8df6e/EIPS/eip-8288.md#L197-L205) lets builders reuse verified aggregates and requires the resulting proof to cover exactly the dependencies of the frames whose proofs were stripped. [PR #107](https://github.com/MuncleUscles/post-quantum-signatures/pull/107) studies fee coverage when the builder can select a fixed number of partial aggregates. Its greedy rule is optimal for laminar candidates under that limit. Here each input has its own work cost, and each binary merge charges a constant. The resulting selection problem still admits an exact algorithm, but fee-gain and fee-density greedy can both lose on the same small instance.

## Model and reduction

Let each candidate cover a nonempty set S of eligible claims, with fixed nonnegative additive fee weights, and incur nonnegative integer preparation work c(S). Duplicates may be reduced to the cheapest representation of their set. The effective sets form a laminar family. Every pair is nested or disjoint. Work for a nonempty selection of m candidates is the sum of preparation costs plus (m−1)κ, where κ ≥ 0 is the integer cost of one binary merge. The empty selection costs zero. The work budget is B ≥ 0. The cost assumption is a local planning model with supplied integer inputs.

If both S and a proper subset of S are selected, removing the subset leaves the union unchanged and cannot increase cost. Hence some optimum is an antichain in the inclusion forest. Its gains add because incomparable laminar sets are disjoint. For every nonempty antichain, the work constraint is equivalent to a knapsack budget B+κ with item costs c(S)+κ. The empty antichain is feasible in both models.

Number the N forest nodes in preorder. Let next(i) be the first position after node i's entire subtree, c_i the shifted cost, and w_i the sum of claim fees in its set. Let F(i,b) be the maximum gain from an antichain in the preorder suffix beginning at i with at most b work units. The terminal row F(N,b) is zero with zero-based indexing. The recurrence is

```text
F(i,b) = max(
    F(i+1,b),
    w_i + F(next(i), b-c_i)   if c_i <= b
)
```

Skipping i leaves the remaining suffix. Taking i excludes precisely its descendants among later candidates. Its ancestors precede i, and every candidate after its subtree is disjoint from it. Induction on the suffix therefore gives the optimum F(0,B+κ). This is budgeted non-overlapping interval selection on the preorder intervals. Given the forest, it uses O(N·(B+κ+1)) time and table cells, with no child-by-child budget convolution. Keeping the take/skip decisions recovers an attaining portfolio.

## Exact counterexample to both greedy rules

Use B=9 and κ=1. Three mutually disjoint aggregates have preparation costs 5, 4, 4 and fees 12, 9, 9. Fee-gain greedy selects the first aggregate. Fee divided by preparation cost also selects the first, since 12/5 exceeds 9/4. The ordering is the same under shifted costs, since 12/6 exceeds 9/5. Adding either remaining aggregate would cost 10 work units, so both rules stop at 12. Selecting the two smaller aggregates costs exactly 9 and pays 18. No other feasible selection pays more.

## Independent check

The checker compares the recurrence with direct subset enumeration over original, unshifted work and union fees. The latter allows nested selections and recomputes union fees, so it does not assume the antichain reduction.

```python
from random import Random

def frontier(sets, costs, fees, budget, merge):
    sets = [frozenset(s) for s in sets]
    children = [[] for _ in sets]
    roots = []
    for i, current in enumerate(sets):
        supersets = [j for j, other in enumerate(sets) if current < other]
        if supersets:
            children[min(supersets, key=lambda j: len(sets[j]))].append(i)
        else:
            roots.append(i)
    order, after = [], []
    def visit(i):
        position = len(order)
        order.append(i)
        after.append(0)
        for child in children[i]:
            visit(child)
        after[position] = len(order)

    for root in roots:
        visit(root)
    width = budget + merge + 1
    best = [[0] * width for _ in range(len(order) + 1)]
    for pos in reversed(range(len(order))):
        i = order[pos]
        cost = costs[i] + merge
        gain = sum(fees[x] for x in sets[i])
        for remaining in range(width):
            best[pos][remaining] = best[pos + 1][remaining]
            if remaining >= cost:
                best[pos][remaining] = max(
                    best[pos][remaining],
                    gain + best[after[pos]][remaining - cost],
                )
    return best[0][-1]

def exhaustive(sets, costs, fees, budget, merge):
    largest = 0
    for mask in range(1 << len(sets)):
        chosen = [i for i in range(len(sets)) if (mask >> i) & 1]
        work = sum(costs[i] for i in chosen) + max(0, len(chosen) - 1) * merge
        if work <= budget:
            union = set().union(*(sets[i] for i in chosen))
            largest = max(largest, sum(fees[x] for x in union))
    return largest

example = ([{0}, {1}, {2}], [5, 4, 4], [12, 9, 9], 9, 1)
assert frontier(*example) == exhaustive(*example) == 18
rng = Random(8288)
family = [{0, 1, 2, 3}, {0, 1}, {0}, {1}, {2}, {4, 5}, {5}]
for _ in range(64):
    sets = [s for s in family if rng.randrange(4)]
    costs = [rng.randrange(10) for _ in sets]
    fees = [rng.randrange(20) for _ in range(6)]
    for budget in range(20):
        for merge in range(4):
            args = (sets, costs, fees, budget, merge)
            assert frontier(*args) == exhaustive(*args), args
print("5,120 enumerated cases and the 18-versus-12 fixture passed")
```

## Scope

The dynamic programming technique is standard knapsack and interval scheduling. [Pferschy and Schauer](https://jgaa.info/index.php/jgaa/article/download/paper186/2785/2592) give broader algorithms for knapsack with conflicts. The specific result here is the reduction of fee coverage with binary merge overhead to a budgeted laminar antichain, and the reproducible planning fixture. This model assumes independent fees, known eligibility, prevalidated candidates and a constant merge cost. Actual proving costs, arbitrary intersecting aggregates, nonce or transaction constraints, exact EIP-8288 proof construction and on-chain gas are outside its scope.
