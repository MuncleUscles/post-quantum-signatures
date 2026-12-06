# How many hash lanes does a fixed chain assignment cost?

To cover all 256-bit digests with 68 chains of 15 steps, a verifier that always runs a given chain on the same lane needs at least **65 lanes** to guarantee 14 rounds. With 64 lanes it falls short even after optimizing both the assignment and the encoder. In the freely migratable model of [PR 24](https://github.com/MuncleUscles/post-quantum-signatures/pull/24), 29 lanes suffice for that deadline and 28 fail. Conversely, fixing 29 lanes gives an exact worst-case latency of 25 rounds under static assignment.

## Model and theorem

A codeword is a vector of remaining work in $\{0,\dots,m\}^k$. Different messages require pairwise incomparable vectors. Before seeing the message, assign each chain to one of $p\ge1$ identical serial lanes. Each lane performs one forward hash per round and its assigned chains may run in any order. Every chain starts ready. For lane groups $G_1,\ldots,G_p$, an encoding meets deadline $T$ precisely when every word satisfies $\sum_{i\in G_j}x_i\le T$ for every lane. Empty lanes are allowed.

Let $A_n(r)=[z^r](1+z+\cdots+z^m)^n$ and $F_n(z)=\sum_{0\le r\le T}A_n(r)z^r$, with $A_0(0)=1$. Write $k=pq+s$, $0\le s<p$. The largest possible message count over **all fixed assignments and all incomparable codes** is

$$
\max_r [z^r] F_q(z)^{p-s} F_{q+1}(z)^s.
$$

An assignment whose lane sizes differ by at most one achieves this bound. Balancing increases or preserves every rank count. Individual coefficients can tie. One attaining encoder selects distinct words of the maximizing total rank; standard suffix counting implements enumeration. The maximizing rank depends on the deadline, and need not be the middle rank of the unconstrained box.

## Why a single rank is optimal for a given assignment

One lane with $n$ assigned chains has the product-of-chains order truncated after rank $T$. A chain is normal and rank-log-concave. Harper’s product theorem preserves these properties under Cartesian product. Here normality means that between successive ranks the fraction occupied by any subset is at most the fraction occupied by its upper shadow. Keeping all ranks through T retains every adjacent pair below the cutoff, so the same inequalities hold there. Truncation also preserves log-concavity of the rank counts on their support. Each lane poset, and hence their product, is normal and rank-log-concave. The LYM inequality for a normal poset bounds any antichain by its largest rank, and that rank is an antichain. Thus for lane sizes $n_j$ the exact width is the largest coefficient of $\prod_j F_{n_j}$. Empty groups and zero endpoints give singleton factors.

## Why balancing the lane sizes is optimal

Consider sizes $a+1,b$ with $a\ge b+1$. Move one distinguished chain from the first group to the second. Before assigning its digit $d\in[0,m]$, let the other groups of $a$ and $b$ chains have loads $x,y$. If either background load exceeds $T$, both assignments fail. Otherwise the gain in admissibility is

$$
D(x,y,d)=\mathbf1_{y+d\le T}-\mathbf1_{x+d\le T}.
$$

At fixed $d$ and total rank, pair $(x,y)$ with $(y,x)$. The diagonal contributes zero. For $x>y$, the pair contributes
$D(x,y,d) [A_a(x)A_b(y)-A_a(y)A_b(x)]$. The first factor is nonnegative. For the second use $A_a=A_b*A_{a-b}$ and extend each sequence by zero outside its support. It suffices for each $j\ge0$ to show $A_b(x-j)A_b(y)\ge A_b(y-j)A_b(x)$. When the right side is positive, both inside indices lie in the positive interval. Log-concavity makes the successive ratios $A_b(u)/A_b(u-1)$ nonincreasing. Multiplying the $j$ ratios ending at $y$ and at $x$ gives the stated inequality. A zero right side is immediate; $j=0$ gives equality. Summing against the nonnegative weights $A_{a-b}(j)$ proves the pair contributes nonnegatively.

Thus $F_a F_{b+1}-F_{a+1}F_b$ has nonnegative coefficients. Multiplication by the other lane polynomials preserves the order. Each move strictly reduces the sum of squared group sizes, so iteration proves the theorem for all fixed partitions.

## Exact thresholds

All rows use 256-bit digests and equal length-15 endpoints. Counts below are taken over a single signature. The freely migratable figures use PR 24’s slot model.

| Chains | Fixed lanes | Minimum rounds | Minimum rounds with migration |
|---:|---:|---:|---:|
| 66 | 28 | 33 | 16 |
| 68 | 28 | 25 | 15 |
| 68 | 29 | 25 | 14 |
| 68 | 34 | 21 | 14 |

At $k=68,T=14$, the best fixed 64-lane assignment has width **88600686096841064928679925186310120987031739957058347210249137891310608384224** (rank 457). With 65 lanes the width is **164459441518321063526707683351068470476856389555437463046823688927899031911140** (rank 462). The threshold $2^{256}$ lies strictly between these counts. The optimal 65-lane split uses three pairs and 62 singletons. Assignments can leave a new lane idle, and allowing an extra round preserves feasible words. Adjacent failures and successes therefore establish the minima. For 68 chains, allowing 15 rounds lowers the fixed-lane minimum to 58; allowing 16 lowers it to 56.

## Reproduce

The script checks each reported boundary by ordinary convolution and an independent inclusion–exclusion calculation packed into an integer with enough room to avoid carries. It also compares every rank against every sorted partition in 2,745 small fixtures, with 132 independent maximum-matching computations of the antichain width.

```python
from functools import cache
from itertools import product
from math import comb, prod

def conv(a, b):
    c = [0] * (len(a) + len(b) - 1)
    for i, x in enumerate(a):
        for j, y in enumerate(b):
            c[i + j] += x*y
    return c

@cache
def group(n, m, t):
    a = [1]
    for _ in range(n):
        a = conv(a, [1]*(m+1))[:t+1]
    return a

def ranks(sizes, m, t):
    a = [1]
    for n in sizes:
        a = conv(a, group(n, m, t))
    return a

def split(k, p):
    b, s = divmod(k, p)
    return [b]*(p-s) + [b+1]*s

def coefficient(n, m, j):
    if n == 0:
        return int(j == 0)
    return sum((-1)**i * comb(n,i) * comb(j-i*(m+1)+n-1,n-1)
               for i in range(min(n,j//(m+1))+1))

def certify(k, m, p, t):
    sizes = split(k,p)
    a = ranks(sizes,m,t)
    bits = ((m+1)**k).bit_length()
    # Independent enumeration of every rank by carry-free integer products.
    def word(n):
        return sum(coefficient(n,m,j) << (bits*j) for j in range(min(t,n*m)+1))
    packed = prod(word(n) for n in sizes)
    assert sum(x << (i*bits) for i,x in enumerate(a)) == packed
    return max(a), a.index(max(a))

target = 2**256
for k,p,t in [(66,28,33),(68,28,25),(68,29,25),(68,34,21),(68,67,14)]:
    lo, hi = certify(k,15,p,t-1), certify(k,15,p,t)
    assert lo[0] < target <= hi[0]
    print('deadline', k,p,t,lo,hi)
for k,t,p in [(66,15,65),(68,14,65),(68,15,58),(68,16,56)]:
    lo, hi = certify(k,15,p-1,t), certify(k,15,p,t)
    assert lo[0] < target <= hi[0]
    print('lanes', k,t,p,lo,hi)

def parts(n,k,lo=0):
    if k == 1:
        if n >= lo: yield [n]
        return
    for x in range(lo,n//k+1):
        for tail in parts(n-x,k-1,x): yield [x]+tail

def dilworth(sizes,m,t):
    # Width from maximum matching in the strict comparability graph.
    groups = [(sum(sizes[:i]),sum(sizes[:i+1])) for i in range(len(sizes))]
    pts = [x for x in product(range(m+1),repeat=sum(sizes))
           if all(sum(x[a:b]) <= t for a,b in groups)]
    adj = [[j for j,y in enumerate(pts) if x!=y and all(a<=b for a,b in zip(x,y))]
           for x in pts]
    matched = {}
    def augment(i,seen):
        for j in adj[i]:
            if j in seen: continue
            seen.add(j)
            if j not in matched or augment(matched[j],seen):
                matched[j]=i
                return True
        return False
    return len(pts)-sum(augment(i,set()) for i in range(len(pts)))

comparisons = widths = 0
for k,p,m,t in product(range(1,9),range(1,6),range(1,4),range(1,6)):
    best = ranks(split(k,p),m,t)
    for sizes in parts(k,p):
        a = ranks(sizes,m,t)
        assert len(a)<=len(best) and all(x<=y for x,y in zip(a,best))
        comparisons+=1
        if k<=4 and p<=3 and m<=2 and t<=3:
            assert max(a)==dilworth(sizes,m,t)
            widths+=1
print('partition comparisons',comparisons,'independent widths',widths)
```

## Sources and scope

Harper’s product theorem and the normal-poset LYM inequality are classical. The contribution applies them to truncated lane groups, proves the balancing inequality for these groups, and computes the exact hardware-model cutoffs. Further distinctions such as digest-dependent whole-chain placement, SIMD lockstep without lane refill, migration overhead, and heterogeneous endpoints require separate models. The note counts hash rounds. It supplies neither a throughput benchmark nor a cryptographic security reduction.

- [Madiman, Wang and Woo, Majorization and Rényi entropy inequalities via Sperner theory](https://arxiv.org/abs/1712.00913)
- [Zhang, Cui and Yu, Revisiting the Constant-sum Winternitz One-time Signature](https://eprint.iacr.org/2023/850)
- [Track PR 14, LYM for products of chains](https://github.com/MuncleUscles/post-quantum-signatures/pull/14)
- [Track PR 24, exact deadlines with interchangeable lanes](https://github.com/MuncleUscles/post-quantum-signatures/pull/24)
