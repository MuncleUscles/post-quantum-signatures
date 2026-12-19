# Hardware-wallet envelope at q_s = 2^16 and 2^20: radix-4 WOTS+C/FORS+C sets under 50,000 signer hashes

## 1. Question and verdict

GoalW4_HardwareWalletEnvelope (ethpq.org III-D) asks for a SPHINCS-family parameter
set whose signer needs at most 50,000 hashes and whose EIP-7623 ERC-4337 verification
costs under 500,000 gas. PR #256 answered it at signature budget q_s = 2^14 only, and
its best set E1 holds 128-bit reuse security only up to about 20,596 signatures. This
note extends the envelope to the study's canonical budgets q_s = 2^16 and q_s = 2^20,
under the **plain k-tree FORS predicate** (the stronger of the two upstream predicates;
compressed-predicate values are also reported), with security verified by rigorous
60-digit interval arithmetic rather than float evaluation.

| | Q16 (q_s=2^16) | Q20 (q_s=2^20) |
|---|---|---|
| scheme | W+C_F+C | W+C_F+C |
| (h, d, a, k, w, l, S_wn) | (15, 3, 8, 25, 4, 64, 122) | (20, 4, 7, 29, 4, 64, 121) |
| signature bytes | 6,812 | 8,048 |
| signer hashes (expected) | 48,387 | 48,533 |
| verifier hashes | 449 | 538 |
| EIP-7623 plain gas | 272,480 | 321,920 |
| ERC-4337 gas (fitted) | **303,400** | **352,840** |
| ERC-4337 gas, 1.25x exec uplift | 326,745 | 369,102 |
| plain-predicate sigma / 2^-128 | 0.7825 | 0.5662 |

5-tuples `(sig_bytes, verifier_hashes, eip7623_total_gas, signing_hashes, q_s)`:
Q16 = (6812, 449, 272480, 48387, 65536); Q20 = (8048, 538, 321920, 48533, 1048576).
Both use the plain k-tree predicate for the headline claim. Q20 also satisfies the
plain predicate at q_s = 2^16 (sigma = 2^-161.06 float screening); Q16 fails at
q_s = 2^20 (about 68.8 bits), so the two budgets genuinely need different sets.

## 2. Prior art

PR #256 (open) certifies C12 and finds E1/E1m/E2 at q_s = 2^14 in a domain restricted
to w in {8, 16}, d in 2..5, a in 4..16, k in 4..32, with float log-domain security
validated against mpmath. This note reuses its cost model and ERC-4337 accounting
verbatim (Section 3), extends the domain to w in {4, 8, 16, 32}, d in 2..6,
h in 12..36, k in 4..40, moves to q_s = 2^16 / 2^20, and replaces float security
evaluation with directed-rounding interval arithmetic. The winners are radix-4 sets,
outside PR #256's searched domain. Upstream: SPHINCS- study (ethresear.ch/t/25165),
nconsigny/EVM-SPHINCs-Parameters@00d42449 costs.sage/security.sage (plain predicate),
nconsigny/SPHINCs- SECURITY-ANALYSIS.md (compressed predicate). Track floors pr-111,
pr-132, pr-134, pr-137 all need millions of signer hashes and do not address the
50,000-hash envelope; PR #216 certifies pr-135's compressed-predicate floors, a
different regime (signer cap 10M, not 50k).

## 3. Cost model (from PR #256, unchanged)

n = 16. l = ceil(128/log2 w) for WOTS+C (full-word, w^l >= 2^128), costs.sage floor
form for vanilla SPX. Size = 32 + d*(h'*16 + l*16 + 4 if W+C) + j*16*(a+1),
j = k-1 for FORS+C else k, h' = h/d. Expected signer hashes: hypertree build
d*(2^h'*(l + l*(w-1) + 1) + 2^h' - 1), FORS build j*2^(a+1) + j*(2^a - 1) + 1,
FORS+C grinding 2^(a+1) (plain FORS: 2 message hashes), WOTS+C grinding
d*ceil(w^l / nu(l, S_wn, w)) with nu the exact constant-sum codeword count.
Verifier hashes = 2 + j*(a+1) + d*((w-1)*l - S_wn + 2) + h (WOTS+C form).
Fitted ExecGas = round(36117.58 + 194.204*ops), ops = j*(a+1) + 3 + d*(wo + h').
Plain EIP-7623 gas = max(16*size + ExecGas, 40*size). ERC-4337: U = size + 248
(148 fixed UserOp bytes + 100 callData), ExecVerify = ExecGas + 25*ceil(U/32) +
22,874 + 10,000, total = 21,000 + max(16*U + ExecVerify, 40*U). Anchors reproduce
PR #256 exactly: C12 signer 36,618 / ERC-4337 fitted 392,412; E1 signer 49,749 /
297,403; E2 signer 44,298 / 401,666.

## 4. Security: interval-verified plain predicate

Sigma(q,h,a,k) = sum_{r>=1} Binom(q,r) 2^{-hr} (1-2^{-h})^{q-r} (1-(1-2^{-a})^r)^k
must be <= 2^-128. Screening used float log-domain sums; finalists were verified
with Decimal interval arithmetic at 60-digit precision: the binomial pmf is summed
by exact recurrence r = 1..400 under ROUND_FLOOR and ROUND_CEILING, and the upper
bound adds a geometric tail bound sum_{r>400} pmf(r) <= pmf(401)/(1-rho) with rho
the (decreasing) pmf ratio at r = 401, using (1-(1-2^-a)^r)^k <= 1. Resulting
relative interval widths are below 3e-57, so the comparisons are decisive:
Q16 sigma <= 0.7826 * 2^-128 at q_s = 2^16; Q20 sigma <= 0.5662 * 2^-128 at
q_s = 2^20. Under the compressed (k-1)-tree x 2^-a predicate the margins widen to
2^-132.00 (Q16) and 2^-132.25 (Q20) in float screening, interval-confirmed below
2^-128. One-time security k*a is 200 (Q16) and 203 (Q20) bits before the n = 16
preimage cap. This is the study's conditional FORS-reuse model, not a QROM proof.

## 5. Search domain and scope of "best"

Exhaustive over schemes {SPX, W+C, W+C_F+C}, d in 2..6, h in 12..36 with d | h,
a in 4..16, k in 4..40 with k*a >= 128, w in {4, 8, 16, 32}; per tuple the largest
S_wn with expected signer <= 50,000 at or above the mean sum (nu is log-concave, so
grinding is non-decreasing above the mean and verifier cost strictly decreases in
S_wn, making the largest feasible S_wn gas-best). Feasible sets passing plain
predicate + signer + ERC-4337 bounds: 1,769 at q_s = 2^16, 568 at q_s = 2^20.
Q16 beats the runner-up by 5,760 gas; Q20 by 3,360 gas. "Best" means best in this
stated finite domain under the fitted gas model, not a global floor. Excluded:
d = 1 (signer build alone exceeds the envelope for h >= 12, k*a >= 128, per
PR #256's bound), PORS+FP (credited profiles need about 9.35M signer hashes),
w not in {4,8,16,32}, and mixed-layer hypertrees.

## 6. Limitations

Research note, no Lean proof. Gas is the fitted costs.sage model plus PR #256's
ERC-4337 accounting (EntryPoint overhead fitted on v0.6 data, 10,000 dispatch
allowance, 100-byte callData, all-nonzero calldata); the 1.25x uplift column is a
sensitivity, not a measurement. Signer hashes are expected values; grinding makes
the worst case higher (Q16/Q20 grinding is about 4.7k/4.5k of the total, so the
2^-30-confidence signer cost is roughly 1.6x the grinding component above the
deterministic part). Security is the conditional FORS-reuse sum under the stated
predicate, assuming preimage resistance; no full EUF-CMA/QROM reduction is claimed.
Keygen is excluded from the signer figure, as in PR #256.

## 7. Reproduction

Python 3.12 standard library only; prints anchors, both winners with interval
security bounds, and feasible counts. The full sweep script used for this note is
identical in model and domain to the block below.

```python
from math import comb, ceil, log2, lgamma, log, expm1, log1p
from decimal import Decimal, getcontext, ROUND_CEILING
from functools import lru_cache
@lru_cache(maxsize=None)
def nu(l,s,w):
 return sum(((-1)**j)*comb(l,j)*(comb(s+l-j*w-1,l-1) if s>=j*w else 0) for j in range(l+1))
def chain_len(scheme,w):
 if scheme=='SPX':
  q=128//int(log2(w)); return q+ceil(log2(q*(w-1))/log2(w))
 return ceil(128/log2(w))
def costs(scheme,h,d,a,k,w,S):
 l=chain_len(scheme,w); T=2**a; j=k-(scheme=='W+C_F+C'); hp=h//d
 size=32+d*(hp*16+l*16+4*(scheme!='SPX'))+j*16*(a+1)
 grind=d*ceil(w**l/nu(l,S,w)) if scheme!='SPX' else 0
 signer=d*(2**hp*(l+l*(w-1)+1)+(2**hp-1))+grind+j*2*T+j*(T-1)+1+(2*T if scheme=='W+C_F+C' else 2)
 wo=(w-1)*l//2+1 if scheme=='SPX' else (w-1)*l-S+2
 vh=2+j*(a+1)+d*wo+h; ops=j*(a+1)+3+d*(wo+hp)
 eg=round(36117.58115183245+194.2041884816754*ops); U=size+248
 return dict(l=l,size=size,signer=signer,vh=vh,plain=max(16*size+eg,40*size),
             gas4337=21000+max(16*U+eg+25*ceil(U/32)+32874,40*U))
def log2sig(q,h,a,k):
 ts=[]
 for r in range(1,600):
  lp=(lgamma(q+1)-lgamma(r+1)-lgamma(q-r+1)+r*log(2.0**-h)+(q-r)*log1p(-2.0**-h))/log(2)
  ts.append(lp+k*log2(-expm1(r*log1p(-2.0**-a))))
  if r>50 and ts[-1]<max(ts)-60: break
 m=max(ts); return m+log2(sum(2**(t-m) for t in ts))
def sigma_hi(q,h,a,k):
 getcontext().prec=60; getcontext().rounding=ROUND_CEILING
 D=Decimal; base=D(2**h-1)/D(2**h); pmf=D(q)/D(2**h)*(base**(q-1)); tot=D(0)
 om=D(2**a-1)/D(2**a)
 for r in range(1,401):
  tot+=pmf*(1-om**r)**k; pmf=pmf*D(q-r)/D(r+1)/D(2**h-1)
 rho=D(q-401)/D(402)/D(2**h-1); return tot+pmf/(1-rho)
def best_S(scheme,h,d,a,k,w):
 if scheme=='SPX': return 0
 l=chain_len(scheme,w); mean=l*(w-1)//2
 feas=lambda S: nu(l,S,w)>0 and costs(scheme,h,d,a,k,w,S)['signer']<=50000
 if not feas(mean): return None
 lo,hi=mean,l*(w-1)
 while lo<hi:
  mid=(lo+hi+1)//2
  if feas(mid): lo=mid
  else: hi=mid-1
 return lo
for name,args in [('C12',('SPX',20,5,7,20,8,0)),('E1',('W+C_F+C',15,3,7,27,8,193))]:
 print(name,costs(*args))
for q in [2**16,2**20]:
 rows=[]
 for scheme in ['SPX','W+C','W+C_F+C']:
  for d in range(2,7):
   for h in range(12,37):
    if h%d: continue
    for a in range(4,17):
     for k in range(4,41):
      if k*a<128 or log2sig(q,h,a,k)>-128: continue
      for w in [4,8,16,32]:
       S=best_S(scheme,h,d,a,k,w)
       if S is None: continue
       c=costs(scheme,h,d,a,k,w,S)
       if c['signer']<=50000 and c['gas4337']<500000:
        rows.append((c['gas4337'],scheme,h,d,a,k,w,S,c))
 rows.sort(key=lambda x:x[0]); g,scheme,h,d,a,k,w,S,c=rows[0]
 print('q',q,'feasible',len(rows),'best',scheme,h,d,a,k,w,S,c,
       'sigma_hi/2^-128',sigma_hi(q,h,a,k)/(Decimal(2)**-128))
```
