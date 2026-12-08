# Exact comparable-pair budgets for every three-row grid

A codebook in a product of two chains of lengths 3 and $h$ is a subset of $\{0,1,2\}\times\{0,\ldots,h-1\}$. Count unordered pairs of distinct codewords that are comparable in the coordinatewise order, including pairs sharing one coordinate. The following formula gives the least achievable count at **every** size $0\le m\le3h$ for every $h\ge1$. It also specifies the optimal codewords by three intervals.

## Formula

Put $d=m-h$, $T(k)=\binom{\max(0,k)+1}{2}$ and $U(k)=T(\lfloor k/2\rfloor)+T(\lceil k/2\rceil)$. Set
$$
 b=\min\!\left(h,\max\!\left(0,\left\lceil\frac d2\right\rceil,
  \left\lfloor\frac m3\right\rfloor,
  \left\lceil\frac{3m-2h-2}{5}\right\rceil\right)\right),\qquad
 a=\left\lfloor\frac{m-b}{2}\right\rfloor,\quad c=m-b-a.
$$
The minimum number of comparable pairs is
$$
 \boxed{\binom a2+\binom b2+\binom c2+T(d-b)+U(d)}.
$$
In row 0 take the rightmost $a$ columns. In row 2 take the leftmost $c$ columns. In row 1 take $b$ consecutive columns beginning at $l=\lfloor(h-b+c-a)/2\rfloor$. The cost and interval endpoints require a constant number of integer operations. The row sizes and starts give constant-operation ranking and unranking by concatenating the three intervals.

## Proof

**Compress the outer rows.** First hold the three row sizes $a,b,c$ fixed. Sliding a selected row-0 cell to an empty column on its right cannot add a pair with a later row. Similarly, sliding a row-2 cell left cannot add a pair with an earlier row. Neither operation changes the within-row count. Thus an optimum with these row sizes uses a right suffix in row 0 and a left prefix in row 2. They have $T(a+c-h)$ comparable pairs with each other. In their overlap of length $k=\max(0,a+c-h)$ the count is $1+\cdots+k$.

**Locate the middle interval.** With the outer rows compressed, selecting middle column $j$ contributes
$$
 k(j)=[j-h+a+1]_+ + [c-j]_+,\qquad [x]_+=\max(x,0),
$$
to the cross-row count. The two summands count outer-row columns weakly to the left and weakly to the right respectively. The middle row also contributes its fixed $\binom b2$ pairs.

Extend this *weight function* to every integer. The sum of its $b$ cheapest values there bounds the middle-row cost from below. At fixed $s=a+c$, translating by $j=c+x$ gives $k(c+x)=[x+s-h+1]_++[-x]_+$, independent of the outer split. The full-line weight is symmetric about $(h-a-1+c)/2$ and nondecreasing with distance from that point, by its two positive-part summands. A cheapest choice is therefore the length-$b$ interval beginning at $l=\lfloor(h-b+c-a)/2\rfloor$.

Balance the outer counts by taking $a=\lfloor s/2\rfloor$ and $c=\lceil s/2\rceil$. This minimizes their within-row count $B_2(s)=\binom a2+\binom c2$. Since $0\le c-a\le1$ and $b\le h$, the displayed $l$ lies in $[0,h-b]$. The full-line lower bound is attained inside the finite grid. This proves that the three specified intervals minimize the cost at any fixed feasible middle count $b$.

**Sum their cross-row costs.** Put $A=l+b-h+a$ and $B=c-l$. Summing the two positive parts of $k$ over the middle interval costs $T(A)-T(A-b)+T(B)-T(B-b)$. Here $A+B=d$ and $A-B\in\{0,-1\}$. Adding all the pairs gives the objective
$$
 F(b)=B_2(m-b)+\binom b2+T(d-b)+U(d)-U(d-2b).
$$

**Choose the middle count.** The feasible integers run from $\max(0,m-2h)$ to $\min(h,m)$. Write $b_0=\max(0,\lceil d/2\rceil)$. This lies inside the feasible interval since $m\le3h$. If $d\ge0$ and $0\le b\le b_0$, the triangular sums give $U(d)-U(d-2b)=b(d-b+1)$, including the endpoint $d-2b=-1$. Substitution gives $F(b)=B_2(m-b)+T(d)$, which decreases weakly as $b$ increases. Hence some optimum has $b\ge b_0$. Here $U(d-2b)=0$. Between feasible neighbors,
$$
 F(b+1)-F(b)=b-\left\lfloor\frac{m-b-1}{2}\right\rfloor-[d-b]_+.
$$
The difference is nonnegative exactly when both $b$ and $2b-d$ are at least $\lfloor(m-b-1)/2\rfloor$. These inequalities are equivalent to $b\ge\lfloor m/3\rfloor$ and $5b\ge3m-2h-2$. Taking the first such $b$ in the feasible interval, or its right endpoint if none exists, gives the displayed formula. All three lower thresholds are at most $m$, so the single upper cap $h$ suffices.

## Track examples and inverse capacity

The table shows middle sizes in the gap between the sparse and dense exact regimes in PRs 62 and 64. The final column is the earlier general displacement lower bound.

| Grid | Codewords | Row sizes | Middle start | Exact minimum | PR 62 bound |
|---|---:|---|---:|---:|---:|
| 3 × 256 | 400 | 131, 138, 131 | 59 | 31,760 | 31,723 |
| 3 × 256 | 480 | 147, 186, 147 | 35 | 52,064 | 50,816 |
| 3 × 256 | 512 | 153, 205, 154 | 26 | 62,157 | 59,947 |
| 3 × 256 | 600 | 172, 256, 172 | 0 | 95,724 | 93,372 |

Removing a cell never adds comparable pairs, so the exact minimum is nondecreasing in $m$. Binary search determines the largest codebook for an integer pair budget in $O(\log(h+1))$ formula evaluations. On $3\times256$ the capacity at a budget of 60,000 is **505** codewords. The exact counts at 505 and 506 are 59,853 and 60,179.

## Antecedents and scope

The track's comparable-pair surrogate comes from PR 19. PR 52 counts pairs between adjacent layers in unequal products. PR 62 gives sparse exact ranges, every size for two rows, and the general lower bound used in the table. PR 64 covers dense sizes in general rectangles by examining omitted cells. Here the two outer rows can be compressed simultaneously and a single free middle row remains. This proves optimality over arbitrary codebooks of every size for the entire three-row case. The result concerns the track's combinatorial surrogate. Security and larger widths require separate arguments. [PR 19](https://github.com/MuncleUscles/post-quantum-signatures/pull/19) · [PR 52](https://github.com/MuncleUscles/post-quantum-signatures/pull/52) · [PR 62](https://github.com/MuncleUscles/post-quantum-signatures/pull/62) · [PR 64](https://github.com/MuncleUscles/post-quantum-signatures/pull/64)

Balogh and Wagner pose fixed-cardinality chain minimization in powers of chains as Problem 6.1 and exhibit a two-dimensional centered rank band improved by a single exchange. Noel, Scott and Sudakov frame the broader poset supersaturation question for comparable pairs. The argument here computes the minimizing size and placement of each row for a three-row rectangle. [Balogh and Wagner, Section 6](https://arxiv.org/abs/1609.02262) · [Noel, Scott and Sudakov, JCTA 154 (2018)](https://doi.org/10.1016/j.jcta.2017.08.019)

## Reproduction

Run the following using Python 3.10 or later. It enumerates 2,396,744 subsets over widths $h=1,\ldots,7$. A second dynamic program scans columns on four larger rectangles, permitting every occupation pattern, and independently obtains all cardinalities' minima. A row sweep counts the witness pairs directly at each size for $h=31,128,256$.

```python
from itertools import accumulate, product
from math import comb

def triangle(n):
    k = max(n, 0)
    return k * (k + 1) // 2

def optimal(h, m):
    if not (h >= 1 and 0 <= m <= 3*h):
        raise ValueError("outside the three-row grid")
    d = m - h
    b = min(h, max(0, (d+1)//2, m//3, (3*m-2*h+2)//5))
    a = (m-b)//2
    c = m-b-a
    l = (h-b+c-a)//2
    boxes = comb(a,2) + comb(b,2) + comb(c,2)
    pairs = boxes + triangle(d-b) + triangle(d//2) + triangle((d+1)//2)
    return pairs, (a,b,c,l)

def recount(h, witness):
    a,b,c,l = witness
    rows = (range(h-a,h), range(l,l+b), range(c))
    histogram = [0]*h
    pairs = 0
    for row in rows:
        counts = list(accumulate(histogram))
        pairs += comb(len(row),2) + sum(counts[j] for j in row)
        for j in row:
            histogram[j] += 1
    return pairs

def direct(h):
    # Gray code changes one cell at a time; update all induced edge counts.
    cells = list(product(range(3),range(h)))
    n = len(cells)
    neighbors = [sum(1<<j for j,(u,v) in enumerate(cells)
                     if j!=i and (x-u)*(y-v)>=0)
                 for i,(x,y) in enumerate(cells)]
    best = [n*n]*(n+1)
    occupied, size, pairs = 0,0,0
    for k in range(1<<n):
        if k:
            bit = k & -k
            occupied ^= bit
            direction = 1 if occupied & bit else -1
            size += direction
            pairs += direction*(occupied & neighbors[bit.bit_length()-1]).bit_count()
        best[size] = min(best[size], pairs)
    return best

def column_dp(h):
    # General occupied counts suffice to process one unrestricted new column.
    states = {(0,0,0):0}
    patterns = list(product(range(2),repeat=3))
    for _ in range(h):
        following = {}
        for (i,j,k),cost in states.items():
            for x,y,z in patterns:
                state = (i+x,j+y,k+z)
                extra = x*i + y*(i+j) + z*(i+j+k) + comb(x+y+z,2)
                candidate = cost + extra
                if candidate < following.get(state, 9*h*h+1):
                    following[state] = candidate
        states = following
    best = [9*h*h+1]*(3*h+1)
    for state,cost in states.items():
        m = sum(state)
        best[m] = min(best[m],cost)
    return best

for h in range(1,8):
    truth = direct(h)
    assert truth == [optimal(h,m)[0] for m in range(3*h+1)]
for h in (8,11,16,24):
    truth = column_dp(h)
    for m,cost in enumerate(truth):
        result,witness = optimal(h,m)
        assert result == cost == recount(h,witness)
for h in (31,128,256):
    for m in range(3*h+1):
        result,witness = optimal(h,m)
        assert result == recount(h,witness)

print("subsets checked", sum(1<<(3*h) for h in range(1,8)))
for m in (256,400,480,512,600,768):
    cost,(a,b,c,l)=optimal(256,m)
    print(m,a,b,c,l,cost)

assert optimal(256,505)[0] == 59853 and optimal(256,506)[0] == 60179
for m,old in [(400,31723),(480,50816),(512,59947),(600,93372)]:
    assert old == sum(max(0,m-768+(3-i)*(256-j))
                      for i in range(3) for j in range(256) if i or j)
```
