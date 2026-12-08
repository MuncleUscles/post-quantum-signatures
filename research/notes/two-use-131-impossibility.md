# 131 radix-16 chains cannot encode 256 bits for two-use zero-error security

**Theorem.** In the track's product order on `Cube 131 16`, every finite family satisfying `CoverFree 2` has strictly fewer than $15 \cdot  2^{252}$ members. This is 93.75% of the required $2^{256}$. Consequently at least **132 chains** are necessary. The theorem permits arbitrary digit biases, dependencies between chains, and varying residual work across messages. Feasibility at 132 remains open.

## Extract two large antichain projections

Write $[16]=\{0,\ldots,15\}$ and $r(x)=\sum_i x_i$. A family is two-cover-free if no member is coordinatewise below the maximum of one or two other members (the definition used in PRs 23 and 32). Let $W_k$ be the largest layer of $[16]^k$, with $W_0=1$. The symmetric chain decomposition of a product of chains gives this as its antichain width. It is the central coefficient of $(1+z+\cdots+z^{15})^k$.

Suppose a counterexample exists. Thin it to exactly $M=15\cdot 2^{252}$ members. Call a word private on a block if no other word dominates its projection there, allowing equality when testing domination. If it is nonprivate on both a block and its complement, the two witnesses together cover it on every coordinate. A single repeated witness is also forbidden. Private projections on any one block are distinct and incomparable. Thus for **each** 66-coordinate block at most $W_{65}$ words are nonprivate, since all those words are private on the 65-coordinate complement. This is the private-block argument from PR 32.

Choose blocks $B=\{1,\ldots,66\}$ and $C=\{66,\ldots,131\}$. Delete any word nonprivate on either. Retain exactly $N=M-2W_{65}>1$ words from the survivors. Projection onto either block is a bijection from these words to an $N$-element antichain. Also the maxima of the $P=\binom N2$ **distinct unordered pairs** form a $P$-element antichain in the full grid. Indeed, if one pair's maximum were below another's, both members of the first pair would have to belong to the second by two-cover-freeness. Equal-size pairs would coincide. PR 23 already uses this property of joins.

The rest of the proof bounds the average rank of the maximum for the same uniformly chosen unordered pair in two ways.

## A weighted slice bound

Let $A\subseteq[16]^k$ be an antichain and let $s=1$ or $2$. Give an $s$-tuple of digits a weight $H\geq0$. Set $b=\min H$ and $D=\sum_{u\in[16]^s}(H(u)-b)$. Then

$$
\sum_{(x_1,\ldots,x_s)\in A^s}\prod_{i=1}^{k} H(x_{1i},\ldots,x_{si})
\;\le\; \sum_{m=0}^{k}\binom{k}{m} b^mD^{k-m}W_m^s .
$$

To prove it, expand every factor as $b+(H-b)$. Fix the set of $m$ coordinates that take the constant term. Fix the values in the other coordinates of each of the $s$ rows. The possible completions of each row form an antichain in $[16]^m$, and there are at most $W_m^s$ ordered completions. Summing the residual weights over *all* outside assignments gives $D^{k-m}$, since the residual is nonnegative and the unrestricted sum factors over coordinates. This proof allows correlations of any kind within a codeword. It counts all ordered row tuples, including repeated rows.

## Two incompatible rank bounds

**On either 66-chain block**, let $A$ be the antichain projection and use $s=2$, $t=93/100$, $H(i,j)=t^{\max(i,j)}$. The weighted slice bound gives a sum $L$ over all ordered row pairs at most the displayed formula. The integer certificate below proves that this upper bound is strictly less than $N(N-1)t^{587}$. Deleting the diagonal only decreases the sum. Projection is injective, so dividing by $N(N-1)$ gives the moment of the maximum of a uniform ordered *distinct* pair, which has the same rank distribution as the chosen unordered pair. By arithmetic–geometric mean, $t^{E[r_{B}]}\le E[t^{r_B}]<t^{587}$. As $0<t<1$, $E[r_B]>587$. The same holds for $C$. Every coordinate is counted once apart from coordinate 66, whose digit in any maximum is at most 15. Therefore the full mean rank exceeds $587+587-15=1159$.

**On the full grid**, apply the same weighted slice bound to the antichain of pairwise maxima, now with $s=1$, $u=17/16$, $H(i)=u^i$, and $k=131$. Its bound is strictly less than $Pu^{1156}$, as checked below. Arithmetic–geometric mean yields $u^{E[r]}<u^{1156}$. Since $u>1$, the full mean rank is below 1156. This contradicts the lower bound above.

## Exact finite certificate

Python 3, standard library. All proof comparisons use integers. The second width calculation uses inclusion–exclusion for bounded compositions and independently checks all 132 widths used. A small-grid test enumerates every antichain of a 3-by-3-by-3 grid and checks both slice inequalities directly.

```python
from itertools import combinations, product
from math import comb, prod

def widths(n, q):
    row = [1]
    result = [1]
    for k in range(1, n+1):
        nxt = []
        run = 0
        for j in range(len(row)+q-1):
            if j < len(row):
                run += row[j]
            if j >= q:
                run -= row[j-q]
            nxt.append(run)
        row = nxt
        mid = k*(q-1)//2
        central = sum((-1)**i * comb(k,i) * comb(mid-i*q+k-1,k-1)
                      for i in range(mid//q+1))
        assert max(row) == row[mid] == central
        result.append(central)
    return result

def bound(k, s, floor, residual, W):
    return sum(comb(k,m)*floor**m*residual**(k-m)*W[m]**s
               for m in range(k+1))

W = widths(131,16)
assert W[65] == 19839076729881850776342407798165731261968105512571929807632264204168681881520
M = 15*2**252
N = M-2*W[65]
assert N > 1
P = comb(N,2)

# Scale each coordinate weight by 100^15. There are 2j+1 digit pairs of maximum j.
H = [93**j*100**(15-j) for j in range(16)]
floor = min(H)
D = sum((2*j+1)*(H[j]-floor) for j in range(16))
block = bound(66,2,floor,D,W)
assert 100*block < 98*N*(N-1)*93**587*100**(66*15-587)

# Scale each coordinate weight by 16^15.
H = [17**j*16**(15-j) for j in range(16)]
floor = min(H)
D = sum(v-floor for v in H)
whole = bound(131,1,floor,D,W)
assert 100*whole < 98*P*17**1156*16**(131*15-1156)
assert 2*587-15 > 1156

q,k = 3,3
words = list(product(range(q),repeat=k))
def le(x,y):
    return all(a <= b for a,b in zip(x,y))
def antichains(prefix,candidates):
    yield prefix
    for i,x in enumerate(candidates):
        keep = [y for y in candidates[i+1:] if not le(x,y) and not le(y,x)]
        yield from antichains(prefix+[x],keep)
small = widths(k,q)
lo = [3**j*5**(q-1-j) for j in range(q)]
hi = [5**j*3**(q-1-j) for j in range(q)]
lim2 = bound(k,2,min(lo),sum((2*j+1)*(v-min(lo)) for j,v in enumerate(lo)),small)
lim1 = bound(k,1,min(hi),sum(v-min(hi) for v in hi),small)
tested = 0
for A in antichains([],words):
    assert sum(prod(hi[a] for a in x) for x in A) <= lim1
    assert sum(prod(lo[max(a,b)] for a,b in zip(x,y)) for x in A for y in A) <= lim2
    tested += 1
assert tested == 980
print("Both strict inequalities passed; all widths and 980 small antichains checked.")
```

## A necessary digit-frequency condition at 132 chains

Suppose a two-cover-free family on 132 chains has $M=2^{256}$ words. At least **79 chains use all 16 digits**. In fact, at least **67 chains use every digit on more than 0.504% of the words**. These conditions constrain a potential 132-chain construction.

Let $V_j$ be the central rank size of the 66-dimensional product with $j$ chains of length 16 and $66-j$ of length 15. Choose any $r$ distinct coordinates and one digit on each. Let $D$ be the words that display at least one of the chosen digits on its specified coordinate. After deleting $D$, the remaining family is still two-cover-free and at most $t=132-r$ coordinates can use all 16 levels. Split the coordinates into two blocks of 66, balancing the designated $t$ unrestricted coordinates between them. Compress the remaining digit sets in increasing order. Each block embeds into the corresponding mixed grid, with fewer than 15 levels padded when necessary. Every remaining word is private on at least one of the two blocks. The private images on each block form an antichain, bounded by the central rank of its grid. Consequently

$$|D|\ge M-V_{\lfloor t/2\rfloor}-V_{\lceil t/2\rceil}.$$

At $r=54$ the right side is strictly more than 2.27889% of $M$. If 54 coordinates each missed a digit, choosing those digits would make $D$ empty. At $r=66$ the right side exceeds 33.2647% of $M$. If 66 coordinates each had a digit occurring on at most 0.504% of the words, the union of those slices would contain at most 33.264%. This proves the claimed frequency condition with arbitrary correlations among coordinates.

```python
from math import comb

def mixed_width(j):
    d = (924+j)//2
    coefficient = sum((-1)**(a+b)*comb(j,a)*comb(66-j,b)
                      *comb(d-16*a-15*b+65,65)
                      for a in range(j+1) for b in range(67-j)
                      if 16*a+15*b <= d)
    # Each coefficient is at most 16**66, so radix evaluation has no carries.
    B = 16**66+1
    packed = sum(B**i for i in range(16))**j * sum(B**i for i in range(15))**(66-j)
    assert coefficient == packed//B**d % B
    return coefficient

M = 2**256
V = [mixed_width(j) for j in range(67)]
assert 2*V[39] < M <= V[39]+V[40]
assert (M-2*V[39])*10**7 > 227889*M
assert (M-2*V[33])*10**6 > 332647*M
assert (M-2*V[33])*10**5 > 66*504*M
```

## Prior work and scope

De Bruijn, van Ebbenhorst Tengbergen and Kruyswijk supply the product-of-chains width theorem (1951). Track PR 23 develops the distinct-join antichain in the exact model. PR 32 transfers the private-block argument of Erdős, Frankl and Füredi to chain encodings and excludes 130 chains. PR 38 asks about 131. The new proof intersects two large sets of private projections and applies a weighted slice bound to both block projections and their full-grid pair joins. It proves a lower bound for deterministic zero-error two-use encodings. It supplies no construction at 132 and makes no claim about randomized encoders allowing a positive failure probability. PRs 44 and 45 supply a locally checked Lean proof on actual codeword families, given the classical grid-width bound. The canonical Mathlib integration and production review remain pending. The 132-chain frequency conditions above have exact arithmetic certificates.

- https://research.tue.nl/en/publications/on-the-set-of-divisors-of-a-number/
- https://doi.org/10.1007/BF02772959
- https://github.com/MuncleUscles/post-quantum-signatures/pull/23
- https://github.com/MuncleUscles/post-quantum-signatures/pull/32
- https://github.com/MuncleUscles/post-quantum-signatures/pull/38
