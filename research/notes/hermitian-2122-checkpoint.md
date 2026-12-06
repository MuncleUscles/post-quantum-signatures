# A fully specified three-use encoder on 2,122 chains

A deterministic encoder maps every 256-bit digest to 2,122 radix-16 chain coordinates. Against any one, two or three distinct rival messages, the target strictly exceeds all rivals in at least one coordinate. This saves 192 coordinates (8.30%) against the 2,314-coordinate executable construction in [PR 71](https://github.com/MuncleUscles/post-quantum-signatures/pull/71). Albert’s [PR 70](https://github.com/MuncleUscles/post-quantum-signatures/pull/70) gives a stronger 1,118-coordinate existence bound and a 1,484-coordinate family with an unspecified good key. With 32-byte chain elements the payload decreases from 74,048 to 67,904 bytes. Encoding requires 145 evaluations of the Hermitian function after fixing the sites. Digit sums can vary by message, so this length comparison alone does not determine signing or verification hash counts. The proof concerns the zero-error chain-product codebook. A full cryptographic construction and Lean verification remain open for this encoder.

## Construction

Use the Hermitian curve $y^5+y=x^6$ over $F=\mathbb F_{25}$. For weight $m$, write $L_m$ for the functions spanned by $x^iy^j$ with $i\ge0$, $0\le j<5$ and $5i+6j\le m$. These monomials form a basis, and products from $L_m$ and $L_n$ lie in $L_{m+n}$. The standard one-point Hermitian basis and product property follow from pole orders 5 and 6 at the unique point at infinity. See [Hermitian-Lifted Codes, §2](https://personal.math.vt.edu/gmatthews/Hermitian_lifted.pdf).

Order the basis by weight, which has no ties. There are 56 terms through weight 65, including 55 through weight 64. Write the digest in base 25 using 56 digits. With the integer-to-field bijection in the code below, use the digits as coefficients of $f\in L_{65}$. The coefficient $b$ of the last monomial is 0 or 1 because $25^{55}<2^{256}\le2\cdot25^{55}$.

Evaluate at all 125 affine $F$-rational points and the 20 explicit cubic places selected by the certificate. For each rational symbol use the eight-digit, 25-symbol inner code of PR 71. A cubic symbol is a triple $(u,v,w)$ of elements of $F$. For its inner code, evaluate $u+vz+wz^2$ at the seven distinct field elements encoded as integers 0 through 6 and apply the same eight-digit code to each evaluation. For up to three distinct rival cubic symbols, each rival can match on at most two of the seven positions. At least one evaluation then gives a target symbol different from all rivals. The inner code distinguishes the target even when some rivals coincide. The cubic symbol therefore costs 56 coordinates. Append the two digits $(b,1-b)$. Total length is $125\cdot8+20\cdot56+2=2122$.

## Proof of separation

If every rival has the opposite leading bit, one appended digit wins. Otherwise at least one difference between the target and a rival lies in $L_{64}$, and each other difference lies in $L_{65}$. Their product is a nonzero function in $L_{194}$, since distinct coefficient vectors give distinct functions and the curve’s function field has no zero divisors. This applies also to one or two rivals.

The certificate computes the evaluation map on all 185 basis functions in $L_{194}$. The rational places supply 125 rows over $F$ and the cubic places supply 60 rows using a residue-field basis. The resulting square matrix has rank 185. Thus some selected place has nonzero product, and the target differs from every rival at that place. Its inner code supplies the winning digit.

Xing’s frameproof criterion already uses the vanishing of the kernel of evaluation on a product space. Randriambololona develops its relation to intersecting codes. Here the leading tag allows weight 194 in place of 195. The finite specialization combines 125 degree-one places and 20 degree-three places, with a square nonsingular evaluation matrix and different inner-code costs. The 25-symbol seed and binary tag come from PR 71, which builds on the concatenation in PR 68 and the tag in PR 55. Xing, Niederreiter and Lam developed higher-degree-place concatenation. The defined field representation, site choice, matrix and resulting 2,122-coordinate encoder are the finite contribution. [Xing (2002)](https://doi.org/10.1109/TIT.2002.804111) · [Randriambololona](https://arxiv.org/abs/1010.5764) · [Xing, Niederreiter and Lam](https://doi.org/10.1109/18.796390) · [PR 68](https://github.com/MuncleUscles/post-quantum-signatures/pull/68) · [PR 55](https://github.com/MuncleUscles/post-quantum-signatures/pull/55).

## Reproduce

Run the following standalone certificate with Python 3.10+ and assertions enabled. It constructs the field and the sites, checks the 185-dimensional matrix, and repeats the computation with schoolbook extension-field multiplication and a 370-dimensional matrix over the prime field. It exhausts the small innermost code and runs 9,520 designated three-rival comparisons on 17 full-size sample encodings. The algebraic proof provides coverage for the full input domain. The local run passed all checks.

```python
"""Finite check for full Hermitian curve over F_25 and degree-three sites."""
from collections import defaultdict

def add25(x,y):
    return (x%5+y%5)%5+5*((x//5+y//5)%5)
def mul25(x,y):
    a,b,c,d=x%5,x//5,y%5,y//5
    return (a*c+2*b*d)%5+5*((a*d+b*c)%5)
A=[[add25(i,j) for j in range(25)] for i in range(25)]
M=[[mul25(i,j) for j in range(25)] for i in range(25)]
neg=[next(j for j in range(25) if A[i][j]==0) for i in range(25)]
inv=[0]+[next(j for j in range(1,25) if M[i][j]==1) for i in range(1,25)]
c=next(c for c in range(1,25) if all(A[A[M[M[x][x]][x]][x]][c] for x in range(25)))
digits=[(x%25,x//25%25,x//625) for x in range(15625)]
def add(x,y):
    a,b,c=digits[x];d,e,f=digits[y]
    return A[a][d]+25*A[b][e]+625*A[c][f]
def mul(x,y):
    a,b,d=digits[x];e,f,g=digits[y]
    h=A[M[b][g]][M[d][f]]
    k=M[d][g]
    low=A[M[a][e]][M[neg[c]][h]]
    mid=A[A[M[a][f]][M[b][e]]][A[neg[h]][M[neg[c]][k]]]
    high=A[A[M[a][g]][M[b][f]]][A[M[d][e]][neg[k]]]
    return low+25*mid+625*high
def exp(x,k):
    p=1
    while k:
        if k%2:p=mul(x,p)
        x=mul(x,x);k//=2
    return p
fibers=defaultdict(list)
for y in range(15625):fibers[add(exp(y,5),y)].append(y)
points=sorted((x,y) for x in range(15625) for y in fibers[exp(x,6)])
def frob(p):return exp(p[0],25),exp(p[1],25)
rational=[p for p in points if p==frob(p)]
cubic=[p for p in points if p<min(frob(p),frob(frob(p)))]
assert len(rational)==125
def terms(w):
    return sorted((5*i+6*j,i,j) for j in range(5) for i in range(w//5+1) if 5*i+6*j<=w)
basis=terms(194)
assert len(terms(65))==56 and len(terms(64))==55 and len(basis)==185
def evaluation(p):
    x,y=p
    xx=[1]; yy=[1]
    for _ in range(38):xx.append(mul(xx[-1],x))
    for _ in range(4):yy.append(mul(yy[-1],y))
    return [mul(xx[i],yy[j]) for _,i,j in basis]
B={}
def enroll(row):
    for pivot in sorted(B):
        if row[pivot]:
            table=M[neg[row[pivot]]]
            row=[A[x][table[y]] for x,y in zip(row,B[pivot])]
    if any(row):
        pivot=next(i for i,v in enumerate(row) if v)
        B[pivot]=[M[inv[row[pivot]]][v] for v in row]
        return True
    return False
for p in rational: assert enroll(evaluation(p))
chosen=[]
for p in cubic:
    v=evaluation(p);old=dict(B)
    if all(enroll([digits[z][i] for z in v]) for i in range(3)):chosen.append(p)
    else:B=old
    if len(B)==len(basis):break
print("c",c,"points",len(points),"cubic",len(cubic),"rank",len(B),"chosen",len(chosen),chosen,flush=True)
assert len(B)==185 and len(chosen)==20
# Recompute the same matrix in coordinates over F5, with schoolbook multiplication.
def slowmul(x,y):
    cc=[0]*5
    for i,a in enumerate(digits[x]):
        for j,b in enumerate(digits[y]):cc[i+j]=A[cc[i+j]][M[a][b]]
    for i in [4,3]:
        cc[i-2]=A[cc[i-2]][neg[cc[i]]]
        cc[i-3]=A[cc[i-3]][neg[cc[i]]]
    return cc[0]+25*cc[1]+625*cc[2]
assert c==1
mul=slowmul
def check_rank_mod5(matrix):
    rank=0
    for j in range(len(matrix[0])):
        k=next((k for k in range(rank,len(matrix)) if matrix[k][j]),None)
        if k is None:continue
        matrix[rank],matrix[k]=matrix[k],matrix[rank]
        pivot=matrix[rank]
        invpow=pow(pivot[j],-1,5)
        for k in range(rank+1,len(matrix)):
            factor=matrix[k][j]*invpow%5
            if factor:
                matrix[k]=[(x-factor*y)%5 for x,y in zip(matrix[k],pivot)]
        rank+=1
    return rank
matrix=[]
for p in rational+chosen:
    assert exp(p[0],6)==add(exp(p[1],5),p[1])
    v=evaluation(p)
    for k in range(1 if p in rational else 3):
        q=[digits[z][k] for z in v]
        matrix.append([v for t in q for v in (t%5,(2*(t//5))%5)])
        matrix.append([v for t in q for v in (t//5,t%5)])
assert len(matrix)==len(matrix[0])==370
assert check_rank_mod5(matrix)==370
assert 25**55 < 2**256 <= 2*25**55
print("Independent F5 matrix: rank 370 of 370.")
from itertools import combinations
from random import Random
masks=[h for h in range(16) if h.bit_count()%2==0]
seed=[tuple(max(0,(x^h)-2) for h in masks) for x in range(16)]
seed += [tuple(14 if j==i else 0 for j in range(8)) for i in range(8)]
seed += [(10,0,0,10,10,0,0,10)]
for i,t in enumerate(seed):
    bits=[sum(1<<j for j,(a,b) in enumerate(zip(t,u)) if a>b) for k,u in enumerate(seed) if i!=k]
    assert all(a&b&d for a,b,d in combinations(bits,3))
def inner(q):
    u,v,w=digits[q]
    return tuple(d for z in range(7) for d in seed[A[u][M[z][A[v][M[z][w]]]]])
# Every distinct pair of cubic symbols has a nonzero quadratic difference.
# Test all 15,624 differences without enumerating every pair of symbols.
assert max(sum(A[u][M[z][A[v][M[z][w]]]]==0 for z in range(7))
           for u,v,w in digits[1:])==2
message_terms=terms(65)
assert message_terms==basis[:56]
sites=rational+chosen
evrows=[evaluation(p)[:56] for p in sites]
def encode(n):
    if not 0<=n<2**256:raise ValueError("outside digest range")
    coeff=[]
    for _ in message_terms:
        n,z=divmod(n,25)
        coeff.append(z)
    word=[]
    for i,ev in enumerate(evrows):
        z=0
        for a,b in zip(coeff,ev):z=add(z,mul(a,b))
        word.extend(seed[z] if i<125 else inner(z))
    return tuple(word+[coeff[-1],1-coeff[-1]])
rng=Random(2122)
inputs=[0,1,25**55-1,25**55,2**256-1]+[rng.randrange(2**256) for _ in range(12)]
words=[encode(n) for n in inputs]
assert all(len(w)==2122 and max(w)<=14 and min(w)>=0 for w in words)
for i,t in enumerate(words):
    bits=[sum(1<<j for j,(a,b) in enumerate(zip(t,u)) if a>b) for k,u in enumerate(words) if i!=k]
    assert all(a&b&d for a,b,d in combinations(bits,3))
print("Sampled 17 complete digest encodings and all 9,520 designated triple rivalries.")
```
