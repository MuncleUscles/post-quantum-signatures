# Average verifier work of 2^256 incomparable codewords on 66 sixteen-position chains is at least 441.87206

## Result

pr-17 left an explicit gap on this track. In pr-7's model, a deterministic injective incomparable encoding of exactly M = 2^256 digests into [16]^66 has a least possible average verifier work somewhere in [441.854031 (LYM), 441.873671 (pr-17's two-layer Clements-Lindström encoder)]. pr-14 also listed averaging below 442 for exactly 2^256 as unsettled. This note proves:

> **Theorem.** Every antichain A ⊆ [16]^66 with |A| = 2^256 has (1/|A|) Σ_{x∈A} vcost(x) ≥ 441.87206.

The gap shrinks from 0.019640 to **0.001602** steps, about 12× smaller. So:

- pr-17's encoder is optimal to within 0.0016 steps among *all* deterministic injective encodings, flat or not.
- No encoding saves more than 0.128 verifier steps per signature over pr-7/pr-16's constant-442 layer encoding. That is ≤ 0.029% of verifier hashing, or about 0.13·N chain hashes when a proof system verifies N signatures. Fixed-cost single-layer encodings lose essentially nothing on average.

## Notation

- x ∈ {0..15}^66 in the product order, with rank r(x) = Σx_i and vcost(x) = 990 − r(x).
- L_i is layer i and N_i = |L_i|. Rank 548 is cost 442. N_549 < M ≤ N_548, and D = N_548 − M.
- sh_i(m) is the lower-shadow size of the first m elements of L_i in ascending lex order, and e_i(m) = sh_i(m) − m.
- **Clements–Lindström (1969):** |∇S| ≥ sh_i(|S|) for all S ⊆ L_i, and sh_i is nondecreasing. sh_i is computed exactly: the shadow of an initial segment is the initial segment ending at its last element with the last positive coordinate decreased.
- **LYM for chain products** (Hsieh–Kleitman 1973; Harper 1974; Lean-verified in pr-14): Σ_{x∈B} 1/N_{r(x)} ≤ 1 for every antichain B.

## Proof

Let a_i = |A∩L_i|. Define the occupancy sets O_i = (A∩L_i) ∪ ∇O_{i+1}, working down from the top layer. The union is disjoint because A is an antichain. Set u = |O_549|, v = |O_550| and s' = |∇O_551| ≤ v.

1. **Layers 549 and 550, exact.** a_550 = v − s', and a_549 ≤ u − sh_550(v).
2. **Layers ≥ 551, by LYM.** The set (A∩L_{≥551}) ∪ (L_550∖∇O_551) is an antichain, so s' ≥ N_550 Σ_{j≥551} a_j/N_j. Let X' = s' − Σ_{j≥551} a_j, so 0 ≤ X' ≤ v. Then Σ_{j≥551}(j−550)a_j ≤ λ'X', with λ' = max_{j≥551}(j−550)/(N_550/N_j − 1) = 24.8368…
3. **Layers ≤ 548, by LYM.** The set (A∩L_{≤548}) ∪ ∇O_549 is an antichain with |∇O_549| ≥ sh_549(u). So Σ_{j≤548} a_j N_548/N_j ≤ N_548 − sh_549(u). The extra cost Σ_{j≤548}(548−j)a_j is at least λ_low·max(0, Σ_{j≤548} a_j − N_548 + sh_549(u)), with λ_low = min_{j<548, N_j>N_548}(548−j)/(1 − N_548/N_j) = 27.3032…
4. **Combine.** Write Σvcost = 442M − Σ_{j≥549}(j−548)a_j + Σ_{j≤548}(548−j)a_j. Insert steps 1–3; the bound is nonincreasing in a_549. This gives

   Σvcost − 442M ≥ Φ(u,v) = min_{0≤X≤v} [ −u + e_550(v) − v − (λ'−2)X + λ_low·max(0, e_549(u) + e_550(v) + X − D) ].

**Certification.** Φ is nonincreasing in u and v and nondecreasing in e_549 and e_550. On a block [u_1,u_2]×[v_1,v_2] it is therefore bounded below by its value at u_2, v_2, e_549 = sh_549(u_1) − u_2 and e_550 = sh_550(v_1) − v_2.

The script below covers both axes with about 10^5 blocks each: uniform, geometric near 0, and fine near the minimiser. For each v-block it minimises exactly over all u-blocks with sorted prefix, suffix and range-minimum queries on the three linear pieces of the inner minimum. It uses integers only. λ'−2 is rounded up and λ_low down, which keeps the bound valid. The minimum is 442 − 0.127931, and the binding block is v ≈ u ≈ 0.00538·M.

**Checks in the script:**
- brute-force validation of the shadow formula and of Clements–Lindström minimality on small grids;
- the bound never exceeds the exact optimum on [3]^6, [4]^5 and [3]^7 instances, where the exact optimum comes from dynamic programming over compressed layer profiles;
- reproduction of pr-17's 441.873670836, which saturates layer 548 exactly (e_549(u_0) = D).

## Results

| bound | average verifier steps |
|---|---|
| LYM (pr-14/pr-17) | 441.854031 |
| exact layer 549 only + LYM | 441.863807 |
| **this note (exact 549 and 550 + LYM)** | **441.872069** |
| pr-17 two-layer encoder | 441.873671 |
| constant layer (pr-7, pr-16) | 442 |

## New vs prior work

**New:** the mixed exact-shadow/LYM occupancy inequality Φ, its certification at (256,16,66), and the bound itself. No track record improves the lower side. Open PR #18 machine-checks the upper side (< 442) and is complementary.

**Not new:**
- Clements–Lindström;
- LYM for chain products (pr-14, used on paper rather than imported);
- the two-layer encoder and its value (pr-17).

For the Boolean lattice, the Flat Antichain Theorem (Lieby 1999/2004; Kisvölcsey 2006) would settle the analogous question. An analogue for [16]^66 would make pr-17's encoder exactly optimal. I found none for chain products with w > 2, where Boolean-lattice behaviour is known to fail for related problems (arXiv:1703.05427).

## Limitations

- **Combinatorial only.** The bound covers deterministic injective encodings counted in forward chain steps. It says nothing about security, encoder or ranking cost, randomized or colliding encodings (ePrint 2025/889, target sum with retries), or timings.
- **Computer-assisted, not Lean-checked.** The inequality is proved above. Its minimisation is certified by the integer-only script. Clements–Lindström and LYM are applied on paper, and the shadow formula is brute-force checked only on small grids.
- **The gap is not closed.** 0.001602 steps remain. This two-exact-layer relaxation cannot certify more than about 441.87207. Closing the gap needs more exact layers or a chain-product flat antichain theorem.
- **One parameter point.** Only (256,16,66) is computed, although the argument applies whenever M lies strictly between two layer sizes above the middle.

## Reproduce

Save the block below as `avgcost_lb.py` and run `python3 avgcost_lb.py`. It needs Python ≥ 3.8, no packages, and takes about 1 minute. The last line printed is `certified lower bound on the average verifier cost: 441.872069354`.

```python
import itertools as I,functools,bisect
from fractions import Fraction as F
class G:
 def __init__(s,w,k):
  s.w,s.k=w,k
  @functools.lru_cache(None)
  def N(k,r):
   if r<0 or r>k*(w-1):return 0
   return 1 if k==0 else sum(N(k-1,r-v) for v in range(min(w-1,r)+1))
  s.N=N
 def unrank(s,r,i):
  x=[]
  for j in range(s.k):
   for v in range(s.w):
    b=s.N(s.k-j-1,r-v)
    if i<b:break
    i-=b
   x.append(v);r-=v
  return x
 def rank(s,x):
  r=sum(x);i=0
  for j,v in enumerate(x):
   i+=sum(s.N(s.k-j-1,r-u) for u in range(v));r-=v
  return i
 def sh(s,r,m):# |lower shadow| of first m elements of layer r, ascending lex
  if m==0:return 0
  x=s.unrank(r,m-1);j=max(t for t in range(s.k) if x[t]);x[j]-=1
  return s.rank(x)+1
def lams(N,c0,R):
 lp=max(F(j-c0-2)/(F(N(c0+2),N(j))-1) for j in range(c0+3,R+1))
 l=[F(c0-j)/(1-F(N(c0),N(j))) for j in range(c0) if N(j)>N(c0)]
 return lp,(min(l) if l else F(10**9))
def bound(g,M,c0,R,U,V,SC=10**9):# certified min of Phi over blocks; returns lower bound on total cost
 N=lambda r:g.N(g.k,r);D=N(c0)-M;lp,ll=lams(N,c0,R)
 c1=-(-(lp-2)*SC//1);c2=ll*SC//1;assert c2>c1
 S=[g.sh(c0+1,u) for u in U];B=sorted((S[i]-U[i+1],U[i+1]) for i in range(len(U)-1))
 E=[b[0] for b in B];H=[b[1] for b in B];n=len(E);pm=list(I.accumulate(H,max))
 vb=[c1*E[i]-SC*H[i] for i in range(n)];sm=[c2*E[i]-SC*H[i] for i in range(n)]
 for i in range(n-2,-1,-1):sm[i]=min(sm[i],sm[i+1])
 st=[vb]
 while 2**len(st)<=n:p=st[-1];h=2**(len(st)-1);st.append([min(p[i],p[i+h]) for i in range(n-2*h+1)])
 def rmin(a,b):k=(b-a).bit_length()-1;return min(st[k][a],st[k][b-2**k])
 T=[g.sh(c0+2,v) for v in V];best=None
 for i in range(len(V)-1):
  vh=V[i+1];p=T[i]-vh;th=D-p;ia=bisect.bisect_right(E,th-vh);ib=bisect.bisect_right(E,th);c=[]
  if ia:c.append(-SC*pm[ia-1]-c1*vh)
  if ib>ia:c.append(rmin(ia,ib)-c1*th)
  if ib<n:c.append(sm[ib]-c2*th)
  x=min(c)+SC*(p-vh);best=x if best is None else min(best,x)
 return (R-c0)*M+F(best,SC)
def exact(g,M,R):# exact optimum via DP over compressed layer profiles
 d={(0,0):0}
 for i in range(R,-1,-1):
  nd={}
  for (u,c),t in d.items():
   b=g.sh(i+1,u) if i<R else 0
   for ui in range(b,g.N(g.k,i)+1):
    a=ui-b
    if c+a>M:break
    k=(ui,c+a);v=t+a*(R-i)
    if k not in nd or v<nd[k]:nd[k]=v
  d=nd
 return min(v for (u,c),v in d.items() if c==M)
for w,k in [(2,5),(3,4),(4,3),(5,3)]:# shadow formula + Clements-Lindstrom minimality, brute force
 g=G(w,k);P=list(I.product(range(w),repeat=k))
 for r in range(1,k*(w-1)+1):
  L=sorted(p for p in P if sum(p)==r);S=set()
  for m,x in enumerate(L,1):
   S|={x[:i]+(x[i]-1,)+x[i+1:] for i in range(k) if x[i]}
   assert len(S)==g.sh(r,m)
   if len(L)<=10:assert len(S)==min(len({c[:i]+(c[i]-1,)+c[i+1:] for c in C for i in range(k) if c[i]}) for C in I.combinations(L,m))
print("shadow checks OK")
for w,k,M in [(3,6,70),(3,6,127),(4,5,100),(3,7,300)]:# bound <= exact optimum on small grids
 g=G(w,k);R=k*(w-1);c0=max(i for i in range(R//2,R+1) if g.N(k,i)>=M)
 U=list(range(g.N(k,c0+1)+1));V=list(range(g.N(k,c0+2)+1));lb=bound(g,M,c0,R,U,V);ex=exact(g,M,R)
 assert lb<=ex;print("[%d]^%d M=%d exact %d bound %.3f"%(w,k,M,ex,lb))
g=G(16,66);M=2**256;N=lambda r:g.N(66,r);D=N(548)-M;lo,hi=0,N(549)
while lo<hi:
 m=(lo+hi+1)//2
 if g.sh(549,m)-m<=D:lo=m
 else:hi=m-1
print("pr-17 two-layer average %.9f, e(u0)-D=%d"%(442-lo/M,g.sh(549,lo)-lo-D))
def pts(top):
 p={0,top}|{2**j for j in range(1,256)}|{i*M//10**5 for i in range(20001)}|{i*M//10**4 for i in range(2000,9700)}|{i*M//10**7 for i in range(40000,80001)}
 x=1e-9
 while x<.2:p.add(int(x*M));x*=1.001
 return sorted(q for q in p if q<=top)
lb=bound(g,M,548,990,pts(N(549)),pts(N(550)))
print("certified lower bound on the average verifier cost: %.9f"%(lb/M))
```
