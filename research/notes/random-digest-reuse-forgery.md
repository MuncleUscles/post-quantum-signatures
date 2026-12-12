# Random-digest reuse of one WOTS+C leaf: exact forgery moments and two-sided bounds

PR #118 proved the worst-case minimum exposure of $r$ distinct constant-sum codewords and left open README Goal 5's question: tight conditional forgery-probability bounds when an $r$-time WOTS+C leaf signs $r$ **random** digests. This note answers it exactly for `leanXMSS` $(4,58,106)$ and `leanSPHINCS` $(4,64,128)$ for $1\le r\le8$, and for `SPHINCS-` C13 $(8,43,151)$ at $r=2$.

## Model

$L=\{x\in\{0..b-1\}^v:\sum x_i=T\}$. With the ledger's convention (#97–#118), $r$ signatures $X$ expose $\mathrm{Exp}(X)=\{z\in L: z_i\ge\min_j x_{j,i}\ \forall i\}$; $e(X)=|\mathrm{Exp}(X)|/|L|$. **Assumption (ROM):** the signed codewords and each fresh-query codeword are independent and uniform on $L$. This is what grinding gives when every layer word has exactly one accepted digest, as in the README's leanXMSS decoding. The upper bound below additionally assumes that forging requires a fresh codeword in $\mathrm{Exp}(X)$ (no chain preimages or digest collisions). The lower bound is a concrete generic attack. Let $p_r=\mathbb E[e]$ and $\mu_r=\mathbb E[e^2]$.

**Theorem 1.** For $Q$ fresh codewords, $\dfrac{Qp_r}{1+(Q-1)\mu_r/p_r}\le\mathrm{Succ}_r(Q)\le1-(1-p_r)^Q\le Qp_r$.

*Proof.* Given $X$ the trials are independent with probability $e$, so $\mathrm{Succ}=1-\mathbb E[(1-e)^Q]$. The upper bound is Jensen's inequality. For the lower bound, with $Y$ the number of hits, $\mathbb E Y=Qp_r$, $\mathbb E Y^2=Qp_r+Q(Q-1)\mu_r$ and $\Pr[Y>0]\ge(\mathbb EY)^2/\mathbb EY^2$. $\square$

The bound is exact at $Q=1$ and within a factor 2 whenever $Q\le1+p_r/\mu_r$. With acceptance rate $\alpha$ per hash query, replace $p\to\alpha p$ and $\mu\to\alpha^2\mu$. For leanXMSS, $\alpha=|L|/2^{128}=2^{-20.0045}$.

**Theorem 2 (exact moments).** $z\notin\mathrm{Exp}$ iff some chain has every $x_{j,i}>z_i$. Inclusion–exclusion over those chains, grouped by $s_d$ (the number of chosen chains with $z_i=d\le b-2$), gives
$$|L|^{r+1}p_r=\sum_s(-1)^{|s|}\tbinom{v}{s,\,v-|s|}A(v-|s|,T-\textstyle\sum ds_d)\,N(s)^r,\quad N(s)=[x^T]\prod_d(x^{d+1}+\dots+x^{b-1})^{s_d}B^{v-|s|},$$
with $B=1+\dots+x^{b-1}$ and $A(n,t)=[x^t]B^n$. For $\mu_r$ replace $z$ by $u=\min(z_1,z_2)$; the pair count per pattern is $[x^{T'}y^{T'}]\prod_d(A_d(x)+A_d(y)-1)^{s_d}(B(x)B(y))^{v-|s|}$ times the multinomial, with $A_d=1+\dots+x^{b-1-d}$ and $T'=T-\sum ds_d$. For $b=4$ there are only 26,359 / 39,743 patterns. For $r=2$ at any $b$, a separate coordinate DP over $(\sum z,\sum x,\sum y)$ modulo 40-bit primes with CRT is used. It reproduces the leanXMSS value exactly.

## Results (exact integers; values shown as $\log_2$)

**leanXMSS** $|L|=323504418562481994618807509487594\approx2^{107.9955}$. #118's worst-case minimum is 23.

| $r$ | $p_r$ | $\mu_r$ | $\mu_r/p_r^2$ | $\mathbb E\lvert\mathrm{Exp}\rvert$ | per hash $\alpha p_r$ |
|---:|---:|---:|---:|---:|---:|
| 1 | −107.995 | −215.991 | 0 | 0 | −128.000 |
| 2 | −35.242 | −64.233 | 6.250 | 72.754 | −55.246 |
| 3 | −19.950 | −36.107 | 3.792 | 88.046 | −39.954 |
| 4 | −13.141 | −23.919 | 2.363 | 94.855 | −33.145 |
| 5 | −9.364 | −17.142 | 1.587 | 98.631 | −29.369 |
| 6 | −6.996 | −12.862 | 1.131 | 100.999 | −27.001 |
| 7 | −5.391 | −9.941 | 0.841 | 102.605 | −25.395 |
| 8 | −4.244 | −7.843 | 0.645 | 103.751 | −24.249 |

$|L|^3p_2=833375003695354247648237983893037067757766295975897861627347856641067746282773396387540$.

**leanSPHINCS** $|L|=23195210617839120199658819909693679\approx2^{114.1594}$. #118's worst-case minimum is 22.

| $r$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| $p_r$ | −114.159 | −40.516 | −23.717 | −16.038 | −11.731 | −9.007 | −7.143 | −5.795 |
| $\mu_r$ | −228.319 | −75.025 | −43.523 | −29.580 | −21.768 | −16.796 | −13.370 | −10.878 |

**C13** $(8,43,151)$: $|L|=17995353684060931035998317367737524608\approx2^{123.759}$ and $|L|^3p_2=2013877385007135908241299395427822816835741957208450108998540594804948391727236871110621440856651607504$, so $p_2=2^{-31.4303}$ and $\mathbb E|\mathrm{Exp}|\approx2^{92.33}$, against #118's worst-case 22.

## Consequences

* Typical exposure is about $2^{72.75}$ words at leanXMSS $r=2$, not 23. Conditional security per accepted codeword drops from 108 bits to 35.24 bits at $r=2$, to 19.95 bits at $r=3$, and below 10 bits from $r=5$.
* For a two-time leanXMSS leaf, $H$ hash queries succeed with probability in $[H2^{-55.246}/(1+(H-1)2^{-48.99}),\ H2^{-55.246}]$, for example $[2^{-7.25},2^{-6.25}]$ at $H=2^{49}$. Generic grinding therefore loses about 73 of 128 bits, and the bracket is within a factor 2 for all $H\le2^{49}$.
* Since $\mu_r/p_r^2\le2^{6.25}$ in every row, $e(X)$ is only mildly heavy-tailed. Beyond the window $Q\le1+p_r/\mu_r$ the lower bound saturates near $p_r^2/\mu_r$.
* Reuse arises in stateful leanXMSS through state loss or rollback. In hypertrees each key signs a deterministic child root, so new codewords appear only if the grinding counter is randomized. Which case applies to a given implementation is not decided here.

## Limitations

ROM uniform-codeword model with the ledger's chain-advancement forgery condition. This is not an EUF-CMA or QROM reduction, and it ignores multi-target effects across leaves and implementation details. The signed digests are random, not adaptive. For C13 only $p_2$ is computed, assuming a uniform digest-to-layer map. The #111/#119 layers are not computed. These are exact computations, not Lean proofs.

## Reproduce

Python ≥ 3.10 with numpy: `python3 -I rc.py` (about 3.5 min) checks both formulas against brute force on five small layers ($r\le3$), prints every row with a SHA-256 prefix of the exact $p_r$ numerator, and cross-checks leanXMSS $p_2$ with the DP. Add `--c13` for C13 (about 8 more minutes).

```python
import sys,math,itertools as it,hashlib,numpy as np
def pm(a,b,c):
    o=[0]*min(len(a)+len(b)-1,c+1)
    for i,x in enumerate(a):
        if x:
            for j,y in enumerate(b[:c+1-i]):o[i+j]+=x*y
    return o
cf=lambda P,t:P[t] if 0<=t<len(P) else 0
def mom(b,v,T,rs):
    B=[[1]]
    for _ in range(v):B.append(pm(B[-1],[1]*b,T))
    E=[[0]*(d+1)+[1]*(b-1-d) for d in range(b-1)];f=[math.factorial(i) for i in range(v+1)];S=T+1
    G=[]
    for d in range(b-1):
        t={}
        for i in range(b-d):t[i,0]=t.get((i,0),0)+1;t[0,i]=t.get((0,i),0)+1
        t[0,0]-=1;G.append([(i,j,c) for (i,j),c in t.items() if c])
    P1={r:0 for r in rs};P2=dict(P1)
    def bm(Q,g):
        o=np.zeros((S,S),dtype=object);o[:]=0
        for i,j,c in g:o[i:,j:]+=c*Q[:S-i,:S-j]
        return o
    def rec(d,u,w,p,Q,dn):
        if d==b-1:
            n=v-u;N=sum(c*cf(B[n],T-k) for k,c in enumerate(p));m=f[v]//(dn*f[n]);sg=-1 if u%2 else 1
            be=np.array([cf(B[n],T-w-a) for a in range(S)],dtype=object);W2=m*be.dot(Q.dot(be)) if w<=T else 0
            for r in rs:P1[r]+=sg*m*cf(B[n],T-w)*N**r;P2[r]+=sg*W2*N**r
            return
        s=0
        while u+s<=v and w+s*d<=T and any(p):
            rec(d+1,u+s,w+s*d,p,Q,dn*f[s]);p=pm(p,E[d],T);Q=bm(Q,G[d]);s+=1
    Q=np.zeros((S,S),dtype=object);Q[:]=0;Q[0,0]=1;rec(0,0,0,[1],Q,1)
    return cf(B[v],T),P1,P2
def brute(b,v,T,r):
    Ly=[x for x in it.product(range(b),repeat=v) if sum(x)==T];c1=c2=0
    for X in it.product(Ly,repeat=r):
        m=[min(c) for c in zip(*X)];e=sum(all(a>=q for a,q in zip(z,m)) for z in Ly);c1+=e;c2+=e*e
    return len(Ly),c1,c2
def isp(n):
    d,s=n-1,0
    while d%2==0:d//=2;s+=1
    for a in (2,3,5,7,11,13,17,19,23,29,31,37,41):
        x=pow(a,d,n)
        if x in(1,n-1):continue
        for _ in range(s-1):
            x=x*x%n
            if x==n-1:break
        else:return False
    return True
def dp2(b,v,T,L):
    def bx(A,ax,lo,hi,p):
        n=A.shape[ax];C=np.cumsum(A,axis=ax)%p;o=np.zeros_like(A)
        def sl(a,z):i=[slice(None)]*3;i[ax]=slice(a,z);return tuple(i)
        if lo<n:o[sl(lo,n)]+=C[sl(0,n-lo)]
        if hi+1<n:o[sl(hi+1,n)]-=C[sl(0,n-hi-1)]
        return o%p
    ps=[];n=1<<40
    while 40*len(ps)<3*L.bit_length()+42:
        n-=1
        if n%2 and isp(n):ps.append(n)
    res,mod=0,1
    for p in ps:
        A=np.zeros((T+1,)*3,dtype=np.int64);A[0,0,0]=1
        for _ in range(v):
            F=bx(bx(bx(A,0,0,b-1,p),1,0,b-1,p),2,0,b-1,p)
            for a in range(b-1):
                t=bx(bx(A,1,a+1,b-1,p),2,a+1,b-1,p);F[a:]-=t[:T+1-a]
            A=F%p
        t=((int(A[T,T,T])-res)*pow(mod,-1,p))%p;res+=mod*t;mod*=p
    return res
lg=math.log2
for k in [(3,4,4),(4,4,6),(2,6,3),(4,3,5),(5,3,6)]:
    for r in(1,2,3):L,a,c=mom(*k,[r]);assert(L,a[r],c[r])==brute(*k,r)
print('brute-force check OK')
for k,wm in[((4,58,106),23),((4,64,128),22)]:
    L,P1,P2=mom(*k,range(1,9));print(k,'|L|=%d log2=%.4f'%(L,lg(L)))
    for r in range(1,9):
        a=lg(P1[r])-(r+1)*lg(L);c=lg(P2[r])-(r+2)*lg(L)
        print(' r=%d log2p=%.3f log2mu=%.3f log2(mu/p^2)=%.3f log2E|Exp|=%.3f min118=%d sha=%s'%(r,a,c,c-2*a,a+lg(L),max(r,wm) if r>1 else 1,hashlib.sha256(str(P1[r]).encode()).hexdigest()[:16]))
    if k[1]==58:print(' |L|^3 p_2 =',P1[2]);assert dp2(*k,L)==P1[2];print(' independent DP agrees')
if'--c13'in sys.argv:
    B=[1]
    for _ in range(43):B=pm(B,[1]*8,151)
    L=B[151];c=dp2(8,43,151,L);print('C13 |L|=%d |L|^3 p_2=%d log2p2=%.4f log2E|Exp|=%.3f'%(L,c,lg(c)-3*lg(L),lg(c)-2*lg(L)))
```
