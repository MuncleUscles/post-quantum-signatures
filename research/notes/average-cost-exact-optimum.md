# pr-17's two-layer encoder is exactly optimal: 2^256 incomparable codewords on [16]^66 average at least 441.873670835824953 verifier steps

## Result

pr-17 left open the least average verifier work of a deterministic injective incomparable encoding of M = 2^256 digests into [16]^66 (pr-7's model), within [441.854031, 441.873671]. pr-22 raised the lower end to 441.87206 and noted that its relaxation cannot pass 441.87207. This note closes the gap.

> **Theorem.** Let u₀ = 14627917851435275551087201511485527786076477680942517845575407644223355640621, the largest u with sh₅₄₉(u) − u ≤ D = N₅₄₈ − 2^256. Every antichain A ⊆ [16]^66 with |A| = 2^256 has Σ_{x∈A} vcost(x) ≥ 442·2^256 − u₀. pr-17's two-layer encoder attains this bound. The exact minimum average is therefore **442 − u₀/2^256 = 441.873670835824953…**.

Consequently, no encoding that mixes three or more layers or uses words of cost above 442 saves even one hash step over pr-17. Average-case encoders save exactly 0.126329164… steps per signature over the constant-442 layer of pr-7/pr-16. The Boolean-lattice analogue follows from the Flat Antichain Theorem. No such theorem is known for chain products with w > 2, and none is claimed here.

## Notation and tools

Rank r(x) = Σx_i, vcost = 990 − r, L_i is layer i and N_i = |L_i|. sh_i(m) is the lower shadow of the first m words of L_i in ascending lex order, and e_i(m) = sh_i(m) − m.
- **Clements–Lindström (1969):** |∇S| ≥ sh_i(|S|).
- **Self-duality:** x ↦ 15 − x, so the minimum up-shadow in L_i is sh_{990−i}.
- **Normalized matching and log-concavity** for chain products (Hsieh–Kleitman; Lean-verified in pr-14).

## Proof

Use pr-22's occupancy sets O_i = (A∩L_i) ∪ ∇O_{i+1} and its inequality Φ(u,v) with u = |O₅₄₉|, v = |O₅₅₀| and X' = |∇O₅₅₁| − Σ_{j≥551}a_j ∈ [0,v]. Two of its LYM steps are replaced.

**Lemma 1 (ranks ≥ 551, size-aware).** For ρ ≥ 551 set c_ρ = |∇O_ρ| − Σ_{σ≥ρ}a_σ and g_ρ = Σ_{σ≥ρ}(σ−ρ+1)a_σ. Then c_ρ = (|∇O_ρ| − |O_ρ|) + c_{ρ+1} and g_ρ = |O_ρ| − c_{ρ+1} + g_{ρ+1}. Above the middle sh(m) ≥ m, so |O_ρ| ≤ v. Let α_ρ(v) ≤ min_{m≤v} e_ρ(m)/m, which is at least the LYM ratio. Set β_ρ = max(1/α_ρ(v), β_{ρ+1} − 1). Induction gives g₅₅₁ ≤ β(v)·X', which replaces pr-22's constant λ' = 24.84. α is taken from exact CL ratios on ranks 551–556 (sizes ≤ M/4) and from LYM above. pr-22's minimiser needs small rank-551 sets that shadow at the full-layer rate (≈ 0.040). Compressed sets of that size cost at least about 0.045.

**Lemma 2 (lower layers).** If Φ's overflow is positive, then Σ_{j≤547}a_j > |T₅₄₈|, where T_ρ = (A∩L_ρ) ∪ ΔT_{ρ−1} is the up-cascade, disjoint from O₅₄₈. Telescoping shows |ΔT_ρ| < |T_ρ| for some ρ, which forces ρ ∈ [495, 547]. Then |T_ρ| ≥ A_ρ, where sh_{990−ρ}(m) ≥ m for all m < A_ρ, and normalized matching gives |T₅₄₈| ≥ |T_ρ|·N₅₄₈/N_ρ. So more than m_min = min_ρ A_ρN₅₄₈/N_ρ ≥ 1.94·10⁻⁸·M lower words are needed, each costing at least one extra step. The extra-cost term is therefore at least max(λ_low·overflow, m_min).

**Certification.** Φ is nonincreasing in u, v and β and nondecreasing in e₅₄₉ and e₅₅₀. A block u ∈ [u₁, u₂], v ∈ [v₁, v₂] is bounded below at u₂, v₂, β(v₂), sh(u₁) − u₂ and sh(v₁) − v₂.
- The u-axis has 1.69·10⁶ blocks and the v-axis 8.5·10⁵, exhaustive within 4000 of u₀ and of v = 0, and geometric with ratio 1.0002 elsewhere.
- With X clamped to [0, v], the minimum over X is attained at one of three points: overflow at X = 0, the kink, or X = v. Each piece is checked by prefix and suffix minima, and the kink is refined by exact scans.
- λ_low is rounded down and β up, and all comparisons use integers.

The minimum slack is exactly 0 and occurs only at (u₀, 0), where e₅₄₉(u₀) = D, pr-17's saturating configuration. The other pieces have slack ≥ 280 words. So Φ ≥ −u₀.

## New vs prior work

New: Lemmas 1 and 2 and the exact certificate, which reduce the pr-17/pr-22 gap to zero. Prior work: Clements–Lindström, LYM (pr-14, used on paper), pr-22's Φ (reused with its constants) and pr-17's encoder. pr-22's remark limits only its own relaxation.

## Limitations

- Computer-assisted and not Lean-checked. CL and LYM are applied on paper, and the shadow formula and CL minimality are brute-force checked only on [2]^5, [3]^4, [4]^3 and [5]^3.
- One parameter point, (256, 16, 66).
- Covers only deterministic injective encodings in pr-7's step model. It does not address randomized encodings, encoder cost, security or aggregation.

## Reproduce

Save the block as `ac.py` and run `python3 ac.py`. It needs the standard library only, uses 8 processes, and takes about 10 CPU-minutes. It prints `slacks 0 … 293 280` and `RESULT: min slack 0`.

```python
import bisect,itertools as I
from fractions import Fraction as F
from multiprocessing import Pool
def tables(w,k):
 R=k*(w-1);T=[[1]+[0]*R]
 for j in range(1,k+1):T.append([sum(T[j-1][r-v] for v in range(w) if r>=v) for r in range(R+1)])
 P=[list(I.accumulate(t)) for t in T];return T,P
W,K=16,66;T,P=tables(W,K);R=K*(W-1);M=2**256;N=lambda r:T[K][r]
def sh(r,m,w=W,k=K,T=T,P=P):
 if m==0:return 0
 i=m-1;x=[]
 for j in range(k):
  for v in range(w):
   b=T[k-j-1][r-v] if r>=v else 0
   if i<b:break
   i-=b
  x.append(v);r-=v
 j=max(t for t in range(k) if x[t]);x[j]-=1;r=sum(x);i=0
 for j,v in enumerate(x):
  if v:i+=P[k-j-1][r]-(P[k-j-1][r-v] if r>=v else 0)
  r-=v
 return i+1
def checks():
 for w,k in[(2,5),(3,4),(4,3),(5,3)]:
  t,p=tables(w,k)
  for r in range(1,k*(w-1)+1):
   L=sorted(x for x in I.product(range(w),repeat=k) if sum(x)==r);S=set()
   d=lambda C:{c[:i]+(c[i]-1,)+c[i+1:] for c in C for i in range(k) if c[i]}
   for m,x in enumerate(L,1):
    S|=d([x]);assert len(S)==sh(r,m,w,k,t,p)
    if len(L)<=10:assert len(S)==min(len(d(C)) for C in I.combinations(L,m))
 assert N(548)>=M>N(549);print('shadow formula and CL minimality checked on small grids',flush=True)
def _m(a):r,ms=a;return[sh(r,m) for m in ms]
def pm(pool,r,ms):
 o=[None]*len(ms);res=pool.map(_m,[(r,ms[i::8]) for i in range(8)])
 for i in range(8):o[i::8]=res[i]
 return o
def up(a,b,q,n):
 p={a,b}|{a+i for i in range(n+1) if a+i<=b};x=float(n)
 while a+int(x)<b:p.add(a+int(x));x*=q
 return p
def main(q=1.0002,n=4000):
 checks();pool=Pool(8);D=N(548)-M;SC=10**9;e=lambda u:sh(549,u)-u;lo,hi=0,N(549)
 while lo<hi:
  m=(lo+hi+1)//2
  if e(m)<=D:lo=m
  else:hi=m-1
 u0=lo;assert e(u0)==D;print('u0 =',u0,' pr-17 average = %.15f'%(442-F(u0,M)),flush=True)
 L=min(F(548-j)/(1-F(N(548),N(j))) for j in range(548) if N(j)>N(548));Ls=L.numerator*SC//L.denominator
 mm=None
 for rho in range(495,548):
  a,s,Tm=1,1,M//10**4
  while a<=Tm:
   b=min(Tm,a+s)
   if sh(990-rho,a)>=b:a,s=b+1,2*s
   elif s>1:s//=2
   else:break
  v=min(a,Tm+1)*F(N(548),N(rho));mm=v if mm is None else min(mm,v)
 mm=int(mm);print('m_min/M >= %.4g'%(mm/M),flush=True)
 tb={}
 for rho in range(551,557):
  pt=sorted(up(1,min(N(rho),M//4),q,2000));S=pm(pool,rho,pt);ly=F(N(rho-1),N(rho))-1;run=None;bs=[];vs=[]
  for i,a in enumerate(pt):
   b=pt[i+1]-1 if i+1<len(pt) else a;l=max(F(S[i]-b,b),ly);run=l if run is None else min(run,l);bs.append(b);vs.append(run)
  tb[rho]=(bs,vs,ly)
 def al(rho,v):
  if rho in tb:
   bs,vs,ly=tb[rho];i=bisect.bisect_left(bs,v);return vs[i] if i<len(bs) else ly
  return F(N(rho-1),N(rho))-1
 bh=F(0)
 for rho in range(R,556,-1):bh=max(1/al(rho,0),bh-1)
 def beta(v):
  b=bh
  for rho in range(556,550,-1):b=max(1/al(rho,v),b-1)
  return b
 pu=sorted({u0-x for x in up(0,u0,q,n)}|up(u0,N(549),q,n));Su=pm(pool,549,pu);B=[]
 for i,u1 in enumerate(pu):u2=pu[i+1]-1 if i+1<len(pu) else u1;B.append((D-(Su[i]-u2),u0-u2))
 p0=min(t*SC+(max(-Ls*d,mm*SC) if d<0 else 0) for d,t in B)//SC
 B.sort();dh=[b[0] for b in B];ta=[b[1] for b in B];nB=len(B);pf=[];pa=[];c=ca=None
 for d,t in B:
  x=t*SC-Ls*d
  if t<-(mm//2):c=x if c is None or x<c else c
  ca=x if ca is None or x<ca else ca;pf.append(c);pa.append(ca)
 st=[0]*nB;c=None
 for i in range(nB-1,-1,-1):c=ta[i] if c is None or ta[i]<c else c;st[i]=c
 pv=sorted(up(1,N(550),q,n));Sv=pm(pool,550,pv);G={};p1=p3=None
 for i,v1 in enumerate(pv):
  v2=pv[i+1]-1 if i+1<len(pv) else v1;E=Sv[i]-v2;k=bisect.bisect_left(dh,E)
  if k:
   z=(pf if v2-E<=mm//2 else pa)[k-1]
   if z is not None:d=(z+Ls*E+(E-v2)*SC)//SC;p1=d if p1 is None else min(p1,d)
  if k<nB:
   k3=bisect.bisect_left(dh,E+v2);g=beta(v2)-2;gs=-(-g.numerator*SC//g.denominator);gs=-(-gs//(SC//10))*(SC//10)
   if k3<nB:d=(st[k3]*SC+(E-v2)*SC-gs*v2)//SC;p3=d if p3 is None else min(p3,d)
   if k3>k:G.setdefault(gs,[]).append((k,k3,v2,E))
 p2=None
 for gs,Q in G.items():
  s=[0]*nB;c=None
  for i in range(nB-1,-1,-1):x=ta[i]*SC-gs*dh[i];c=x if c is None or x<c else c;s[i]=c
  for k,k3,v2,E in Q:
   t=(gs+SC)*E-v2*SC;d=(s[k]+t)//SC
   if d<0:d=(min(ta[i]*SC-gs*dh[i] for i in range(k,k3))+t)//SC
   p2=d if p2 is None else min(p2,d)
 sl=min(x for x in(p0,p1,p2,p3) if x is not None);print('slacks',p0,p1,p2,p3);assert sl>=0
 print('RESULT: min slack %d; pr-17 two-layer encoder exactly optimal, minimum average = 442 - u0/2^256'%sl)
if __name__=='__main__':main()
```
