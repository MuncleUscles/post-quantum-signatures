# Exact comparable-pair budgets for dense two-chain codebooks

Let $P$ be the product of chains of lengths $w,h\ge2$, ordered coordinatewise, with coordinates starting at zero. Write $C(A)$ for the number of unordered pairs of distinct comparable elements of a codebook $A\subseteq P$. Sharing one coordinate still gives a comparable pair. We determine the minimum of $C(A)$ at each certified size $wh-t$ by choosing the $t$ omitted cells. On the $16\times256$ track example the theorem covers every size from 3,448 through 4,096 inclusive. At the first of these sizes the exact minimum is 2,513,937 pairs.

## The dense range and an optimal codebook

Define the incomparability degree and its order statistics by
$$
 I(i,j)=i(h-1-j)+(w-1-i)j,\qquad \delta_1\le\cdots\le\delta_{wh}.
$$
Here the sorted list contains all $wh$ values with multiplicity. For $t\ge1$ our sufficient condition is
$$
                 2(\delta_t+t-1)<(w-1)(h-1). \tag{1}
$$
It describes an initial interval of deficits. Include $t=0$ unconditionally. Write $Q=\{0,\ldots,\lfloor w/2\rfloor-1\}\times\{0,\ldots,\lfloor h/2\rfloor-1\}$, $q=|Q|$, and let $S(k)$ sum the $k$ smallest weights in $Q$, with $S(0)=0$, for the weight function
$$
                        f(i,j)=hi+wj-ij.
$$
The full grid contains
$$
 F=w\binom h2+h\binom w2+\binom w2\binom h2
$$
comparable pairs, by counting pairs in the same row, in the same column, and strict in both coordinates.

**Theorem.** For every $t$ certified by (1), and for $t=0$,
$$
 \min_{|A|=wh-t} C(A)
 =F-t(wh-1)+
 \min_{\max(0,t-q)\le a\le \min(q,t)}
       \big[S(a)+S(t-a)+a(t-a)\big]. \tag{2}
$$
To realize the minimum, omit the $a$ lightest cells of $Q$ and the reflections of the $t-a$ lightest cells under $(i,j)\mapsto(w-1-i,h-1-j)$. Any consistent tie order works.

### Why the omitted cells lie in opposite corners

Let $H=P\setminus A$, let $e(H)$ count its incomparable pairs, and let $D(x)=wh-1-I(x)$ count the comparable neighbors of $x$. The identity
$$
 C(A)=F-\sum_{x\in H}D(x)+C(H)
     =F-t(wh-1)+\binom t2+\sum_{x\in H}I(x)-e(H)
$$
reduces the problem to minimizing the last two terms $G(H)=\sum I-e(H)$.

If a hole $z$ has $I(z)>\delta_t+t-1$, one of the $t$ smallest-degree cells $y$ lies outside $H$. Replacing $z$ by $y$ lowers the degree sum by more than $t-1$, and changes $e(H)$ by at most $t-1$. This contradicts minimality. Every hole of every minimizer therefore satisfies $I(z)\le\delta_t+t-1$. The factorization
$$
 (w-1)(h-1)-2I(i,j)=(w-1-2i)(h-1-2j)
$$
and (1) place each hole either in $Q$ or in its opposite reflection. Every pair meeting both corners is comparable.

### Why the corner shapes are order ideals

Consider a hole $(i,j)\in Q$ with $j>0$ and a retained cell $(i,j-1)$. Move the hole to the retained cell. Its degree decreases by $w-1-2i$. Among other holes $H'$, this move loses incomparable neighbors precisely at $(r,j-1)$ with $r>i$ and gains them precisely at $(r,j)$ with $r<i$. The opposite corner contains no cell in either column. Thus
$$
 G(H_{\rm new})-G(H)
 \le -(w-1-2i)+(\lfloor w/2\rfloor-1-i)
 = i+\lfloor w/2\rfloor-w<0.
$$
Swapping the coordinate names proves the same strict decrease for an available downward step. A minimizer therefore contains every predecessor of every hole inside its lower corner. Reflection gives the corresponding conclusion at the opposite corner.

### Evaluating the two corners

Suppose $H$ consists of a lower ideal of size $a$ and the reflection of a lower ideal of size $b=t-a$. In a lower ideal, a hole $(i,j)$ has exactly $(i+1)(j+1)-1$ strict predecessors, all of which are holes. Summing counts every internal comparable pair once. Adding $ab$ for the cross-corner pairs to $F-\sum D$ yields
$$
 C(A)=F-t(wh-1)+ab+\sum_{\text{two ideals in lower coordinates}}
     \big[I(i,j)+(i+1)(j+1)-1\big].
$$
The summand equals $hi+wj-ij$. This weight increases strictly under each coordinate increment, so any selection of the $a$ smallest weights is a lower ideal and costs exactly $S(a)$. The same holds for $b$. Minimizing over feasible splits proves (2). The proof also shows why the split should be checked. For $16\times16$ with 40 omissions, a split of 19 and 21 saves one pair compared with 20 and 20.

## Exact endpoints and comparison

The threshold in the second column is the last deficit certified by (1). The theorem proves all smaller deficits as well. The last column evaluates the earlier displacement lower bound at the displayed endpoint.

| Chain lengths | Omitted | Retained | Optimal hole split | Exact minimum pairs | PR 62 lower bound |
|---|---:|---:|---:|---:|---:|
| 8 × 8 | 11 | 53 | 5 + 6 | 679 | 660 |
| 16 × 16 | 40 | 216 | 19 + 21 | 10,449 | 10,147 |
| 16 × 256 | 648 | 3,448 | 322 + 326 | 2,513,937 | 2,439,623 |
| 32 × 256 | 1,302 | 6,890 | 651 + 651 | 9,648,153 | 9,356,427 |
| 256 × 256 | 10,415 | 55,121 | 5,195 + 5,220 | 596,438,095 | 578,196,104 |

Sorting degrees and corner weights takes $O(wh\log(wh))$ time and $O(wh)$ storage. Once the arrays are prepared a certified query costs $O(t+1)$, including the explicit list of omitted cells. Formula (1) gives a sufficient cutoff. Optimal shapes and exact minima beyond it remain open here.

## Attribution and scope

The track introduced the comparable-pair surrogate in PR 19. PR 52 counted pairs in two adjacent layers of unequal chain products. PR 62 optimized over arbitrary rectangular codebooks in sparse ranges and obtained a displacement lower bound at all cardinalities. The comparison above evaluates that bound as $\sum_{(u,v)\ne(0,0)}[(w-u)(h-v)-t]_+$ for $0\le u<w,\ 0\le v<h$. This note adds the complementary dense interval, the two-corner structure theorem and exact witnesses. These results concern the combinatorial surrogate for two coordinates. [PR 19](https://github.com/MuncleUscles/post-quantum-signatures/pull/19) · [PR 52](https://github.com/MuncleUscles/post-quantum-signatures/pull/52) · [PR 62](https://github.com/MuncleUscles/post-quantum-signatures/pull/62)

Balogh and Wagner explicitly ask for fixed-size families minimizing chains in powers of a chain in Problem 6.1. After Conjecture 6.2 they exhibit a two-dimensional rank band that improves when the retained point $(5,6)$ is replaced by $(10,0)$. Their swap establishes that a centered band can be suboptimal. Formula (2) identifies an actual global minimizer for every size certified by (1), including unequal side lengths. [Balogh and Wagner, Section 6, arXiv:1609.02262](https://arxiv.org/abs/1609.02262)

Noel, Scott and Sudakov formulate minimum comparable pairs as poset supersaturation and obtain results for classical posets using random chains. Balogh, Petříčková and Wagner analyze when centered rank families can minimize comparable pairs in powers of chains. Their counterexamples motivate verifying the shape of the minimizer. The exchange proof above uses the two explicit coordinate degrees of a rectangle. [Noel, Scott and Sudakov, JCTA 154 (2018)](https://doi.org/10.1016/j.jcta.2017.08.019) · [Balogh, Petříčková and Wagner, JGT 95 (2020)](https://doi.org/10.1002/jgt.22604)

## Reproduction

Run the following with Python 3.10 or later. It checks every certified cardinality against direct enumeration on eight small grids (37,376 hole sets). It independently recounts each larger witness by sweeping occupied rows, and evaluates the PR 62 bound at the five endpoints.

```python
from itertools import accumulate, combinations, product
from math import comb

def rectangle(w, h):
    if min(w, h) < 2:
        raise ValueError("the theorem assumes two nontrivial chains")
    cells = list(product(range(w), range(h)))
    degrees = sorted(i*(h-1-j) + (w-1-i)*j for i,j in cells)
    cutoff = sum(2*(degree+t-1) < (w-1)*(h-1)
                 for t,degree in enumerate(degrees, 1))
    ranked = sorted((i*h+j*w-i*j, i, j)
                    for i in range(w//2) for j in range(h//2))
    prefix = list(accumulate((f for f,i,j in ranked), initial=0))
    full = w*comb(h,2) + h*comb(w,2) + comb(w,2)*comb(h,2)

    def optimum(t):
        if not 0 <= t <= cutoff:
            raise ValueError("outside the certified range")
        q = len(ranked)
        penalty, a = min((prefix[a]+prefix[t-a]+a*(t-a), a)
                         for a in range(max(0,t-q), min(t,q)+1))
        holes = {(i,j) for f,i,j in ranked[:a]}
        holes.update((w-1-i,h-1-j) for f,i,j in ranked[:t-a])
        return full-t*(w*h-1)+penalty, a, holes

    return cutoff, optimum

def count_retained(w, h, holes):
    # Count same-row pairs and preceding-row pairs with weakly smaller column.
    previous = [0]*h
    pairs = 0
    for i in range(w):
        prefix = list(accumulate(previous))
        occupied = [j for j in range(h) if (i,j) not in holes]
        pairs += comb(len(occupied),2) + sum(prefix[j] for j in occupied)
        for j in occupied:
            previous[j] += 1
    return pairs

def direct_minima(w, h, cutoff):
    # Enumerate holes, but evaluate the retained cells via literal comparisons.
    cells = list(product(range(w), range(h)))
    comparable = [(a,b) for a,b in combinations(cells,2)
                  if (a[0]-b[0])*(a[1]-b[1]) >= 0]
    for t in range(cutoff+1):
        best = len(comparable)
        for chosen in combinations(cells,t):
            holes = set(chosen)
            count = sum(a not in holes and b not in holes for a,b in comparable)
            best = min(best, count)
        yield best

tested = 0
for w,h in [(2,2),(2,6),(3,3),(3,5),(3,7),(4,5),(4,6),(5,5)]:
    cutoff, optimum = rectangle(w,h)
    for t,direct in enumerate(direct_minima(w,h,cutoff)):
        cost, a, holes = optimum(t)
        assert len(holes) == t and cost == direct == count_retained(w,h,holes)
        tested += comb(w*h,t)

examples = [(8,8,11,679), (16,16,40,10449), (16,256,648,2513937),
            (32,256,1302,9648153), (256,256,10415,596438095)]
for w,h,t,expected in examples:
    cutoff, optimum = rectangle(w,h)
    assert cutoff == t
    cost,a,holes = optimum(t)
    assert len(holes) == t and cost == expected == count_retained(w,h,holes)
    displacement = sum(max(0,(w-i)*(h-j)-t)
                       for i in range(w) for j in range(h) if i or j)
    print(w,h,t,a,t-a,cost,displacement)
print("exhaustive candidate sets", tested)
```
