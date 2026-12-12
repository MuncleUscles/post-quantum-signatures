# Equality cases of the sharp q-tolerant bound

## Result

PR #92 proved \(|F|\le W+q(F)/d\) for every family of subsets of \([n]\), with \(W=\binom{n}{\lfloor n/2\rfloor}\), \(d=\lfloor n/2\rfloor+1\), and \(q(F)\) #19's count of ordered pairs \((A,B)\in F\times F\) with \(A\subsetneq B\). It showed mid\(\cup T\) tightness and left open the list of all equality cases (Das–Gan–Sudakov, Theorem 1.2). This note records that characterisation in #19's model, for every size \(s\ge W\), and specialises it to equality in #92.

Write \(c(s)\) for the minimum of \(q\) at size \(s\). For each \(s\ge W\) there is a unique \(\rho\in\tfrac12\mathbb{N}\cup\{0\}\) of the same parity as \(n/2\) (so \(n/2\pm\rho\) are integers) such that
\[
\sum_{i=n/2-\rho+1}^{n/2+\rho-1}\binom{n}{i}\;<\;s\;\le\;\sum_{i=n/2-\rho}^{n/2+\rho}\binom{n}{i}.
\]
Empty sums are zero, so \(s=W\) gives \(\rho=0\) (even \(n\)) or \(\rho=1/2\) (odd \(n\)).

**Theorem.** A family \(F\) of size \(s\ge W\) minimises \(q\) if and only if:

1. Every set in \(F\) has size in \([n/2-\rho,\,n/2+\rho]\).
2. Every set of size strictly between \(n/2-\rho\) and \(n/2+\rho\) lies in \(F\).
3. If \(s\le\sum_{i=n/2-\rho}^{n/2+\rho-1}\binom{n}{i}\), then the sets of \(F\) of size \(n/2\pm\rho\) form an antichain.
4. If \(s\ge\sum_{i=n/2-\rho}^{n/2+\rho-1}\binom{n}{i}\), then the sets of size \(n/2\pm\rho\) *not* in \(F\) form an antichain.

**Corollary (first-slope equality in #92).** For \(W\le s\le W+\binom{n}{\lfloor n/2\rfloor+1}\) one has \(\rho=1\) (even \(n\)) or \(\rho=1/2\) (odd \(n\)), and \(c(s)=d(s-W)\). Equality holds iff: for odd \(n\), \(F\) lies in the two middle layers and the omitted sets there form an antichain; for even \(n\), \(F\) contains the full middle layer and an antichain in \(L_{n/2-1}\cup L_{n/2+1}\). Thus mid\(\cup T\) is tight, as are mixed even-\(n\) boundary antichains and odd-\(n\) two-layer families in which every omitted \(\lfloor n/2\rfloor\)-set has all \(d\) upper neighbours in \(F\).

## Preliminaries

Complement preserves \(q\) and size. Let \(L_k\) be the \(k\)-subsets of \([n]\), \(\ell=n/2-\rho\), \(u=n/2+\rho\), and \(H\) all sets of size in \([\ell,u]\). For a \(k\)-set in the window, \(f(k)\) counts other members of \(H\) comparable to it. Filling ranks by increasing \(|2r-n|\) yields a family satisfying (1)–(4) at every size. Any two such families of equal size have the same \(q\): with \(G=H\setminus F\) one has \(q(F)=q(H)-e(F,G)-q(G)\), and (1)–(4) force \(G\) to be a boundary antichain, so \(q(G)=0\) and \(e(F,G)=|G|f(\ell)\) (Lemma 2). Write \(c_0(s)\) for this common value. Then \(c_0(s)-c_0(s-1)\le\sum_{i=1}^{2\rho}\binom{n/2+\rho}{i}\), with equality in the range of (4) (the increment is \(f(\ell)\)) and with the smaller sum \(\sum_{i=1}^{2\rho-1}\binom{n/2+\rho}{i}\) in the range of (3) below the (3)–(4) threshold.

**Lemma 1 (Sperner uniqueness).** The only antichains of size \(W\) are \(L_{\lfloor n/2\rfloor}\) and, for odd \(n\), \(L_{\lceil n/2\rceil}\).

*Proof.* LYM gives \(\sum_i |A\cap L_i|/\binom{n}{i}\le 1\) for an antichain \(A\), hence \(|A|\le W\), with equality only if all mass sits on ranks of binomial coefficient \(W\). For even \(n\) that rank is unique, so \(A=L_{n/2}\). For odd \(n=2m+1\) both middle ranks have size \(W\), and the Hasse graph between them is connected and \(d\)-regular with \(d=m+1\). In a connected regular bipartite graph, \(|N(X)|=|X|\) only for \(X\) empty or complete, so the shadow of \(A\cap L_{m+1}\) in \(L_m\) has size at least \(|A\cap L_{m+1}|\), with equality only if that part is empty or full, and is disjoint from \(A\cap L_m\). Thus \(|A|=W\) forces a full middle layer.

**Proposition (shifting, DGS 2.1 / PR #92).** If \(F\) minimises \(q\) at size \(s>W\) and \(A\in F\) is of maximum size \(n/2+t\) with \(t\ge 1\), then every \(B\subset A\) with \(|B|\ge n/2-t+1\) lies in \(F\). In particular \(A\) lies in at least \(\sum_{i=1}^{2t-1}\binom{n/2+t}{i}\) comparable pairs in \(F\).

The Hall-plus-binomial-comparison proof is in #92 (DGS Appendix A); we use only the statement.

**Lemma 2.** \(f(k)=f(n-k)\), and \(f(k)<f(\ell)\) whenever \(\ell<k<u\).

*Proof.* Counting in the window gives \(f(k)=\sum_{i=\ell}^{k-1}\binom{k}{i}+\sum_{j=1}^{u-k}\binom{n-k}{j}\); complement yields symmetry. If \(\ell=0\), then \(f(k)=2^k+2^{n-k}-2\), strictly decreasing on \([0,n/2]\). If \(\ell\ge 1\), the same count is \(f(k)=2^k+2^{n-k}-2-\sum_{i=0}^{\ell-1}\bigl(\binom{k}{i}+\binom{n-k}{i}\bigr)\). Pascal gives, for \(\ell<k\le n/2\),
\[
f(k-1)-f(k)=\sum_{j=1}^{u-k+1}\binom{n-k}{j}-\sum_{i=\ell-1}^{k-2}\binom{k-1}{i}.
\]
Set \(a=n-k\) and \(b=k-1\), so \(a\ge b+1\). Binomial symmetry turns this into \((2^a-2^b)-\sum_{t=0}^{\ell-2}\bigl(\binom{a}{t}-\binom{b}{t}\bigr)\), with an empty sum when \(\ell=1\). It remains to show \(2^a-2^b>\sum_{t=0}^{r}\bigl(\binom{a}{t}-\binom{b}{t}\bigr)\) for \(a\ge b+1\) and \(r=\ell-2\le b-2\). If \(r<0\) the right side is \(0\). If \(a=b+1\), the left side is \(2^b\) and the right side is \(\sum_{t=0}^{r-1}\binom{b}{t}\le 2^b-1\), since \(r-1<b\). If \(a>b+1\), induct on \(a\): \(2^a-2^b=2(2^{a-1}-2^b)+2^b\) and the right-hand sum is \(\sum_{t=0}^{r}\bigl(\binom{a-1}{t}-\binom{b}{t}\bigr)+\sum_{t=0}^{r-1}\binom{a-1}{t}\). The inductive bound makes the difference at least \(2^{a-1}-\sum_{t=0}^{r-1}\binom{a-1}{t}=\sum_{t=r}^{a-1}\binom{a-1}{t}>0\), because \(r\le n/2-\rho-2\) and \(a-1\ge n/2-1\).

## Proof of the theorem

Induct on \(s\). For \(s=W\), Lemma 1 says the unique minimisers (\(c(W)=0\)) are the families satisfying (1)–(4) at \(\rho=0\) or \(1/2\).

Now take \(s>W\) and let \(F\) minimise \(q\). If (1) fails, complement so a largest set \(A\in F\) has size \(n/2+t\) with \(t>\rho\). Shifting gives \(q(F)\ge c(s-1)+\sum_{i=1}^{2t-1}\binom{n/2+t}{i}\). For \(t>\rho\) this increment strictly exceeds \(\sum_{i=1}^{2\rho}\binom{n/2+\rho}{i}\ge c_0(s)-c_0(s-1)\). Induction gives \(c(s-1)=c_0(s-1)\), so \(q(F)>c_0(s)\), contradicting the construction. Thus (1) holds and \(F\subseteq H\).

Write \(S_{\mathrm{in}}=\sum_{i=\ell+1}^{u-1}\binom{n}{i}\) and \(S_{-}=\sum_{i=\ell}^{u-1}\binom{n}{i}\), so \(S_{\mathrm{in}}<s\le|H|\) and the (3)/(4) threshold is \(S_{-}\).

If \(S_{\mathrm{in}}<s\le S_{-}\), then \(F\) meets a boundary rank; by complement, some \(A\in F\) has size \(u\). Shifting puts into \(F\) every proper subset of \(A\) of size at least \(\ell+1\), so \(A\) is in exactly \(\sum_{i=1}^{2\rho-1}\binom{u}{i}\) pairs with the inner window, the increment \(c_0(s)-c_0(s-1)\) in this range. A further pair with a set of size \(\ell\) would give \(q(F)>c_0(s)\). Thus \(A\) is incomparable to the other boundary sets in \(F\), \(F\setminus\{A\}\) is a minimiser of size \(s-1\), and (2) and (3) follow by induction (the inner window is already in \(F\setminus\{A\}\) if \(s-1>S_{\mathrm{in}}\), or by the size-\(s-1\) case at the previous \(\rho\) if \(s-1=S_{\mathrm{in}}\)).

If \(S_{-}\le s\le|H|\), then \(F\subseteq H\) by (1). Let \(G=H\setminus F\). As above, \(q(F)=q(H)-e(F,G)-q(G)\) and \(e(F,G)+2q(G)=\sum_{X\in G}f(|X|)\). Lemma 2 says \(f\) is uniquely maximised at the boundary, with value \(f(\ell)\), while \(q(G)\ge 0\) with equality iff \(G\) is an antichain. Hence \(q(F)\ge q(H)-|G|f(\ell)\), with equality iff every omitted set lies on the boundary and \(G\) is an antichain. The construction attains this value, so a minimiser must as well: this is (2) and (4).

Conversely, any family satisfying (1)–(4) has \(q=c_0(s)\), so with \(c(s)\ge c_0(s)\) it is a minimiser.

The first-slope corollary is the theorem at \(\rho=1/2\), or at \(\rho=1\) with \(s\le W+\binom{n}{n/2+1}\), together with \(f(\ell)=d\) in those windows (each added boundary set in an antichain contributes exactly \(d\) pairs to the middle layer).

## Limitations

Written note, not Lean. Shifting is quoted from #92. The model is #19's Boolean lattice; nothing is claimed for products of longer chains, a security reduction, or aggregation. The certificate is exhaustive for \(s\ge W\) when \(n\le 4\), and for two-middle families when \(n=5\); larger \(n\) use only constructions and a far-set miss.

## Prior work

PR #19 defined \(q\) and asked for the sharp first-slope bound. PR #92 proved the inequality and mid\(\cup T\) tightness, and named DGS Theorem 1.2 as the remaining classification. Credited #94 machine-checked the inequality, not the equality cases. Kleitman (1968) proved that centred families minimise comparable pairs; DGS (2015) characterised the minimisers. Sperner uniqueness is classical (LYM). The track's boolean-pair-budget note invokes the centred-family theorem, not this characterisation.

## Reproduce

Save as `check.py` and run `python3 check.py`. It prints the PASS line below.

```python
from math import comb
from itertools import combinations
def q(F):
    return sum(A<B for B in F for A in F)
def U(n):
    return [frozenset(A) for r in range(n+1) for A in combinations(range(n),r)]
def rho_of(n,s):
    rho=0.0 if n%2==0 else 0.5
    while rho<=n/2+1e-9:
        lo,hi=int(n/2-rho),int(n/2+rho)
        if sum(comb(n,i) for i in range(lo+1,hi))<s<=sum(comb(n,i) for i in range(lo,hi+1)):
            return rho
        rho+=1
    raise ValueError((n,s))
def is_ac(Xs):
    Xs=list(Xs)
    return all(not(A<B) for A in Xs for B in Xs)
def props(n,F):
    F=set(F);s=len(F)
    if s<comb(n,n//2): return False
    rho=rho_of(n,s);lo,hi=int(n/2-rho),int(n/2+rho)
    if not all(lo<=len(A)<=hi for A in F): return False
    for r in range(lo+1,hi):
        for A in combinations(range(n),r):
            if frozenset(A) not in F: return False
    thr=sum(comb(n,i) for i in range(lo,hi))
    bd=[A for A in F if len(A) in (lo,hi)];om=[]
    for r in {lo,hi}:
        if 0<=r<=n:
            for A in combinations(range(n),r):
                A=frozenset(A)
                if A not in F: om.append(A)
    if s<=thr and not is_ac(bd): return False
    if s>=thr and not is_ac(om): return False
    return True
def cons(n,s):
    rho=rho_of(n,s);lo,hi=int(n/2-rho),int(n/2+rho)
    inner=[frozenset(A) for r in range(lo+1,hi) for A in combinations(range(n),r)]
    low=[frozenset(A) for A in combinations(range(n),lo)] if 0<=lo<=n else []
    high=[frozenset(A) for A in combinations(range(n),hi)] if 0<=hi<=n else []
    need=s-len(inner);out=[]
    if need<=len(high): out.append(inner+high[:need])
    elif need<=len(high)+len(low): out.append(inner+high+low[:need-len(high)])
    if need<=len(low): out.append(inner+low[:need])
    elif need<=len(high)+len(low): out.append(inner+low+high[:need-len(low)])
    return [F for F in out if len(F)==s]
def main():
    for n in range(1,5):
        V=U(n);N=len(V);W=comb(n,n//2);mins={};fams=[]
        for mask in range(1<<N):
            F=[V[i] for i in range(N) if mask>>i&1]
            if len(F)<W: continue
            v=q(F);fams.append((F,v));mins[len(F)]=min(mins.get(len(F),10**9),v)
        for F,v in fams:
            if props(n,F)!=(v==mins[len(F)]): raise SystemExit('FAIL')
    n=5;W=comb(5,2)
    mid=[frozenset(A) for r in (2,3) for A in combinations(range(5),r)]
    mins={};hits=[]
    for mask in range(1<<20):
        F=[mid[i] for i in range(20) if mask>>i&1]
        if len(F)<W: continue
        v=q(F);hits.append((F,v));mins[len(F)]=min(mins.get(len(F),10**9),v)
    for F,v in hits:
        if props(n,F)!=(v==mins[len(F)]): raise SystemExit('FAIL')
    for n in range(6,9):
        W=comb(n,n//2)
        for s in (W,W+1,W+comb(n,n//2+1)):
            Fs=cons(n,s)
            if not Fs or not all(props(n,F) for F in Fs): raise SystemExit('FAIL')
        midF=[frozenset(A) for A in combinations(range(n),n//2)]
        G=midF+[frozenset(range(n//2+2))];C=cons(n,W+1)[0]
        if props(n,G) or q(G)<=q(C): raise SystemExit('FAIL')
    print('PASS: exhaustive iff for n=1..4; two-middle iff for n=5; constructions and a far-set near-miss for n=6..8.')
if __name__=='__main__': main()
```
