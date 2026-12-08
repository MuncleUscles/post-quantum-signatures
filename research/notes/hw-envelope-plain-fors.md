# The hardware-wallet envelope (GoalW4) under the upstream plain `k`-tree FORS predicate

## 1. Summary

Every credited `GoalW4_HardwareWalletEnvelope` record (PRs 237, 246, 248 and the deadline note of
PR 252) uses the **compressed** `(k-1)`-tree × `2^-z` FORS+C predicate, and each states that the
plain `k`-tree form is not covered. The plain form is the predicate of the EF study's own search
(`costs.sage` L784-786 of `nconsigny/EVM-SPHINCs-Parameters@00d42449`); on this ledger it is the
`forsPlain` definition of `plain-fors-gas-floor-q20` (PR 176). This note computes the same three
envelope optima under the plain predicate, by exhaustive search with exact integer costs, and
audits the credited profiles against it.

Model: FORS+C / WOTS+C, uniform `h = d·u`, `z >= a`, any integer `w >= 2`, any `l` with
`w^l >= 2^128`, `words(w,l,s) > 0`, and W-1's `fBytes`, `fVer`, `fSign` (expected grinding
`ceil(w^l/words)`, `2·2^z` FORS+C grinding) and `tgas B H = max(16B + round(36117.58 + 194.204 H), 40B)`.
Plain test: `2^128 · Σ_r Bin(q_s, 2^-h)(r) · (1-(1-2^-a)^r)^k <= 1` (no `2^z` credit).
Compressed test (validation only): exponent `k-1`, right side `2^z`.

Results, 5-tuple `(sig_bytes, verifier_hashes, eip7623_total_gas, signing_hashes, q_s)`,
witness `(d,u,k,a,z,w,l,s)`, plain predicate, margin = `-log2(2^128·risk)`:

| question | `q_s` | plain optimum | witness | 5-tuple | margin | compressed (credited) |
|---|---|---:|---|---|---:|---:|
| Q1 min gas, `signing <= 50,000`, no hash cap | `2^16` | **245,600** | (3,5,25,8,8,6,50,155) | (6140, 524, 245600, 49908, 2^16) | 0.354 | 239,840 (PR 248) |
| | `2^20` | **286,080** | (4,5,29,7,7,6,50,142) | (7152, 686, 286080, 49961, 2^20) | 0.821 | 280,960 (PR 248) |
| Q2 min signing, `hashes <= 450`, gas `< 500,000` | `2^16` | **28,705** | (4,4,29,7,7,2,128,78) | (12080, 450, 483200, 28705, 2^16) | 0.822 | 27,646 (PR 246) |
| | `2^20` | **45,925** | (4,5,29,7,7,2,128,79) | (12144, 450, 485760, 45925, 2^20) | 0.821 | 44,414 (PR 246) |
| Q3 min signing, no hash cap, gas `< 500,000` | `2^16` | **15,604** | (9,2,47,5,5,6,50,130) | (11972, 1394, 498390, 15604, 2^16) | 0.537 | 15,387 * |
| | `2^20` | **20,363** | (8,3,39,5,5,4,64,96) | (12288, 1038, 491520, 20363, 2^20) | 1.699 | 19,481 * |

\* PR 246 quotes 15,387 and 19,481 as an *external search* and states that no lower bound
without the cap is proved. The same exhaustive search run with the compressed test returns exactly
these values, at `(9,2,45,5,5,6,50,126)` → `(11780, 1418, 499979, 15387, 2^16)` (margin 0.0106 bit)
and `(7,3,51,5,6,4,64,96)` → `(12364, 1009, 494560, 19481, 2^20)` (margin 0.398 bit). This is a
computational confirmation, not a kernel-checked bound.

Plain-predicate price of the envelope: **+5,760 / +5,120 gas** (Q1), **+1,059 / +1,511 signer
hashes** (Q2), **+217 / +882 signer hashes** (Q3). Q1 and Q2 each need one more FORS tree
(`k+1` at the same `(h,a)`); Q3 needs two more trees at `2^16` (same `(d,u,a)`) and moves to a
different `(d,u,k)` at `2^20`.

## 2. Audit: no credited hardware-wallet profile satisfies the plain predicate

High-precision sums (mpmath, 60 digits, explicit tail bound), margin in bits:

| profile | `(q_s, h, k, a, z)` | compressed margin | plain margin |
|---|---|---:|---:|
| PR 237 P1, P6 | (2^16, 16, 28, 7, 7) | +0.648 | **-2.748** |
| PR 237 P2 | (2^16, 15, 31, 7, 8) | +0.758 | **-4.021** |
| PR 237 P3; PR 248 `2^16` pin0 | (2^16, 15, 24, 8, 9) | +0.602 | **-4.003** |
| PR 237 P4, P7; PR 246 `2^20` minimiser; PR 248 `2^20` pin0 | (2^20, 20, 28, 7, 7) | +0.647 | **-2.749** |
| PR 237 P5 | (2^20, 20, 27, 7, 11) | +1.008 | **-6.353** |

So all seven PR 237 profiles and all four PR 246 / PR 248 minimisers are about 125.3 to 121.6-bit
sets under the plain sum. Under the plain sum `z` buys no security, so the plain optima use `z = a`.

## 3. Why the search is exhaustive

For a fixed `(h,a,z)` the plain (resp. compressed) sum is non-increasing in `k`, while `fBytes`,
`fVer` and `fSign` are increasing in `k`; so only `k = kmin(h,a,z)` can be optimal. Under the plain
test `fSign` is increasing in `z` and nothing else depends on it, so `z = a`. `words(w,l,s)` is
symmetric and unimodal in `s` and `fVer` decreases in `s`, so `s < mid` is dominated by its mirror.
Q1 takes the largest `s >= mid` with `fSign <= 50,000`, Q2/Q3 the smallest `s >= mid` that meets the
hash and gas caps (both binary searches on monotone predicates). Bounds:
`2·2^z <= fSign <= 50,000` gives `a <= z <= 14`; `fSign >= d·2^u·(lw+2) - d` with
`lw >= 243` gives `d·2^u <= 205`, hence `h <= 102`; for `w >= 3`, `lw >= 128w/log2 w` is increasing,
which ends the `w` loop; `l` increases cost monotonically. Gas `< 500,000` gives `B <= 12,499`.

`kmin` is found in float64 log space. Every row whose float decision lies within 0.01 bit of the
threshold (4,783 rows over both predicates and budgets) was recomputed at 60 digits; all agree.
The table witnesses were recomputed with exact integers (`words` by inclusion-exclusion,
`2^128 <= w^l`) and their `k-1` rows fail the test (plain margins -4.003, -2.749, -2.748, -2.749,
-1.286, -0.593).

**Validation.** With the compressed test the same code returns the credited 239,840 / 280,960
(PR 248) and 27,646 / 44,414 (PR 246), and P3 recomputes to `(6668, 449, 266720, 45279, 2^16)`.

## 4. Reproduction

`python3 hw.py Q PRED MODE` with `Q` in {16, 20}, `PRED` in {plain, comp}, `MODE` in {gas, box, free}
(Python 3.12, numpy, scipy; about 3-7 minutes per run). Output: `(objective, B, H, other, witness)`.

```python
import sys, math, numpy as np
from functools import lru_cache
from scipy.stats import binom
from scipy.special import logsumexp
def tgas(B,H): return max(16*B+(36117580+194204*H+500)//1000, 40*B)
def fB(d,u,k,a,l): return 32+16*((k-1)*(a+1)+d*u+d*l)+4*d
def fH(d,u,k,a,w,l,s): return 2+d*u+(k-1)*(a+1)+d*((w-1)*l-s+2)
@lru_cache(None)
def words(w,l,s):
    return sum((-1)**j*math.comb(l,j)*math.comb(s-j*w+l-1,l-1) for j in range(min(l,s//w)+1))
def fS(d,u,k,a,z,w,l,s):
    W=words(w,l,s); return d*(2**u*(l*w+2)-1+(w**l+W-1)//W)+(k-1)*(3*2**a-1)+1+2*2**z
@lru_cache(None)
def lp(q,h):
    p=2.0**-h; R=int(min(q,q*p+80*math.sqrt(q*p)+400)); r=np.arange(1,R+1)
    return r, binom.logpmf(r,q,p)
def bits(q,h,m,a):  # log2 sum_r Bin(q,2^-h)(r) (1-(1-2^-a)^r)^m
    if m==0: return 0.0
    r,L=lp(q,h); return float(logsumexp(L+m*np.log(-np.expm1(r*math.log1p(-2.0**-a)))))/math.log(2)
def kmin(q,h,a,P,z):
    ok=lambda k: bits(q,h,k,a)<=-128 if P=='plain' else bits(q,h,k-1,a)<=z-128
    if not ok(4000): return None
    lo,hi=1,4000
    while lo<hi:
        m=(lo+hi)//2; lo,hi=(lo,m) if ok(m) else (m+1,hi)
    return lo
def lmin(w): return next(l for l in range(1,200) if w**l>=2**128)
def bs(lo,hi,good):  # largest x in [lo,hi] with good(x), good monotone decreasing; None if not good(lo)
    if not good(lo): return None
    while lo<hi:
        m=(lo+hi+1)//2; lo,hi=(m,hi) if good(m) else (lo,m-1)
    return lo
def search(q,P,mode,Hcap=None,G=500000,S0=50000):
    best=None
    for a in range(1,15):
        for z in ([a] if P=='plain' else range(a,15)):
            for h in range(1,111):
                k=kmin(q,h,a,P,z)
                if k is None: continue
                F=(k-1)*(3*2**a-1)+1+2*2**z
                for d in [d for d in range(1,h+1) if h%d==0]:
                    u=h//d
                    for w in range(2,10**5):
                        cap=S0 if mode=='gas' or not best else best[0]
                        if w>=3 and d*(2**u*(128*w/math.log2(w)+2)-1)+F>cap: break
                        l=lmin(w)
                        while d*(2**u*(l*w+2)-1)+F<=(S0 if mode=='gas' or not best else best[0]):
                            B=fB(d,u,k,a,l); mid=((w-1)*l+1)//2; top=(w-1)*l
                            if mode=='gas':
                                if best and 40*B>best[0]: break
                                s=bs(mid,top,lambda s:fS(d,u,k,a,z,w,l,s)<=S0)
                                if s is not None:
                                    H=fH(d,u,k,a,w,l,s); c=(tgas(B,H),B,H,fS(d,u,k,a,z,w,l,s),(d,u,k,a,z,w,l,s))
                                    best=c if best is None or c<best else best
                            else:
                                if 40*B>=G: break
                                okH=lambda s:fH(d,u,k,a,w,l,s)<=(Hcap or 10**9) and tgas(B,fH(d,u,k,a,w,l,s))<G
                                if okH(top):
                                    s=top-bs(0,top-mid,lambda t:okH(top-t))  # smallest feasible s>=mid
                                    H=fH(d,u,k,a,w,l,s); c=(fS(d,u,k,a,z,w,l,s),B,H,tgas(B,H),(d,u,k,a,z,w,l,s))
                                    best=c if best is None or c<best else best
                            l+=1
    return best
if __name__=='__main__':
    q,P,mode=2**int(sys.argv[1]),sys.argv[2],sys.argv[3]
    print(sys.argv[1:],search(q,P,'gas' if mode=='gas' else 'sign',450 if mode=='box' else None))
```

## 5. Scope and limitations

Research note: exhaustive computation in floating point with a 60-digit recheck of every near-tie,
not a Lean proof. FORS+C only (no PORS+FP, no XMSS), uniform hypertrees, the study's idealised
expected grinding count, and the track's verification-gas model without the 21,000 intrinsic cost
or ERC-4337 overhead (with 21,000 added, both plain Q2 optima exceed 500,000). The plain predicate
is a theorem-level predicate, not a full security reduction.
