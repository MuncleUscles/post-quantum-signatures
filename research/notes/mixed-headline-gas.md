# Verification gas with independently chosen hypertree layers

At 65,536 signing queries, allowing unequal layers preserves the 127,520-gas minimum. At 1,048,576 queries the minimum falls from 147,693 to **146,281 gas**. Both winners use PORS+FP. The candidate families are PORS+FP with the pinned Octopus chooser and FORS+C with either the compressed or plain occupancy test. Each layer may choose its own positive height, integer radix, full-capacity word length and accepted digit sum. The caps are 450 raw verifier hashes and 10,000,000 integer-ceiling expected signing hashes. The risk threshold is 2⁻¹²⁸ in the respective classical occupancy model.

| Signing queries | Signature bytes | Raw hashes | Headline gas | Signing hashes | Gas with source-calibrated operations |
|---:|---:|---:|---:|---:|---:|
| 65,536 | 3,188 | 208 | 127,520 | 9,980,271 | 175,877 |
| 1,048,576 | 3,608 | 270 | 146,281 | 9,656,615 | 183,568 |

The objective is the track's all-nonzero calldata model, excluding transaction base gas, with nearest-even rounding: `max(40B, 16B + round(36117.58 + 194.204H))`. The byte minima in the same mixed raw-cap model are already known to be 2,792 and 2,984. At the larger budget the displayed gas-optimal witness uses 624 additional bytes. Independently priced layers extend the equal-height study. These numbers concern modeled work and risk. [Mixed byte minima, PR 159](https://github.com/MuncleUscles/post-quantum-signatures/pull/159)

The lower-query witness is Huilgolkar's single tree. For the higher query budget, use ten PORS indices with `a=12`, cutoff 86 and heights 13 and 14. Both WOTS words have radix 6, length 50 and target 179 (deficit 71). Summing the heights and per-layer terms gives 3,608 bytes and 270 raw hashes. The source chooser compares the *signer's* calibrated costs. It is retained when changing the *verification* objective. The replay checks word counts, the first accepted cutoff, a rational upper bound on clipped risk and both work caps. For PORS with one layer, every admissible tuple specializes to the uniform PORS predicate with identical bytes, risk, chooser and work. Its published lower bounds, 127,520 and 147,693, therefore suffice for that depth. [HeadProblem.headline_minima](https://github.com/hrishikeshio/post-quantum-signatures/blob/5250d3ee9a23c5134f78769f75ff52ea98d08502/certificates/all-radix-gas/headline/HeadlineGas.lean#L6033)

## PORS+FP lower bound for two or more layers

For a strict improvement, invert both branches of the gas formula. The first bounds bytes and hence every word length and the layer count. At each possible byte size the second bounds the total chain deficit. A layer of height u costs at least 2ᵘ(Lw+2) signing hashes including its word draw. The finite height bound and tilted work bounds below retain every feasible allocation. At each residual cell, the exact pair join enumerates both heights, lengths, radices and deficits subject to the signer cutoff. Its minimum per cell suffices for emptiness. The positive boundary replay supplies attainment independently. At the smaller budget no cell survives relaxation. At the larger budget 2,336 two-layer cells require the pair join, all empty. No higher depth survives either run.

Run this block as a standalone Python 3.12+ file in a clean environment with the pinned `certificates/all-radix-floor` directory as its argument. Huilgolkar supplies the published geometry, word/Octopus arithmetic and joins. The change is the mixed-profile strict gas sublevel and raw-hash inversion at every byte size. [Pinned helpers](https://github.com/hrishikeshio/post-quantum-signatures/tree/5250d3ee9a23c5134f78769f75ff52ea98d08502/certificates/all-radix-floor/split-pors-gas)

```python
from bisect import bisect_right
from fractions import Fraction
from pathlib import Path
import runpy
import sys

root = Path(sys.argv[1]).resolve()
sys.path.insert(0, str(root / "split-pors-gas"))
import search_gas as s
g = s.geom
replay = runpy.run_path(str(root / "split-pors/replay.py"))["replay"]
execution = [round(Fraction(36117580 + 194204*h, 1000)) for h in range(451)]

def sublevel(power, gas):
    ceiling = gas // 40
    lengths = (ceiling - 32) // 16
    g.MAX_LENGTH = lengths
    g.E_MIN = {n: g.min_excess(n) for n in range(1, lengths+1)}
    g.FIRST_LENGTH = min(n for n,e in g.E_MIN.items() if e <= 450)
    leaf = min(n*s.wmin(n, "full")+2 for n in g.E_MIN)
    g.MAX_HEIGHT = (g.W // leaf).bit_length()-1
    g.relax.cache_clear()
    cells = 0
    for k in range(1, lengths+1):
        for a in range(1, 23):
            t = k << a
            start = (k-1)*a-22
            if 3*t+1 > g.W or 32+16*(k+max(0,start)) > ceiling:
                break
            hmin = g.first_height(1 << power,k,a)
            assert hmin == 1 or g.insecure(1 << power,hmin-1,k,a)
            room = ceiling-32-16*(hmin+k+max(0,start))
            for d in range(2, room//(4+16*g.FIRST_LENGTH)+1):
                for h in range(max(d,hmin), d*g.MAX_HEIGHT+1):
                    limit = (ceiling-32-4*d)//16-h-k-max(0,start)
                    if limit < d*g.FIRST_LENGTH or g.relax(d,h,limit,0) > g.W-3*t-1:
                        continue
                    if start < min(g.octopus(t,k)):
                        continue
                    for m in range(start,start+20):
                        budget = g.W-(3*t-1+2*s.mean_attempt(t,k,m))
                        fixed = 32+4*d+16*(h+k+m)
                        for digits in range(d*g.FIRST_LENGTH,(ceiling-fixed)//16+1):
                            size = fixed+16*digits
                            raw = bisect_right(execution,gas-16*size)-1-(1+h+k+m+2*d)
                            if raw < 0 or any(g.relax(d,h,digits,v) > budget+v*raw for v in s.TILTS):
                                continue
                            assert d == 2
                            args = (h,k,a,m,digits,raw,budget,size)
                            for join in (s.DirectDeficit,s.BestDeficit):
                                assert s.best_pair(*args, join) is None
                            s.layers.cache_clear()
                            cells += 1
    return cells

if not __debug__:
    raise RuntimeError("Enable assertions.")
for power,k,a,profiles,expected,cells in [
    (16,9,17,[(14,5,56,64)],(3188,208,127520,9980271,118,175877),0),
    (20,10,12,[(13,6,50,71),(14,6,50,71)],(3608,270,146281,9656615,86,183568),2336),
]:
    w = replay(power,k,a,profiles)
    b,h = w["bytes"],w["raw"]
    gas = max(40*b,16*b+execution[h])
    assert (b,h,gas,w["signer"],w["m"],w["source_gas"]) == expected
    assert sublevel(power,gas-1) == cells
```

Here the clipped PORS risk is the expectation of C(min(kR,t),k)/C(t,k) for R binomial with q trials and success probability 2⁻ʰ. Increasing h decreases the risk by stochastic order, so a certified failure at hmin−1 excludes all smaller heights. Favorable counts are cumulative. A geometry must support the initial chooser lookup. For supported starts the 20th cutoff is the fallback. The per-layer work is 2ᵘ(Lw+2)−1+ceil(wᴸ/N) for the number N of words at the target sum. A deficit costs one raw hash per step. Swapping layers preserves every tested quantity, which permits the ordering in the pair join. The two joins share the geometry and word-count code.

### Excluding mixed-layer FORS+C

At signing-query budgets $q=2^{16},2^{20}$ the exclusion uses inclusive headline gas ceilings $G=127520,146281$, respectively, with at most 450 raw verifier hashes and $W=10^7$ signing hashes. Each layer may choose its own height, radix, length and target sum. The following integer procedure specifies the certificate. All loop endpoints are inclusive.

For each pair $(f,\lambda)$ in $\{0,3,6,9,12,15,16\}\times\{0,3,7,15,30\}$, set $D=10000$, $b=(256+24f)D$, $v=194(16-f)D$, $s=16\lambda$, $C=(16-f)36117D$, and $T=16DG+sW$. Every feasible profile satisfies
$$C+bB+vH+sS\le T,$$
where $B,H,S$ are bytes, raw hashes and signing work. Mix the calldata floor and execution branch with weights $f/16$ and $1-f/16$, use $36117+194H$ as a lower bound on rounded execution gas, then add the signer constraint.

**Layer bound.** For each pair initialize $Y[u]=+\infty$ for $1\le u\le15$. Enumerate $1\le L\le\lfloor\max G/640\rfloor$, since each chain costs at least 640 floor gas. Let $r$ be the least integer at least 2 with $r^L\ge2^{128}$. Assert $2^{16}(Lr+2)-1>W$ for each $L$, excluding all heights $u\ge16$. Skip $L$ if $2Lr>W$.

For each $w=r,r+1,r+2$, let $c[e]$ be the coefficient of $X^e$ in $(1+\cdots+X^{w-1})^L$ for $0\le e\le450$. Convolve only up to degree 450. By digit symmetry $e$ is the verifier chain deficit. Set $t[e]=\lceil w^L/c[e]\rceil$ for the first two radices. At $w=r+2$, replace the denominator by $\sum_{i=0}^e c[i]$. A zero denominator gives infinity. This last pass covers every larger radix. Coupling each independent uniform digit as $\lfloor wU\rfloor$ makes its sum nondecreasing in $w$, so the prefix probability at $r+2$ bounds every larger radix's point probability from above. For each $u$, put $J=2^u(Lw+2)-1$. If $J\le W$, minimize $Y[u]$ against
$$16Lb+sJ+\min_{e:\,t[e]\le W}(ve+st[e]).$$
An empty minimum is infinity.

**Depth and geometry.** For each pair seed $M[0,0]=0$, all other depth-zero entries infinite, and compute $M[d,h]=\min_u(M[d-1,h-u]+Y[u])$ with invalid indices infinite. Assert that for some pair
$$C+32b+2v+19(\min_uY[u]+20b+3v)>16D\max G+sW.$$
A layer adds at least one height unit, a four-byte counter and two fixed verifier hashes, supplying the extra $20b+3v$. Nonnegative costs exclude every depth from 19 onward.

Enumerate $1\le d\le18$, $d\le h\le15d$, $1\le a\le z\le22$, $k\ge1$. Forced-zero work $2^{z+1}$ excludes $z\ge23$. Put $n=(k-1)(a+1)$, $B_0=32+4d+16(h+n)$, $H_0=2+h+n+2d$, $S_0=(k-1)(3\cdot2^a-1)+1+2^{z+1}$. Stop increasing $k$ when $40B_0>G$. Discard if any pair gives $M[d,h]+C+bB_0+vH_0+sS_0>T$.

**Security.** Lower-bound the unforced moment in units $F=2^{256}$. Use fixed-point multiplication $x*y=\lfloor xy/F\rfloor$ and right-to-left binary exponentiation using this product (initialize the accumulator to $F$). Set $A=2^a$, $p=2^{-h}$, $N=\min(q,32\cdot2^h)$. Initialize $P$ to the fixed-point $N$th power of $F(1-p)$ if $h\le256$, and zero otherwise. Set $y=t=0$. For $j=1,\ldots,\min(64,N)$ update, in order,
$$P=\lfloor P(N-j+1)/(j(2^h-1))\rfloor,\quad
 y=\lfloor ((A-1)y+F)/A\rfloor,\quad t=t+P*y^{k-1}.$$
Fewer queries decrease the increasing conditional risk, omitted terms are nonnegative, and every operation rounds down. For $k=1$ the sum counts only positive occupancy. For $k>1$ and $\mu=qp\ge8$, also try $j=\lfloor\mu(i-1)/i\rfloor$ for $i=2,4,8,16$. If $g=(\mu-j+1)^2>\mu$, maximize $t$ against
$$\lfloor F(g-\mu)/g\rfloor * \lfloor Fj/(A+j)\rfloor^{k-1}.$$
Chebyshev gives the first factor from $\mathrm{Var}(R)\le\mu$ for binomial occupancy $R$. Bernoulli gives the second from $1-(1-1/A)^j\ge j/(A+j)$. Discard if $t>2^{256-128+z}$. This test applies to the effective forced-zero rule. For $R\ge1$, the stock moment's additional hit factor is at least $2^{-a}\ge2^{-z}$, so the same necessary condition applies there.

Assert zero survivors for each $G$. Running the reference replay with assertions enabled excludes depth 19 at $(f,\lambda)=(0,0)$. At $z=a$ the cost filter passes 11,914 and 20,679 geometries, respectively, before the security and remaining signer checks eliminate them all.
