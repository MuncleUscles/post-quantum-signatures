# A three-use encoder of 256-bit digests on 2,314 chains

Every 256-bit digest can be encoded in **2,314 radix-16 chain coordinates** so that, against any one to three distinct other digests, some digit of the target strictly exceeds every rival at that coordinate. This gives a three-cover-free family in the track's chain-product model. PR 68 achieved 3,136 chains with a Lean-checked polynomial construction. The saving here is 822 chains (26.21%), or 26,304 bytes at 32 bytes per chain element. Together with PR 32 the bounds become $196\le K_3\le2314$. The new encoder only uses digits 0 through 14.

## Two small alphabets

Use eight columns indexed by the even-weight four-bit masks $h$ in increasing order. For $x=0,\ldots,15$ take the word whose digit in column $h$ is $\max(0,(x\mathbin{\mathrm{xor}}h)-2)$. Append eight private words with 14 at one coordinate and 0 elsewhere. Append $(10,0,0,10,10,0,0,10)$ as word 24. Call these 25 words $S$. Against every set of one, two or three distinct rivals each target has a strictly winning coordinate. The exhaustive certificate below checks respectively 600, 6,900 and 50,600 cases. The last row was found by a constraint search. Verification only needs the displayed table rule.

Index $S$ by $\mathbf F_{25}$. For a pair $(u,v)$ in that field, encode the four symbols $u+zv$, $z=0,1,2,3$, using four consecutive words of $S$. Distinct affine functions agree at most once. Thus at least one of the four blocks distinguishes a target from all of at most three rivals. The small table separates it there, including when several rival symbols coincide. This gives a 625-word alphabet $T$ of length 32. It represents the elements $u+sv$ of a quadratic extension $\mathbf F_{625}$ in the basis $1,s$.

## Digest functions on a curve

Take the curve $y^3=x^5+x$ over $\mathbf F_{25}$. Its affine rational points number 65. In fact $x^5+x$ is the trace into $\mathbf F_5$, with five preimages per value. Each of the four nonzero values is a cube in the cyclic group of order 24, giving three choices of $y$ for each such $x$. A zero trace gives just $y=0$. The certificate enumerates the 425 affine $\mathbf F_{625}$ points. Removing the 65 rational points leaves 180 pairs conjugate under coordinatewise 25th power. Use all 65 rational points and one representative from each of the first 56 pairs. The ordering and extension arithmetic appear in the encoder below. The chosen sites account for $65+2\cdot56=177$ geometric points.

Use the 56 monomials $x^iy^j$ with $i\ge0$, $j\in\{0,1,2\}$ and weight $3i+5j\le59$, in increasing order of weight. The weights are distinct and the heaviest monomial is $x^{18}y$ of weight 59. Write the digest in 56 base-25 digits, mapped bijectively to field elements by the coefficient representation below. Since $25^{55}<2^{256}\le2\cdot25^{55}$ the last digit $b$ is 0 or 1. This defines a function $f$ on the curve. Evaluate $f$ at the chosen sites, using $S$ for the 65 rational values and $T$ for the 56 extension values. Append the two digits $(b,1-b)$.

**Zero bound.** A nonzero difference $D=A(x)+B(x)y+C(x)y^2$ of weight at most $w$ has at most $w$ distinct affine geometric zeros. Set $H=x^5+x$ and form the matrix for multiplication by $D$ in the basis $1,y,y^2$ with $y^3=H$. Its columns are $(A,B,C)$, $(CH,A,B)$ and $(BH,CH,A)$. Its determinant is
$$A^3+B^3H+C^3H^2-3ABCH.$$
The nonzero pure terms have mutually different degrees modulo three. If all three are present, the degree of the mixed term is their arithmetic mean, strictly less than their maximum. Thus the determinant is nonzero and has degree $\max(3\deg A,3\deg B+5,3\deg C+10)\le w$, omitting zero coefficients. For fixed $x_0$, every distinct $y_0$ where $D(x_0,y_0)=0$ yields a left-kernel vector $(1,y_0,y_0^2)$ of the specialized matrix, by evaluation of its three columns. These vectors are independent by the Vandermonde determinant. If there are $k$ such values, complete the vectors to an invertible constant row transformation over the algebraic closure. In the first $k$ transformed rows every entry then vanishes at $x_0$. The determinant is divisible by $(x-x_0)^k$. Summing these multiplicities bounds the number of geometric zeros, including on the fibers where $H=0$.

If all rivals have the opposite leading bit to the target, one of the two tag digits wins. Otherwise one difference has weight at most 58, and the others have weight at most 59. The union of their zero sets has at most $58+59+59=176$ points. A difference that vanishes at a degree-two representative also vanishes at its conjugate, since its coefficients are in $\mathbf F_{25}$. If every selected site tied the target with some rival, these zero sets would cover all 177 points. Therefore some site distinguishes the target from *every* rival. Its inner alphabet supplies the single strictly winning coordinate. This proves separation for all allowed tuples, hence also injectivity. The length is $65\cdot8+56\cdot32+2=2314$.

## Prior work and scope

PR 55 previously used a leading-coefficient tag for two uses. Kautz and Singleton give the concatenation principle used on this track in PRs 50 and 68. PRs 23 and 32 supply the three-cover-free model and the lower bound. Colbourn and Chan–Jedwab develop the covering-array and private-symbol methods behind the seed. Matthews studies this Hermitian quotient, including its pole orders. Xing, Niederreiter and Lam construct algebraic-geometry codes with higher-degree evaluation places. Xing also applies algebraic-geometry codes to frameproof coding. The contribution here is the digit-bounded 25-symbol seed, the two inner alphabets and the explicit mixed-degree evaluation and leading-tag parameters that improve the track bound. This research note gives a mathematical proof with an executable finite certificate. It establishes a codebook length bound. PR 68 also gives constant digit sum and a Lean proof; neither is claimed for this encoder.

[PR 23](https://github.com/MuncleUscles/post-quantum-signatures/pull/23) · [PR 32](https://github.com/MuncleUscles/post-quantum-signatures/pull/32) · [PR 50](https://github.com/MuncleUscles/post-quantum-signatures/pull/50) · [PR 55](https://github.com/MuncleUscles/post-quantum-signatures/pull/55) · [PR 68](https://github.com/MuncleUscles/post-quantum-signatures/pull/68) · [Kautz–Singleton](https://doi.org/10.1109/TIT.1964.1053689) · [Colbourn](https://doi.org/10.1007/978-3-319-17729-8_3) · [Chan–Jedwab](https://doi.org/10.1016/j.jcta.2016.12.006) · [Matthews, §2](https://personal.math.vt.edu/gmatthews/quotherm.pdf) · [Xing–Niederreiter–Lam](https://doi.org/10.1109/18.796390) · [Xing on frameproof codes](https://doi.org/10.1109/TIT.2002.804111)

## Reproduction

Run the following standalone Python 3.10+ program. It checks every small-table rivalry, all 195,000 affine pairs, the complete point and orbit enumeration, the monomial packer and all rival sets through size three on 24 boundary and deterministic sample digests. The zero-count proof covers the full digest domain.

```python
from itertools import combinations
from random import Random

# F25 = F5[t]/(t^2-2); integers a+5*b represent a+b*t.
def add25(x, y):
    return (x % 5 + y % 5) % 5 + 5*((x//5 + y//5) % 5)

def mul25(x, y):
    a,b,c,d = x%5,x//5,y%5,y//5
    return (a*c+2*b*d)%5 + 5*((a*d+b*c)%5)

squares = {mul25(x,x) for x in range(25)}
nu = next(x for x in range(1,25) if x not in squares)

# F625 = F25[s]/(s^2-nu); u+25*v represents u+v*s.
def add(x, y):
    return add25(x%25,y%25) + 25*add25(x//25,y//25)

def mul(x, y):
    a,b,c,d = x%25,x//25,y%25,y//25
    return (add25(mul25(a,c),mul25(nu,mul25(b,d)))
            + 25*add25(mul25(a,d),mul25(b,c)))

def power(x,n):
    out = 1
    while n:
        if n%2:
            out = mul(out,x)
        x,n = mul(x,x),n//2
    return out

masks = [h for h in range(16) if h.bit_count()%2 == 0]
seed = [tuple(max(0,(x^h)-2) for h in masks) for x in range(16)]
seed += [tuple(14 if j == i else 0 for j in range(8)) for i in range(8)]
seed += [(10,0,0,10,10,0,0,10)]
def wins(target,rivals):
    return any(x > max(ys,default=0) for x,*ys in zip(target,*rivals))

counts = [0,0,0]
for i,target in enumerate(seed):
    assert wins(target,[])
    masks_against = [sum(1<<j for j,(x,y) in enumerate(zip(target,other)) if x>y)
                     for k,other in enumerate(seed) if k != i]
    for size in (1,2,3):
        for indices in combinations(masks_against,size):
            winning = 255
            for mask in indices:
                winning &= mask
            assert winning
            counts[size-1] += 1
assert counts == [600,6900,50600]

affines = [tuple(add25(k%25,mul25(z,k//25)) for z in range(4)) for k in range(625)]
assert all(sum(a==b for a,b in zip(u,v))<=1 for u,v in combinations(affines,2))
middle = [sum((seed[i] for i in word),()) for word in affines]

cubes = {}
for y in range(625):
    cubes.setdefault(power(y,3),[]).append(y)
points = {(x,y) for x in range(625) for y in cubes.get(add(power(x,5),x),[])}
def conjugate(P):
    return tuple(power(v,25) for v in P)

rational = sorted(P for P in points if conjugate(P)==P)
orbits = sorted(P for P in points if P < conjugate(P))
assert {conjugate(P) for P in points} == points
assert len(points)==425 and len(rational)==65 and len(orbits)==180
assert all(x<25 and y<25 for x,y in rational)
selected = rational + orbits[:56]

terms = sorted((3*i+5*j,i,j) for j in range(3) for i in range(20) if 3*i+5*j<=59)
assert len(terms)==56 and terms[-1]==(59,18,1) and terms[-2][0]==58
M = 1<<256
assert 25**55 < M <= 2*25**55
values = [[mul(power(x,i),power(y,j)) for _,i,j in terms] for x,y in selected]

def encode(message):
    if not 0 <= message < M:
        raise ValueError('digest must fit 256 bits')
    coeff = []
    for _ in terms:
        message,a = divmod(message,25)
        coeff.append(a)
    out = []
    for k,row in enumerate(values):
        v = 0
        for a,b in zip(coeff,row):
            v = add(v,mul(a,b))
        out.extend(seed[v] if k<len(rational) else middle[v])
    return tuple(out+[coeff[-1],1-coeff[-1]])

rng = Random(2314)
inputs = [0,1,24,25,25**55-1,25**55,25**55+1,M-1]
inputs += [rng.randrange(M) for _ in range(16)]
words = [encode(n) for n in inputs]
assert len(set(words))==len(words) and all(len(w)==2314 and min(w)>=0 and max(w)<=14 for w in words)
for i,target in enumerate(words):
    others = words[:i]+words[i+1:]
    for size in (1,2,3):
        for group in combinations(others,size):
            assert wins(target,group)
print('seed cases:',counts,'affine pairs:',625*624//2,'points:',len(rational),len(orbits))
print('basis size:',len(terms),'coordinates:',len(words[0]))
```
