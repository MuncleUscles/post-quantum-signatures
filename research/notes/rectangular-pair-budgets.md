# Exact comparable-pair budgets for two hash chains of unequal lengths

PR #52 counts pairs in specified layers of a product of chains and asks what happens when the codebook can be chosen freely. In the $16\times256$ rectangle, two full adjacent central layers have 32 words and 31 comparable pairs. A freely chosen set can fit **33 words in just 18 pairs**, and 18 is optimal. The two sets need not be nested. Here are the attainable minima for an explicit range of rectangles, including the first size at which every set contains a pair strictly increasing in both coordinates.

## Statements

The positions are $(x,y)$ with $0\le x<w$, $0\le y<h$, and $2\le w\le h$. Choose $m$ distinct positions. Charge one for each pair in which the first position is coordinatewise at most the second. Equalities in one coordinate count. Each unordered comparable pair therefore contributes exactly one. Denote the minimum charge by $C(w,h,m)$. For $m=sq+r$, $0\le r<s$, write $B_s(m)=s\binom q2+rq$.

* For $0\le m\le w+h-1$, $C=B_w(m)+B_h(m)$.
* At $m=w+h$, add 1 to this sum if $w<h$ or $w=h=2$. Add 2 if $w=h\ge3$.
* For every size on a two-row grid, $C(2,h,m)=B_2(m)+\binom{1+\max(0,m-h)}2$.
* For $m>h$, put $d=m-h$. Whenever $\lfloor m/w\rfloor\ge2\lceil d/(w-1)\rceil$, $C=B_w(m)+B_h(m)+B_{w-1}(d)$. For instance, $C(16,256,481)=8790$.
* For every size, there is a lower bound computable in $O(wh)$ arithmetic operations,
  \[
  C(w,h,m)\ \ge\sum_{\substack{0\le u<w,\ 0\le v<h\\(u,v)\ne(0,0)}}[m-wh+(w-u)(h-v)]_+ .
  \]
  The $4\times4$ square at size 8 has lower bound 9 and true minimum 10.

## Lower bounds

Moving one unit from a box of load $a$ to one of load $b\le a-2$ reduces their summed pair cost by $a-b-1$. Thus balanced occupancy minimizes axial pairs. Row-only and column-only pairs are disjoint, giving $B_w+B_h$.

For the all-size bound, every comparable pair lies on a line in a unique primitive nonnegative integer direction $(a,b)$, the difference vector divided by its greatest common divisor. A line with occupancy $z$ contributes $\binom z2$. In one direction the minimum over the lines is the sum of the $m$ smallest marginal costs among the lists $0,\ldots,L-1$ for their lengths $L$. A filled prefix of each list realizes that minimum. The number of available marginals below $k$ equals $\sum_L\min(k,L)=wh-(w-ka)_+(h-kb)_+$, counting points with no predecessor $k$ steps away. Hence the number of selected marginals at least $k$ is bounded below by the positive part of $m$ minus that count. Sum over $k\ge1$ and all primitive directions. Each nonzero nonnegative displacement appears once as $k(a,b)$, giving the displayed formula. Directional minima can require different placements.

At $m=w+h$, some two points share a line of slope $(1,1)$, since there are $w+h-1$ such lines. This forces an extra pair. For a square of side $w\ge3$, suppose total charge were $2B_w(2w)+1$. Every row and column would have exactly two points and exactly one pair would increase strictly in both coordinates. Read each row in decreasing column order, concatenating rows in increasing order. The number of increasing pairs in this word is exactly one, so one adjacent swap sorts it in decreasing order. In that sorted word each consecutive two-position row block consists of two identical column symbols. One adjacent swap touches at most two blocks, leaving an identical pair in some row of the original word, impossible for distinct points.

## Matching constructions

Choose row sizes differing by at most one, longer rows first. Give successive rows consecutive column intervals from right to left. At $m\le h$ use disjoint intervals. At $h<m\le w+h-1$, make the first $m-h$ adjacent boundaries overlap by one endpoint each. This spans all $h$ columns. Every intervening row between overlapping boundaries has length at least two. Indeed when $m<2w$, the first $m-w\ge m-h$ rows have length two. Hence no column is triply occupied, all column loads are balanced, and no pair increases strictly in both coordinates.

At $m=w+h$ all rows have length at least two. Overlap the first boundary by two columns and every later boundary by one. For $w<h$, place a longest row second. Its length is at least three, so the first double overlap and the following overlap are disjoint. Column loads are one or two and exactly one pair increases strictly in both coordinates. In a square with $w\ge3$ all rows have length two. Exactly one column has load three and one has load one, while the rest have load two. The axial column cost increases by one and the first boundary produces one strictly increasing pair. The two-row square is covered below.

For two rows with sizes $a,b$, increasing a first-row column or decreasing a second-row column can only decrease the cross-row count, provided positions remain distinct. Pack the first row against the right edge and the second against the left. Their $d=\max(0,m-h)$ common columns give exactly $\binom{d+1}2$ cross-row pairs, including common-column pairs. Balance the row sizes to minimize the remaining charge.

In the wider range, distribute $d$ overlap columns as evenly as possible across the $w-1$ adjacent boundaries. Each row length is at least twice the maximum overlap, so the overlaps inside a row are disjoint and nonadjacent rows share no comparisons. Column loads are one or two and a boundary of overlap $o$ contributes $\binom o2$ strictly increasing pairs. The resulting total is $B_w+B_h+B_{w-1}(d)$. The assumed inequality implies $m<2h$. All terms with $u\ge2,v\ge1$ in the all-size lower bound vanish, and the remaining nonaxial terms sum to $\sum_{v\ge1}[d-(w-1)v]_+=B_{w-1}(d)$, proving optimality.

## Relation to previous work

Brualdi and Cao describe the $w+h-1$ threshold and the right-to-left zigzags for zero-one matrices avoiding an increasing pair in distinct rows and columns. Diwan gives the adjacent-level, one-coordinate neighbor description for multiset lattices. PR #52 formalizes an adjacent-layer calculation for unequal chains, and PR #19 introduces the track's pair-count objective. We balance the axial costs as well, minimize over arbitrary subsets in the stated ranges, and give the boundary distinction between squares and nonsquares. The comparison at 32 words uses ranks 16 and 17, with 16 neighbors obtained by decreasing the second coordinate and 15 by decreasing the first. In the unrestricted family of size 33, balancing the sixteen rows costs 18 pairs while every column can remain distinct. This is a combinatorial surrogate for an encoding. It supplies neither an end-to-end signature construction nor an adaptive security probability. [Brualdi and Cao](https://arxiv.org/abs/2005.00379) · [Diwan](https://www.cse.iitb.ac.in/~aad/postscript/levels.pdf) · [PR #52](https://github.com/MuncleUscles/post-quantum-signatures/pull/52) · [PR #19](https://github.com/MuncleUscles/post-quantum-signatures/pull/19)

## Reproduce

Run the standard-library Python block. A decomposition-independent enumeration visits 714,576 families. For every enumerated size it checks the all-size lower bound against the true minimum. Throughout the claimed ranges it checks the explicit construction and equality. Further tests include rectangular examples up to $16\times256$. A separate Gray-code audit checked all 83,886,080 subsets across grids of sizes $2\times12$, $3\times8$, $4\times6$ and $5\times5$. At 481 words the large witness consists of 6,990 same-row, 225 same-column and 1,575 strictly increasing pairs.

```python
from collections import Counter
from itertools import combinations
from math import comb, gcd

def balanced(boxes, count):
    a,b = divmod(count, boxes)
    return boxes*comb(a,2)+a*b

def pair_count(points):
    return sum((x-u)*(y-v)>=0 for (x,y),(u,v) in combinations(points,2))

def directions(w,h):
    return [(1,0),(0,1)] + [(a,b) for a in range(1,w) for b in range(1,h)
                             if gcd(a,b)==1]

def directional(w,h,m):
    total = 0
    for a,b in directions(w,h):
        # The determinant is constant along a primitive lattice direction.
        lengths = Counter(b*x-a*y for x in range(w) for y in range(h))
        # Filling a line of length L costs the successive marginals 0,...,L-1.
        marginals = sorted(k for length in lengths.values() for k in range(length))
        total += sum(marginals[:m])
    return total

def displacement_bound(w,h,m):
    return sum(max(0, m-w*h+(w-u)*(h-v))
               for u in range(w) for v in range(h) if u or v)

def exact(w,h,m):
    if not (2 <= w <= h and 0 <= m <= w*h):
        raise ValueError("outside the stated rectangle")
    if w==2:
        return balanced(2,m)+comb(max(0,m-h)+1,2)
    if m <= w+h-1:
        return balanced(w,m)+balanced(h,m)
    if m==w+h:
        return balanced(w,m)+balanced(h,m)+(1 if w<h else 2)
    d = m-h
    if m//w >= 2*((d+w-2)//(w-1)):
        return balanced(w,m)+balanced(h,m)+balanced(w-1,d)
    return None

def witness(w,h,m):
    # Return coordinates in row order, with earlier rows taking higher columns.
    sizes = [m//w+(i < m%w) for i in range(w)]
    if w == 2:
        return [(0,y) for y in range(h-sizes[0],h)] + [(1,y) for y in range(sizes[1])]
    if m <= w+h-1:
        overlap=[int(i<max(0,m-h)) for i in range(w-1)]
    elif m==w+h:
        biggest=max(range(w),key=sizes.__getitem__)
        sizes[1],sizes[biggest]=sizes[biggest],sizes[1]
        overlap=[2]+[1]*(w-2)
    elif exact(w,h,m) is not None:
        q, r = divmod(m-h, w-1)
        overlap = [q+int(i<r) for i in range(w-1)]
    else:
        raise ValueError("no exact construction claimed")
    hi=h-1
    out=[]
    for i,n in enumerate(sizes):
        lo=hi-n+1
        out.extend((i,y) for y in range(lo,hi+1))
        if i<w-1:
            hi=lo-1+overlap[i]
    return out

def exhaustive(w,h):
    cells=[(x,y) for x in range(w) for y in range(h)]
    prior=[sum(1<<j for j,(u,v) in enumerate(cells[:i])
               if (x-u)*(y-v)>=0) for i,(x,y) in enumerate(cells)]
    best=[10**9]*(len(cells)+1)
    def visit(i, occupied, size, pairs):
        if i==len(cells):
            best[size]=min(best[size],pairs)
            return
        visit(i+1,occupied,size,pairs)
        visit(i+1,occupied|(1<<i),size+1,pairs+(occupied&prior[i]).bit_count())
    visit(0,0,0,0)
    return best

families=0
for w,h in [(2,h) for h in range(2,10)]+[(3,3),(3,4),(3,5),(3,6),(4,4)]:
    truth=exhaustive(w,h); families+=2**(w*h)
    for m,cost in enumerate(truth):
        lower=directional(w,h,m)
        assert lower==displacement_bound(w,h,m)<=cost
        claimed=exact(w,h,m)
        if claimed is not None:
            code=witness(w,h,m)
            assert len(set(code))==m and all(0<=x<w and 0<=y<h for x,y in code)
            assert pair_count(code)==claimed==cost
            assert claimed-lower==int(w==h and w>=3 and m==2*w)
for w,h in [(3,37),(7,8),(9,9),(16,17),(16,256)]:
    for m in range(min(w*h, 2*h)+1):
        claimed=exact(w,h,m)
        if claimed is None:continue
        code=witness(w,h,m)
        assert len(set(code))==m and all(0<=x<w and 0<=y<h for x,y in code)
        assert pair_count(code)==claimed
layer_code=[(x,r-x) for r in (16,17) for x in range(16)]
assert len(layer_code)==32 and pair_count(layer_code)==31
assert exact(16,256,33)==18 and pair_count(witness(16,256,33))==18
assert exact(16,256,481)==8790
print(families, "two full layers: 32 words/31 pairs; optimum: 33 words/18 pairs")
```
