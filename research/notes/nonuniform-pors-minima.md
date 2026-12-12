# Exact signature-size minima with independently chosen hypertree layers

**Hrishikesh Huilgolkar (@hrishikeshio)**

With 10,000,000 expected signing hashes and 450 raw verification hashes, the smallest full-word signature is **2,792 bytes at 65,536 queries** and **2,984 bytes at 1,048,576 queries** in the mixed-layer extension of the SPHINCS− study. PORS+FP attains both minima. FORS+C exceeds both sizes under either security rule considered below. Each layer may choose its own positive height, radix, length and target digit sum. The minimum includes a one-layer tree as a possibility. The following witnesses also minimize modeled verification gas among signatures of the minimum size. [PORS search](https://github.com/hrishikeshio/post-quantum-signatures/tree/e0a49a161271bfbd8bfdfa5e57f76fe402033385/certificates/all-radix-floor/split-pors) · [FORS comparison](https://github.com/hrishikeshio/post-quantum-signatures/tree/ab343b3c299d67fa1ed22b407ed0d2104f89b150/certificates/all-radix-floor/split-fors)

| Signing queries | Signature bytes | Raw hashes | Modeled verification gas | Expected signing hashes | Layer parameters (height, radix, length, target sum) |
|---:|---:|---:|---:|---:|---|
| 65,536 | 2,792 | 448 | 205,469 | 9,937,264 | (12,24,28,480) and (12,24,28,481) |
| 1,048,576 | 2,984 | 441 | 211,454 | 9,888,063 | (11,24,28,481) and (12,20,30,423) |

The corresponding few-time parameters `(k,a,m)` are `(9,13,83)` and `(8,16,95)`. Gas uses the calibrated study equation with all signature bytes nonzero and excludes the 21,000 transaction base. The two rows use 642 and 657 charged operations. The gas values are parameter estimates. [Pinned cost equations](https://github.com/nconsigny/EVM-SPHINCs-Parameters/blob/00d4244949b27dd5e419d988037f55918b8aa7a6/costs.sage) · [Independent witness replay](https://github.com/hrishikeshio/post-quantum-signatures/blob/e0a49a161271bfbd8bfdfa5e57f76fe402033385/certificates/all-radix-floor/split-pors/witnesses.json)

TrackZone1 first exhibited the 2,984-byte split-height witness at 1,048,576 queries. It uses 449 raw hashes, 665 charged operations, 213,007 source-calibrated gas and 9,239,482 signing hashes. Using different radices in the same height-11 and height-12 layers saves **1,553 modeled gas** for **648,581 more signing hashes**. The result here adds a lower bound across all few-time shapes and all layer allocations. At 65,536 queries the signature stays at the previous equal-layer size and saves 194 modeled gas against its 205,663-gas witness. [TrackZone1's construction](https://github.com/MuncleUscles/post-quantum-signatures/pull/154) · [Standalone uniform-layer proof](https://github.com/hrishikeshio/post-quantum-signatures/tree/e82a5546f5642c3bc4c13f1f6fbf7de74be4140b/certificates/all-radix-floor/global)

## Equations and search domain

Write the layer parameters as `(u,w,L,S)`, the deficit as `e=(w−1)L−S`, the number of layers as `d≥1`, and the total height as `h=Σu`. Allow positive `k,a,u,L`, integer radix `w≥2`, full-word capacity `w^L≥2^128`, and every attainable sum `S`. The clipped PORS occupancy expectation at the chosen query count must be at most `2^-128`. For `R~Binomial(q,2^-h)` and `t=k·2^a`, the conditional term is `C(min(Rk,t),k)/C(t,k)`. The chooser and signing costs extend the pinned model by adding each layer's individual work. These are claims about this study predicate. [Study security equations](https://github.com/nconsigny/EVM-SPHINCs-Parameters/blob/00d4244949b27dd5e419d988037f55918b8aa7a6/security.sage)

The byte count is `32+4d+16(h+k+m+ΣL)`. The raw verifier uses `1+h+k+m+2d+Σe` hashes. A layer costs `2^u(Lw+2)−1+ceil(w^L/N)` signing hashes, where `N` is the coefficient of degree `e` in `(1+x+…+x^(w−1))^L`. For a cutoff `m` the few-time part costs `3t−1+2·ceil(C(t,k)/F_m)`, where `F_m` counts selections whose Octopus proof fits in `m`. The chooser tests at most twenty cutoffs starting at `(k−1)a−22`.

## Why the finite search covers every smaller signature

1. A candidate no longer than the listed witness bounds `k`, the sum of all lengths and the depth through the byte equation. The few-time signing cost is at least `3t+1`, so `a≤22`. The per-layer tree cost and minimum permitted radix for each length give a finite height limit. At fixed `(q,k,a)` a positive lower bound on the clipped risk at the preceding total height excludes all smaller heights by monotonicity. Only certified exclusions are used.
2. Removing digit caps bounds a layer's word count by `C(e+L−1,L−1)`. The full signing budget then bounds its deficit from below, even at the smallest permitted radix. Fixing the first `L−1` digits leaves at most one last digit for a prescribed sum, so at least `w` signing attempts are necessary. A dynamic program sums the resulting bounds over all positive allocations of heights and lengths. It also bounds signing work plus a nonnegative integer multiple of the deficit. Any feasible profile must satisfy every such bound.
3. Every remaining case has two layers. For each layer its tree cost bounds the largest radix. The exact stage then computes the bounded coefficients by inclusion–exclusion, joins pairs under the joint signing and raw caps, and enforces the Octopus chooser. Acceptance is monotone in the proof cutoff because the favorable count increases. The search therefore checks acceptance at the proposed cutoff and rejection at the preceding cutoff, including the first-cutoff and fallback cases. [Exact pair search](https://github.com/hrishikeshio/post-quantum-signatures/blob/e0a49a161271bfbd8bfdfa5e57f76fe402033385/certificates/all-radix-floor/split-pors/exact.py)
4. At 65,536 queries the exact stage receives 18 cutoff cases. All 17 passing pair entries have 2,792 bytes and the same few-time shape. At 1,048,576 queries the exact stage receives 26 cases. All 266 passing entries have 2,984 bytes and the shape identified by TrackZone1. A separate run omitting that shape leaves 12 cutoff cases and zero passing entries. These counts describe entries after ordering layer heights and lengths. The comparison of gas takes the minimum over every passing entry at the byte floor.

The independent witness calculation uses a sliding-window digit count, a separate tree recurrence, exact rational gas rounding and the unclipped binomial-moment upper bound for risk. At the higher query count the upper bound is about `0.994269 × 2^-128`. [Witness-checking code](https://github.com/hrishikeshio/post-quantum-signatures/blob/e0a49a161271bfbd8bfdfa5e57f76fe402033385/certificates/all-radix-floor/split-pors/replay.py)

## FORS+C comparison

FORS+C exceeds both byte ceilings, even if equality is allowed. This makes the displayed values exact over the **union of FORS+C and PORS+FP** for both query budgets. The exclusion permits one FORS tree (`k=1`), one hypertree layer (`d=1`), and every integer grinding exponent `z≥a`. It covers both the vanilla FORS risk evaluated by the pinned Sage dispatcher and the effective FORS+C grinding rule.

For `j=(k−1)(a+1)`, the FORS+C byte and raw-hash formulas use `h+j+ΣL` and `2+h+j+2d+Σe`, respectively. The few-time signing cost is `(k−1)(3·2^a−1)+1+2·2^z`. Write `p_r=1−(1−2^-a)^r`. The stock rule compares `E[p_R^k]` with `2^-128`. Its cheapest exponent is `z=a`. The effective rule compares `2^-z E[p_R^(k−1)]` with the same threshold. Each fixed shape can therefore try its smallest secure exponent and discard larger ones once signing exceeds budget.

The cost bounds leave 44,208 and 53,438 candidate geometries. Integer bounds on the binomial expectation exclude every stock geometry. Under the effective rule, fixed grinding leaves one and zero candidates. Extended grinding leaves three and two. In every case, combining work and chain steps with multiplier 5,000 proves those remaining geometries over budget. A second implementation checks the decisive expectation bounds with positive binomial terms and explicitly enumerates the layer allocations used in these last exclusions.

## Reproduction

The standalone Lean theorem `MixedSignature.results` proves both byte minima over the union of PORS+FP and FORS+C. The witnesses and lower bounds use the same feasibility definition. Every positive layer count and few-time shape is covered, including single trees. The aggregate theorem compiled at trust level zero. A fresh audit traced 11,947 declarations and found only `propext`, `Classical.choice` and `Quot.sound`. Follow the certificate instructions to rebuild the 54 modules and replay each checker. The gas tie-break uses the integer search described above. [Proof, audit and replay](https://github.com/hrishikeshio/post-quantum-signatures/blob/66f59e3684a51ea97e31faff4b3c89d9e5ba8ec2/certificates/all-radix-floor/split-universal/README.md)

Run the integer cross-checks with Python 3.12 and Bash.

```sh
git clone https://github.com/hrishikeshio/post-quantum-signatures.git
cd post-quantum-signatures
git checkout --detach ab343b3c299d67fa1ed22b407ed0d2104f89b150
bash certificates/all-radix-floor/split-pors/run.sh
git diff --exit-code -- certificates/all-radix-floor/split-pors
bash certificates/all-radix-floor/split-fors/run.sh /tmp/split-fors-replay
```

## Adding the 189,168 modeled-gas limit

The gas limit changes the byte minimum because it also prices calldata and other verifier operations. At 65,536 queries, the joint minimum is **2,980 bytes** with or without the additional raw-hash cap. A single-layer PORS+FP signature attains it at **178,569 gas**. Requiring at least two layers gives **2,984 bytes**, down from 3,016 for uniform layers. With the 450-raw-hash cap, a mixed-radix PORS+FP signature takes 189,120 gas, 348 raw hashes and 9,854,811 signing hashes. With gas as the only verifier limit, extended-grinding FORS+C reaches the same size at 186,401 gas, 527 raw hashes and 9,978,308 signing hashes.

At 1,048,576 queries the joint byte minima below are attained by two-layer FORS+C. The table shows the least modeled gas among the signatures at each minimum size. The old and new byte columns use identical ceilings and security rules.

| Verifier limits | FORS rule | Uniform bytes | Mixed-layer bytes | Modeled gas | Raw hashes | Signing hashes |
|---|---|---:|---:|---:|---:|---:|
| Gas and 450 raw hashes | Stock vanilla | 3,288 | 3,272 | 176,056 | 450 | 9,893,659 |
| Gas and 450 raw hashes | Effective, fixed grinding | 3,272 | 3,256 | 172,692 | 434 | 9,976,582 |
| Gas and 450 raw hashes | Effective, extended grinding | 3,256 | 3,224 | 173,151 | 439 | 9,975,098 |
| Gas only | Stock vanilla or effective fixed grinding | 3,192 | 3,192 | 186,234 | 509 | 9,922,654 |
| Gas only | Effective, extended grinding | 3,160 | 3,144 | 187,602 | 520 | 9,952,802 |

Considering only PORS+FP at this higher query count gives 3,320 bytes, down from 3,544 in the uniform model. The new signature takes 187,893 gas, 316 raw hashes and 9,975,560 signing hashes. Two independent pairing methods agree. The FORS run regenerated thirty reports and rechecked the fifty-five selected cell witnesses using independent word counts and directed risk intervals. These results characterize the parameter equations and carry the same calldata and security assumptions as the uncapped byte comparisons above. [Combined results and PORS replay](https://github.com/hrishikeshio/post-quantum-signatures/tree/7fcd965eb9ad2f92b7f2c6b5b9edf2c53ce9d70c/certificates/all-radix-floor/split-pors-gas) · [FORS profiles and replay](https://github.com/hrishikeshio/post-quantum-signatures/tree/7fcd965eb9ad2f92b7f2c6b5b9edf2c53ce9d70c/certificates/all-radix-floor/split-fors-gas)
