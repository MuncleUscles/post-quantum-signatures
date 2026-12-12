# Signing deadlines for seven credited FORS+C profiles

A mean signing cost below 50,000 hashes need not meet a 50,000-hash deadline reliably. In the ideal independent-grinding model, the q_s = 2^20 profile P5 from credited PR #237 has a published mean ceiling of 47,451 hashes but misses a 50,000-hash deadline with probability between 197514628795/10^12 and 197514628796/10^12 (about **19.7515%**). It needs **62,217** hashes for 99% completion and **71,646** for 99.9%. This concerns signing completion under a budget. It does not change or re-evaluate the earlier conditional security predicate.

| Prior profile | q_s | Bytes | Verifier hashes | Model gas | Published mean ceiling | Smallest 99% | Smallest 99.9% |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| P1 | 65,536 | 11,952 | 450 | 478,080 | 27,646 | 28,770 | 29,369 |
| P2 | 65,536 | 10,268 | 449 | 410,720 | 36,816 | 38,656 | 39,833 |
| P3 | 65,536 | 6,668 | 449 | 266,720 | 45,279 | 49,838 | 52,265 |
| P4 | 1,048,576 | 12,016 | 450 | 480,640 | 44,414 | 45,811 | 46,494 |
| P5 | 1,048,576 | 11,888 | 450 | 475,520 | 47,451 | 62,217 | 71,646 |
| P6 | 65,536 | 6,960 | 674 | 278,400 | 30,250 | 31,231 | 31,818 |
| P7 | 1,048,576 | 7,828 | 778 | 313,120 | 35,273 | 36,334 | 36,923 |

The bytes, verifier work, gas and mean columns are from PR #237 and use its compressed (k−1)-tree FORS+C predicate. The 500,000-gas comparison there excludes transaction and account-validation overhead. Among these seven examples, for q_s = 2^16 and a 50,000-hash limit, P3 has the least headline gas at a 99% target; at 99.9% the feasible minimum-gas choice among the seven is P6, outside the track's 450-hash benchmark box. At q_s = 2^20, P4 clears the 99.9% threshold within that box, while P7 clears it with lower headline gas if the cap on verifier hashes is lifted. P4's headline gas plus the 21,000 intrinsic gas already exceeds 500,000. None of these comparisons searches other parameter tuples or certifies an ERC-4337 transaction cost.

## Deadline model and certificate

Use the credited deterministic part D = d·(2^u·(l·w+2)−1) + (k−1)·(3·2^a−1)+1. Assume independent uniform WOTS+C candidate words and independent FORS+C forced-zero rounds in the same idealized setup. A WOTS+C trial succeeds with p = ν/w^l, where ν counts words with target sum s. Let W be the trial count to accumulate d successes and let F have the geometric distribution with success probability r = 2^(−z) and support starting at one. Then T = D + W + 2F counts signing hashes in this model. The inherited headline expectation uses ceil(1/p) per layer. The deadline probability uses the exact rational p rather than rounding it.

Let M = B−D for budget B. The success probability is the finite sum over 1 ≤ f ≤ floor((M−d)/2) of r(1−r)^(f−1) times Pr[Binomial(M−2f,p) ≥ d]. The WOTS+C trial count is computed by an absorbing d-success Markov recursion. The code counts ν directly by convolution of bounded digits. Each nonnegative probability is enclosed independently by rounding down and up at scale 2^96. Products and sums preserve enclosure under nonnegative operands, so induction gives a certified interval on the finite sum. Clipping the final interval to [0,1] preserves enclosure. The 99% and 99.9% budgets are minimal because the certified lower bound meets the target at the reported budget and the certified upper bound is below it one hash earlier; the deadline CDF is monotone. An independent exact rational binomial computation checks the recurrence on 25 small instances.

This is a finite integer-arithmetic certificate, not a Lean theorem, device timing measurement, security reduction or statement about a specific deployed RNG. In particular every geometric trial model here has an unbounded tail. The output measures probability of completion before the budget under the stated assumptions.

## Reproduction and references

Save the Python block and run it using Python 3.10 or later. It checks the seven threshold pairs and emits outward-rounded intervals for the 50,000-hash miss probability. [Credited profiles and cost model](https://github.com/MuncleUscles/post-quantum-signatures/pull/237) · [Pinned prior record](https://github.com/MuncleUscles/post-quantum-signatures/blob/de675a56e44dde94a77fb3a92718cb8a1b3c11c2/research/submissions/hardware-wallet-envelope-fors-profiles.json)

```python
from fractions import Fraction
from math import comb

SCALE=1<<96
PROFILES = (
    (16,4,4,28,7,7,2,128,76),
    (16,3,5,31,7,8,2,128,66),
    (16,3,5,24,8,9,4,64,119),
    (20,4,5,28,7,7,2,128,77),
    (20,4,5,27,7,11,2,128,75),
    (16,4,4,28,7,7,6,50,142),
    (20,5,4,28,7,7,6,50,144),
)

def word_count(radix, chains, target):
    prev=[1] + [0]*target
    for _ in range(chains):
        window=0
        row=[]
        for i,v in enumerate(prev):
            window+=v
            if i>=radix:
                window-=prev[i-radix]
            row.append(window)
        prev=row
    return prev[target]

def ceildiv(a,b): return (a+b-1)//b
def bnd(a,b): return (a//b, ceildiv(a,b))
def product_bound(x,y):
    return x[0]*y[0]//SCALE, ceildiv(x[1]*y[1],SCALE)
def add(x,y):
    return x[0]+y[0],x[1]+y[1]

def cdf_wots(d,num,den,steps):
    probs=[(SCALE,SCALE)]+[(0,0)]*d
    yes=bnd(num*SCALE, den)
    no=bnd((den-num)*SCALE, den)
    cdfs=[probs[d]]
    for _ in range(steps):
        new=[product_bound(probs[0],no)]
        for j in range(1,d):
            new.append(add(product_bound(probs[j],no),product_bound(probs[j-1],yes)))
        new.append(add(probs[d],product_bound(probs[d-1],yes)))
        probs=new
        cdfs.append(probs[d])
    return cdfs

def compute(profile,budget=50_000):
    power,d,u,k,a,z,w,l,s=profile
    num,den=word_count(w,l,s),w**l
    fixed=d*((1<<u)*(l*w+2)-1)+(k-1)*(3*(1<<a)-1)+1
    free=budget-fixed
    if free<2+d: return fixed, (0,0), 0
    cdfs=cdf_wots(d,num,den,free-2)
    hit=bnd(SCALE,1<<z)
    miss=bnd(SCALE*((1<<z)-1),1<<z)
    prob=hit
    total=(0,0)
    for f in range(1,(free-d)//2+1):
        total=add(total,product_bound(prob,cdfs[free-2*f]))
        prob=product_bound(prob,miss)
    expectation=fixed+d*ceildiv(den,num)+2*(1<<z)
    return fixed,(max(0,total[0]),min(SCALE,total[1])),expectation

def meets_target(profile,budget,wanted):
    _,(lo,hi),_=compute(profile,budget)
    scaled=wanted.numerator*SCALE
    if lo*wanted.denominator>=scaled:
        return True
    if hi*wanted.denominator<scaled:
        return False
    raise AssertionError("probability interval cannot resolve the threshold")

def minimum_budget(profile,wanted):
    lo, hi=0,100_000
    assert meets_target(profile,hi,wanted)
    while hi-lo>1:
        mid=(lo+hi)//2
        if meets_target(profile,mid,wanted):
            hi=mid
        else:
            lo=mid
    assert meets_target(profile,hi,wanted) and not meets_target(profile,hi-1,wanted)
    return hi

def check_small():
    toy=(2,2,1,3,1,1,2,3,1)
    _,d,u,k,a,z,w,l,s=toy
    p=Fraction(word_count(w,l,s),w**l)
    g=Fraction(1,1<<z)
    fixed,_,_=compute(toy)
    for remaining in range(25):
        exact=Fraction(0)
        for f in range(1,(remaining-d)//2+1):
            trials=remaining-2*f
            ok=sum(comb(trials,j)*p**j*(1-p)**(trials-j) for j in range(d,trials+1))
            exact+=g*(1-g)**(f-1)*ok
        _,(lo,hi),_=compute(toy,fixed+remaining)
        assert Fraction(lo,SCALE)<=exact<=Fraction(hi,SCALE)

if __name__=='__main__':
    check_small()
    expected=((28770,29369),(38656,39833),(49838,52265),(45811,46494),
              (62217,71646),(31231,31818),(36334,36923))
    for i,profile in enumerate(PROFILES,1):
        fixed,(lo,hi),avg=compute(profile)
        miss_lo=(SCALE-hi)*10**12//SCALE
        miss_hi=ceildiv((SCALE-lo)*10**12,SCALE)
        budget99=minimum_budget(profile,Fraction(99,100))
        budget999=minimum_budget(profile,Fraction(999,1000))
        assert (budget99,budget999)==expected[i-1]
        print(i, "fixed",fixed,"credited mean ceiling",avg,
              "miss/1e12",(miss_lo,miss_hi),"99%",budget99,"99.9%",budget999,flush=True)
```
