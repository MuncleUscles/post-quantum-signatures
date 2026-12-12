# Hardware-wallet signing envelope (ethpq.org III-D): C12 certified under ERC-4337 gas, and a 297,403-gas improvement

## 1. Question and verdict

ethpq.org goal III-D asks for a SPHINCS-family parameter set with at most 50,000 signer tweakable hashes AND under 500,000 EIP-7623 ERC-4337 verification gas. This note answers it twice, at signature budget q_s = 2^14 (the low end of the study's range), security under the plain k-tree FORS predicate (Section 7).

C12: signer 36,618, ERC-4337 gas 443,334 (most conservative), 392,412 (fitted), 291,400 (raw-keccak). E1 (h=15, d=3, a=7, k=27, w=8, l=43, S_wn=193): signer 49,749 expected, ERC-4337 gas 297,403 fitted (333,427 at 1.25x uplift, 257,960 raw-keccak), 128.0-bit reuse security at 2^14.

## 2. Prior art

Study: ethresear.ch/t/25165 (SPHINCS-). C13 (3,704 B, 4.3M signer, 127K verify gas) and C12 (6,512 B, 36.6K signer, 276K verify gas); fitted model ExecGas = 36,118 + 194 * ops, TotalGas = max(StdCalldata + ExecGas, CalldataFloor) under EIP-7623. Formulas: nconsigny/EVM-SPHINCs-Parameters at 00d42449, reimplemented in Section 10. Track: PR 111 (FORS+C 3,288 B, 436 hashes, 173,399 EIP-7623 gas at 2^16); PR 134 (PORS+FP 2,920 B / 369 hashes / 9,352,009 signer at 2^16; 3,096 B / 384 / 9,470,293 at 2^20); PR 137 (byte floors 2,792 B / 3,000 B at 2^16 / 2^20). PR 134 needs about 9.35M signer hashes, 187x the envelope bound. No credited item covers a hardware-wallet envelope, ERC-4337 verification gas, or goal III-D: a search of `research/submissions` and `research/artifacts` finds no mention of ERC-4337 or a 50,000-hash envelope. Predicates: plain k-tree (all k trees, no 2^-z credit) and compressed (k-1)-tree x 2^-z, z = a (PR 132); Section 7 reports both.

## 3. Cost model

n = 16 throughout. h' = h/d, t = 2^a, l = chain count (costs.sage floor for vanilla SPX, ceil(128/log2 w) for WOTS+C; see Section 4). Size: 32 + d*(h'*16 + l*16 + 4 if W+C) + FORS, FORS = k*16*(a+1), FORS+C = (k-1)*16*(a+1). Signer hashes (expected, zero-memory signer): per layer 2^h'*(l + l*(w-1) + 1) + (2^h' - 1), times d, plus FORS build k*(2^(a+1) + 2^a - 1) + 1 (FORS+C: k-1, plus 2^(a+1) grinding), plus WOTS+C grinding d*ceil(w^l / nu), nu(l, S_wn, w) counting base-w length-l digit vectors summing to S_wn, plus 2 message hashes for plain FORS. Verifier hashes: 1 + FTS + d*WOTS steps + h, WOTS steps per layer (w-1)*l/2 + 1 (vanilla, expected) or (w-1)*l - S_wn + 2 (WOTS+C), FTS = k*(a+1) + 1 (FORS) or (k-1)*(a+1) + 1 (FORS+C). Fitted execution gas: ExecGas = 36117.58 + 194.204 * ops, ops = core + d*(wots_steps + h'), core = k*(a+1) + 3 (FORS+C: (k-1)*(a+1) + 3). Plain-EVM total (EIP-7623, all-nonzero calldata): max(16*size + ExecGas, 40*size), excluding the 21,000 base cost. Raw KECCAK256 gas per hash: 30 + 6*ceil(bytes/32). One-time keygen (top-root build only) is reported separately, NOT counted in the envelope signer figure (Section 4).

## 4. Reproduction of C12 and C13

C12 reproduces exactly from costs.sage: size 6,512 B, signer 36,618, verifier 972 hashes, ops 973, fitted ExecGas 225,078. C13 reproduces at S_wn = 151 (the track's FORS+C note value): size 3,704 B, signer 4,341,828 ("4.3M"), verifier 449 hashes (450 by pr-109 counting, adding the signer-side PRFmsg hash), fitted ExecGas 123,509, rawEvmGas 236 + 16*3704 + 150*450 = 127,000 exactly, matching the study's "127K". Two discrepancies. (a) Chain count: costs.sage floors 128/log2(w) (l = 42 for w = 8 WOTS+C, l = 45 for vanilla C12); the study's table uses ceil (l = 43, l = 46). A 42-chain WOTS+C value holds only 126 message bits, so this note uses l = 43 for WOTS+C and reproduces C12 at l = 45; the ceil replay (l = 46) is size 6,592, signer 37,258, ERC-4337 fitted gas 397,626, still passing. (b) The study's C12 "276K verify gas" is its reported pure-verification gas (ethresear.ch section 5: Foundry `gasleft()` of the assembly block). Neither the fitted model (225,078) nor rawEvmGas (250,228) reproduces it; costs.sage documents the fit as strongest for W+C_F+C and W+C_P+FP and coarse elsewhere, so a 23% residual on vanilla SPX is plausible. 276,000 is carried as the conservative input and the bound is checked under all three readings.

## 5. ERC-4337 accounting, and the C12 certification

Definition. For one UserOp from an already-deployed account with no paymaster, U is the packed UserOp bytes: signature + fixed fields (sender 20 + nonce 32 + accountGasLimits 32 + preVerificationGas 32 + gasFees 32 = 148) + callData (100 bytes; each extra 100 bytes adds 4,000 gas to the floor). VerificationGas4337 = 21,000 + max(16*U + ExecVerify, 40*U) (EIP-7623 form, intrinsic outside the max, tokens = 4*U, all-nonzero worst case). ExecVerify = ExecGas + EntryPoint per-UserOp overhead + validateUserOp dispatch allowance 10,000. EntryPoint overhead uses Stackup's fitted v0.6 trend 25*words + 22,874, words = ceil(U/32), a v0.6-derived estimate applied to v0.7/v0.8 (Section 9). callGasLimit is excluded. The 21,000 intrinsic is charged in full to the single UserOp (batch size 1, conservative).

C12 (U = 6,760, words = 212, EntryPoint overhead 28,174, dispatch 10,000): measured ExecGas 276,000, ExecVerify 314,174, total 443,334; fitted ExecGas 225,078, total 392,412; raw-keccak ExecGas 41,544, total 291,400 (floor-bound, 40*U = 270,400).

Headroom (measured): 56,666 gas. Sensitivities: +20% KECCAK256 repricing, 437,428 fitted; batch of 10, 424,434 measured. Signer 36,618 is deterministic (no grinding), so C12 is a certified hardware-wallet signing envelope at q_s = 2^14 on the two numeric bounds, with the security qualification in Section 7. No prior work on this track has done this accounting: 276K is plain-EVM gas, not ERC-4337 gas.

## 6. A better envelope: E1, E1m, and E2

E1 is the gas-minimal set in the searched domain (Section 8); E1m is the same tuple at S_wn = 190, trading 1,748 gas for signer margin; E2 is the deterministic vanilla alternative with a = 8.

| | C12 | E1 | E1m | E2 |
|---|---|---|---|---|
| scheme | SPX | W+C_F+C | W+C_F+C | SPX |
| (h, d, a, k, w, l, S_wn) | (20,5,7,20,8,45,-) | (15,3,7,27,8,43,193) | (15,3,7,27,8,43,190) | (20,5,8,20,8,45,-) |
| signature bytes | 6,512 | 5,676 | 5,676 | 6,832 |
| signer hashes (expected; grinding) | 36,618 (0) | 49,749 (6,577) | 47,049 (3,877) | 44,298 (0) |
| verifier hashes | 972 | 555 | 564 | 992 |
| fitted ExecGas (ops) | 225,078 (973) | 144,095 (556) | 145,843 (565) | 228,962 (993) |
| ERC-4337 gas, fitted | 392,412 | **297,403** | 299,151 | 401,666 |


* C12's x1.25 figure is the measured 276,000 reading, not an uplift. x1.25 ERC-4337 gas: 443,334* / 333,427 / 335,612 / 458,906. Raw-keccak ERC-4337 gas: 291,400 / 257,960 / 257,960 / 304,200. Keygen (top root, excluded): 5,791 / 11,071 / 11,071 / 5,791. nu(43,193,8) = 323038630168138959933424298346929868; nu(43,190,8) = 563857095529037088937552313919737472. E1's signer margin is thin (251 hashes, 0.5%), so E1m is the recommended reading. Under the floor l = 42, E1's tuple still passes at S_wn = 189 (signer 48,909, fitted 294,837, x1.25 330,424); E1m at S = 190 under l = 42 costs 50,274 and fails by 274. The plain W+C sibling of E1 costs 49,878 signer hashes and 301,105 fitted gas.

## 7. Security

One-time security is k*a bits: C12 140, E1/E1m 189, E2 160, all above 128 (n = 16 caps preimage security at 128 bits). The reuse bound is the exact security.sage sum sigma = sum_r Binom(q_s, r) (2^-h)^r (1 - 2^-h)^(q_s-r) * (1 - (1 - 2^-a)^r)^k, security = -log2(max(2^-128, sigma)), computed in log-domain double precision and validated against a 50-digit mpmath evaluation (agreement within 1.4e-9 bits). This is the plain k-tree predicate. The compressed FORS+C predicate multiplies the (k-1)-tree sum by 2^-z with z = a; a conservative (k-1)-tree proxy with no 2^-z credit is also reported.

C12: sigma -127.80, sec 127.80 / 119.60 / 95.35 at 2^14 / 2^16 / 2^20, crossing 2^13.947 (15,787). E1/E1m: sigma -130.91, sec 128.00 / 110.92 / 50.39, crossing 2^14.330 (20,596). E2: sigma -147.65, sec 128.00 / 128.00 / 114.90, crossing 2^18.140 (288,823).

C12 holds 128 bits only up to about 15,787 signatures: at q_s = 2^14 it is 0.20 bits short. So C12 meets the two numeric envelope bounds at 2^14, but its 128-bit budget is 2^13 (8,192 signatures). E1 holds 128 bits at 2^14 with 2.91 bits of sigma margin; under the compressed predicate its sigma is 2^-134.01 (128.00 bits), and under the conservative no-credit (k-1) proxy it is 127.01 bits, so the FORS+C credit is doing real work and is named explicitly. E2 is the budget-robust choice. Assumes the standard SPHINCS+ model (preimage resistance, FORS-reuse as the only degradation channel); no QROM EUF-CMA proof is claimed.

## 8. Search domain and scope of "best"

Search: schemes SPX, W+C, W+C_F+C; d in 2..5; h in 12..30 divisible by d; a in 4..16; k in 4..32 with k*a >= 128; w in {8, 16}; n = 16; per tuple the largest S_wn with expected signer at most 50,000, by binary search. That choice is exact: nu(S) is log-concave, so grinding attempts are non-decreasing in S above the mean while verifier cost strictly decreases, so the largest feasible S is gas-best. 440 sets pass the predicate; E1 has the lowest fitted ERC-4337 gas among them. "Best" means best in this stated finite domain only, not a global floor: a bounded sweep cannot prove one, so the domain, predicate and ranking are stated to make the claim checkable. Excluded families: FORS_MERKLE (d = 1) by a closed-form bound, signer at least 2^h * 3*k*2^a, over 29M hashes for h >= 12 with k*a >= 128; PORS+FP was not searched (credited profiles need about 9.35M signer hashes), a reasoned exclusion, not a proof. 

## 9. Limitations

No formal Lean proof (research note, no formal-proof badge). The fitted gas model is calibrated, not measured, for E1/E1m/E2, and the 1.25x uplift is a sensitivity, not a measurement (measured-to-fitted ratio 1.227 on C12, 1.028 on C13 at S = 151). The EntryPoint overhead (25*words + 22,874) is fitted on v0.6 data and applied to v0.7/v0.8, and the 10,000-gas dispatch allowance is an allowance, not a measurement. callData is fixed at 100 representative bytes; all-nonzero calldata is the worst case. The predicate uses expected signer hashes; worst-case signer cost at 2^-30 confidence is about 104,818 hashes for E1 and about 80,750 for E1m (costs.sage worst_case), versus exactly the expected value for the grind-free C12 and E2. The security argument is the study's conditional FORS-reuse sum, not a full theorem. Chain counts follow the study table's ceil convention (floor replay in Section 6). The q_s = 2^14 budget is a choice of this note, not part of the goal statement.

## 10. Reproduction

The fenced Python below (standard library only) reimplements costs.sage and security.sage. Run with Python 3.12.

```python
from math import*
def nu(l,s,w):
 return sum(((-1)**j)*comb(l,j)*(comb(s+l-j*w-1,l-1)if s>=j*w else 0)for j in range(l+1))
def wit(n,s,h,d,a,k,w,S):
 q=128//int(log2(w))
 l=q+ceil(log2(q*(w-1))/log2(w))if s=='SPX'else ceil(128/log2(w))
 T=2**a;j=k-(s=='W+C_F+C');hp=h//d
 sz=32+d*(hp*16+l*16+4*(s!='SPX'))+j*16*(a+1)
 ws=d*ceil(w**l/nu(l,S,w))*(s!='SPX')
 sg=d*(2**hp*(l+l*(w-1)+1)+(2**hp-1))+ws+j*2*T+j*(T-1)+1+(2*T if s=='W+C_F+C' else 2)
 wo=(w-1)*l//2+1 if s=='SPX'else(w-1)*l-S+2
 vh=1+j*(a+1)+1+d*wo+h
 o=j*(a+1)+3+d*(wo+hp)
 e=int(round(36117.58115183245+194.2041884816754*o))
 U=sz+248;ev=e+25*ceil(U/32)+32874
 g=21000+max(16*U+ev,40*U)
 tm=[]
 for r in range(1,301):
  lp=(lgamma(16385)-lgamma(r+1)-lgamma(16385-r)+r*log(1/2**h)+(16384-r)*log1p(-1/2**h))/log(2)
  tm.append(lp+k*log2(-expm1(r*log1p(-1/T))))
 mx=max(tm);sg14=mx+log2(sum(2**(x-mx)for x in tm))
 print(n,'h%d d%d a%d k%d w%d l%d S%d'%(h,d,a,k,w,l,S),'sz',sz,'sg',sg,'vh',vh,'op',o,'ex',e,'g',g,'s14',round(-max(-128,sg14),2),'sg14',round(sg14,2))
wit('C12','SPX',20,5,7,20,8,0)
wit('C13','W+C_F+C',24,2,16,8,8,151)
wit('E1','W+C_F+C',15,3,7,27,8,193)
wit('E1m','W+C_F+C',15,3,7,27,8,190)
wit('E2','SPX',20,5,8,20,8,0)
```
