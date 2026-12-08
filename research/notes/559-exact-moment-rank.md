# A sharp four-moment work interval and packed suffix selection on 559 chains

PR #57 gives a deterministic two-use radix-16 encoding of every 256-bit message using the 559-chain architecture of #55. Its bounded-work variant has verification cost between 2,536 and 2,838 forward hashes, signing cost at most 5,849, and a fallback that can test 47,458,321 individual suffixes. Using the same inner table, this note improves the guaranteed verification interval to **[2,549, 2,825]** and the signing cap to **5,836**. Fewer than 0.108% of uniform messages require the fallback. We give an exact implementation that ranks and selects those exceptional suffixes in batches of 6,889.

## Which interval follows from four moments?

Let $q=83$, let $r(x)$ be the sum of the seven digits in row $x$ of #57's table, and let $S$ sum those row costs over the 79 evaluation points. The six remaining tag digits have constant sum 24. Fix the 37 high polynomial coefficients, including the binary leading coefficient. Across the $N=q^4$ four-digit suffixes, the field values at any four distinct points are jointly uniform by the Vandermonde determinant. Thus the first four power moments of $S$ agree exactly with a sum of 79 independent draws from the 83 row costs. All suffixes have $S$ in the integer support $[2212,3002]$.

With $M=2^{256}$ and $2q^{36}$ high prefixes, assign each full prefix $K=\lceil M/(2q^{36})\rceil=47,406,465$ primary slots. This leaves 51,856 spares per prefix. To bound the number of suffixes outside $I=[2525,2801]$, use the finite discrete moment problem of Prékopa. The following certificates require only rational arithmetic.

Take nodes $T=(2524,2642,2643,2683,2802)$ and let $L_a$ denote the degree-four Lagrange cardinal polynomial for $a\in T$. The quartic $P=L_{2524}+L_{2802}$ majorizes the indicator of the complement of $I$ at every integer in the support. The code checks all 791 inequalities. The expected value of a quartic is determined by the four moments and normalization, and $\lfloor N E[P(S)]\rfloor=51,108$. There are enough good spares to replace every bad primary. Conversely each $w_a=E[L_a(S)]$ is nonnegative, the weights sum to one, and their law on $T$ reproduces all four moments. It attains the stated quartic probability bound exactly.

The interval width 276 (upper endpoint minus lower endpoint) is optimal **for this four-moment relaxation**. For every integer interval of width 275 within the support, the code exhibits at least one of eight five-atom laws with the same four moments for which $N$ times the outside mass is at least 51,857. Sliding a partially exterior interval into the support can only increase its covered mass. Shorter intervals can be enlarged. These witnesses are probability laws with real masses. An encoder-specific argument could use higher moments, exact multiplicity constraints or polynomial structure absent from this relaxation. The optimality claim applies to certifying enough good slots in each fixed high prefix.

## Repair without individual polynomial tests

As in #57, write $m=pK+s$ and use the coefficients for suffix $s$ when its work is in range. Otherwise map the $j$th bad primary to the $j$th good spare in ascending order in the same prefix. This is injective and preserves the two-use property established in #55 and #57. The last, possibly partial, prefix uses the same rule. At most $51108\lceil M/K\rceil$ digests require repair.

For a fixed prefix, precompute its 79 high-part evaluations $h_i$. Tile the suffixes into consecutive batches of $B=q^2=6889$. Within tile $t=c+qd$, lane $j=a+qb$ represents low coefficients $(a,b,c,d)$. Its field value at $i$ is $h_i+a+ib+i^2(c+id)$ modulo $q$. For each point $i$ and offset $u$, prepack the $B$ costs $r(u+a+ib)$ into 16-bit lanes of a single nonnegative integer. The precomputation is shared across all prefixes. Selecting one packed vector per point and summing yields the $B$ exact costs in parallel. Every sum is at most 3,002, so each fits within its lane.

In each lane, adding $2^{15}-L$ sets its high bit precisely for a cost at least $L$. Use the analogous comparison with $H+1$ and exclusive-or to mark the interval. Vigna's broadword comparison and rank/select techniques motivate the high-bit masks. Counting marked bits in a prefix gives the good-slot count, and binary search inside the selected tile recovers the desired lane.

The primary rank and spare selection together visit at most $q^2+1=6890$ tiles, including a possible duplicated boundary tile. This uses at most 544,310 wide additions for summing the precomputed vectors, plus comparisons, masking, popcounts and a final binary search. Each packed input spans at most 13,778 bytes. The 6,557 reusable vectors occupy 90,342,346 bytes as uncompressed lane arrays; language object overhead adds to this. Without a prepared table the direct path can return before table construction. The cost intervals count forward chain hashes; evaluating the coefficients, allocating the packed table and exceptional processing require additional work.

## Reproduce

Run the standard-library Python block. The 83 bytes are #57's row sums in field-symbol order. The returned 41 coefficients are the input to its unchanged 559-digit emitter. The code compares every lane of two complete tiles with an independent scalar calculation and exercises a bad primary at slot 47,280,448. A separate scalar C++ scan of the preceding slots returned the same spare 47,406,482 and verification cost 2,685 for that digest.

```python
from fractions import Fraction as F
from math import comb, prod

q,n,M=83,79,2**256
COSTS=bytes.fromhex("26212223212520202221231d23231f252222211f2224201c26211f1d26221e221f22262120222122262226212222242221261f2022212222222422221f2222222325212226211e222020261f1f221e2222251d")
N=q**4
K=(M+2*q**36-1)//(2*q**36)
slack=N-K
LO,HI=2525,2801
# Exact power moments of n independent draws, including the zeroth moment.
mom=[1,0,0,0,0]
one=[sum(r**j for r in COSTS) for j in range(5)]
for _ in range(n):
    mom=[sum(comb(j,k)*mom[j-k]*one[k] for k in range(j+1)) for j in range(5)]
mom=[F(y,q**n) for y in mom]

def weights(nodes):
    # Expected Lagrange cardinal polynomials on these five nodes.
    out=[]
    for x in nodes:
        poly=[1]
        for y in nodes:
            if x!=y:
                poly=[a-b*y for a,b in zip([0]+poly,poly+[0])]
        den=prod(x-y for y in nodes if y!=x)
        out.append(sum(v*m for v,m in zip(poly,mom))/den)
    assert all(w>=0 for w in out)
    assert all(sum(w*x**j for x,w in zip(nodes,out))==mom[j] for j in range(5))
    return out

S=range(n*min(COSTS),n*max(COSTS)+1)
nodes=[2524,2642,2643,2683,2802]
w=weights(nodes)
outside=lambda x: int(x<LO or x>HI)
def majorant(x):
    return sum(F(prod(x-y for y in nodes if y!=a),prod(a-y for y in nodes if y!=a))
               for a in nodes if outside(a))
assert all(majorant(x)>=outside(x) for x in S)
bad=N*sum(p*outside(x) for x,p in zip(nodes,w))
assert int(bad)==51108<=slack==51856
assert 100000 * int(bad) * ((M+K-1)//K) < 108*M
# Each list defines a feasible probability law on integer work values.
witnesses=[
 [2528,2645,2646,2687,2688], [2639,2640,2680,2681,2798],
 [2522,2639,2640,2681,2799], [2523,2641,2682,2683,2800],
 [2524,2642,2682,2683,2801], [2525,2643,2683,2684,2802],
 [2526,2644,2645,2685,2803], [2527,2645,2686,2687,2804]]
laws=[list(zip(xs,weights(xs))) for xs in witnesses]
for a in range(S.start,S.stop-275):
    assert any(N*sum(w for x,w in law if not a<=x<=a+275)>=slack+1 for law in laws)

def digits(z,k):
    ds=[]
    for _ in range(k):
        z,d=divmod(z,q)
        ds.append(d)
    assert z==0
    return ds

def evaluations(ds):
    vals=[]
    for i in range(n):
        v=0
        for d in reversed(ds):
            v=(v*i+d)%q
        vals.append(v)
    return vals

B=q*q
ones=((1<<(16*B))-1)//65535
guards=ones<<15
def ridges():
    packed=b''.join(int(r).to_bytes(2,'little') for r in COSTS)
    rotations=[packed[2*j:]+packed[:2*j] for j in range(q)]
    return [[int.from_bytes(b''.join(rotations[(h+i*b)%q] for b in range(q)),'little')
             for h in range(q)] for i in range(n)]

def mask(prefix_eval,t,ridge):
    c,d=t%q,t//q
    acc=sum(ridge[i][(h+(c+d*i)*i*i)%q] for i,h in enumerate(prefix_eval))
    ge=(acc+ones*(32768-LO))&guards
    gt=(acc+ones*(32768-HI-1))&guards
    return ge^gt

def first_lanes(m):
    return (1<<(16*m))-1

def repair(m,ridge=None):
    if not 0<=m<M:
        raise ValueError('digest outside range')
    prefix,slot=divmod(m,K)
    high=digits(prefix,37)
    ds=digits(slot,4)+high
    if LO<=sum(COSTS[v] for v in evaluations(ds))<=HI:
        return ds
    if ridge is None:
        ridge=ridges()
    base=evaluations([0]*4+high)
    rank=1
    for t in range((slot+B-1)//B):
        length=min(B,slot-t*B)
        rank+=length-(mask(base,t,ridge)&first_lanes(length)).bit_count()
    for t in range(K//B,q*q):
        bits=mask(base,t,ridge)&~first_lanes(max(0,K-t*B))
        count=bits.bit_count()
        if rank<=count:
            left,right=0,B-1
            while left<right:
                mid=(left+right)//2
                if (bits&first_lanes(mid+1)).bit_count()>=rank:
                    right=mid
                else:
                    left=mid+1
            return digits(t*B+left,4)+high
        rank-=count
    raise AssertionError('spares exhausted')

# Compare each bit in complete tiles against a separate scalar evaluation.
ridge=ridges()
for high,t in [([0]*37,0),(digits(q**35+123456789,37),4321)]:
    base=evaluations([0]*4+high)
    bits=mask(base,t,ridge)
    for j in range(B):
        c0,c1,c2,c3=digits(t*B+j,4)
        block=sum(COSTS[(h+c0+i*(c1+i*(c2+i*c3)))%q] for i,h in enumerate(base))
        assert bool((bits>>(16*j+15))&1)==(LO<=block<=HI)
for m in (0,1,K-1,K,M-1):
    word=repair(m,ridge)
    assert LO<=sum(COSTS[x] for x in evaluations(word))<=HI
# A primary near the end of the range forces a long rank query.
hard=95519294709821768135017286697373963641393332727754035407976130606473603285778
prefix,slot=divmod(hard,K)
assert slot==47280448
assert sum(COSTS[i] for i in evaluations(digits(slot,4)+digits(prefix,37)))==2513
chosen=repair(hard,ridge)
assert sum(d*q**i for i,d in enumerate(chosen[:4]))==47406482
assert sum(COSTS[i] for i in evaluations(chosen))+24==2685
print(int(bad),slack,LO+24,HI+24,15*559-LO-24)
```

## Provenance

[PR #57](https://github.com/MuncleUscles/post-quantum-signatures/pull/57) supplies the row costs, four free coefficients, prefix capacity and rank-based repair. [PR #55](https://github.com/MuncleUscles/post-quantum-signatures/pull/55) supplies the 559-position architecture; [#56](https://github.com/MuncleUscles/post-quantum-signatures/pull/56) formalizes it on the earlier field-symbol table. [A. Prékopa, The discrete moment problem and linear programming (1990)](https://doi.org/10.1016/0166-218X(90)90068-N) gives the finite-support optimization framework. [S. Vigna, Broadword Implementation of Rank/Select Queries (2008)](https://doi.org/10.1007/978-3-540-68552-4_12) develops packed comparison and bit selection. The quartic, the eight extremal witnesses, and the affine-lane arrangement here are specific to #57's encoder. The certificate establishes a combinatorial work bound for this encoder. Signature-security reductions and end-to-end batch timing require separate analysis.
