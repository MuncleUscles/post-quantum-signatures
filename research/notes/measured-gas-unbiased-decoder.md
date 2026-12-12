# Measured EVM gas for credited SPHINCS- witnesses (v2)

An integration and measurement note, not a security theorem. It executes verifiers for the credited parameter sets of PRs 142, 156, 157, 162, 166, 187 and 201 and compares the execution gas with the study's calibrated proxy `round(36117.58+194.204*ops)`. Parameter sets, word counts, byte floor (PR 183/187), signer model and decoder (PR 152) are other contributors' credited work. Mine: generators, signer, measurements, the decoder integration check below. Revised after the PR 232 review.

## 1. Decoder matches the credited signing model

For radices that are not powers of two the verifier now uses PR 152's unbiased one-draw decoder. With `M = w^l` and `P = floor(2^256/M)`, it rejects `d >= P*M` and decodes `d mod M` into `l` base-`w` digits. Every one of the `M` words has exactly `P` of the `2^256` preimages, so an accepted word is exactly uniform on all `w^l` words (the v1 `shr(128, d)` decoder covered only `2^128` of them and is withdrawn). Powers of two (`8^43`, `16^32`) use the low `l*log2 w` bits, which are already exactly uniform.

One counter attempt succeeds with probability `count*P/2^256`, so the mean is `2^256/(count*P) = (M/count)*(1+e)`, `0 < e < M/2^256 < 2^-125`. Exact rational evaluation (`decoder_check.py`) gives the same integer ceiling as the credited `ceil(w^l/count)` for every layer used:

| (w,l,S) | count (credited) | ceil, credited = decoder |
|---|---|---|
| (18,31,375) | 5152646726186517611332281327449334 | 159,008 |
| (20,30,423) | 593905110425509510865108074541600 | 1,807,935 |
| (6,50,181) / (6,50,180) / (6,50,179) | exact DP | 2,097,029 / 1,385,678 / 923,947 |
| (7,46,199) / (7,46,200) | exact DP | 1,205,398 / 1,736,703 |
| (20,30,416) / (20,30,410) | exact DP | 625,812 / 266,776 |

So signer counts are unchanged, e.g. 9,989,400 for the 3,044 B witness and 9,555,062 for the 3,256 B set (PR 187), both within 10,000,000. The rejection test costs 39 gas (exec 68,033 -> 68,072 on the 3,044 B witness).

## 2. Method

anvil, Prague rules (EIP-7623), solc 0.8.30 via-IR, optimizer 200. Each set is compiled in two code shapes of upstream nconsigny/SPHINCs-@61b63f1 (C7Asm optimized, C13Asm plain) and run as one real `verify` transaction. `exec` is read from the step trace. Each receipt satisfies `gasUsed = 21000 + max(4z+16n+exec, 10(z+4n))` over the calldata's zero and nonzero bytes. The trace's KECCAK256 count equals the ledger verifier-hash count for all 11 sets. Validation: unmodified upstream C7/C13 accept the same signatures (exec 95,803 / 106,672 vs generated 96,219 / 106,123).

## 3. Results (C7 shape; track gas = `max(40B, 16B+exec)`)

| set | B | hashes | proxy exec | exec | track gas proxy -> measured | real tx gas, 5 signatures |
|---|---|---|---|---|---|---|
| 2^16 gas floor (PR 156) | 3348 | 231 | 80,979 | 61,026 | 134,547 -> 133,920 | 158,240-158,480 |
| 2^16 byte floor (PR 187) | 3044 | 314 | 97,098 | 68,072 | 145,802 -> 121,760 | 146,270-146,450 |
| 2^20 gas floor (PR 157) | 3720 | 299 | 94,185 | 76,423 | 153,705 -> 148,800 | 173,210-173,480 |
| 2^20 mixed (PR 201) | 3224 | 440 | 121,567 | 88,923 | 173,151 -> 140,507 | 162,807-162,927 |
| C7 baseline | 3704 | 450 | 123,509 | 96,219 | 182,773 -> 155,483 | 177,699 |

Five of 11 measured sets are shown; the full table (incl. PR 142/162/166 sets, C13 shape) is `results.md` in the harness. Over all 11 sets the proxy exceeds C7-shape exec by 16.7-29.9% and misses C13-shape exec by -13.0% to +12.1%.

(A) At 2^16, inside the credited byte-floor box (PR 183: `B >= 3,044`), track gas is at least `40*3,044 = 121,760`. The 3,044 B witness reaches it because `16*3,044 + 68,072 <= 121,760` (needs exec <= 73,056). Under this normalized formula the minimum is 121,760, versus the proxy floor 134,547.
(B) At 2^20 the 3,224 B set gives an upper bound of 140,507 (proxy floor 153,705).
(C) Real transactions: the byte-floor witnesses are cheaper (rows above). The 2^16 gas-floor witness is floor-bound, so for a fixed calldata string (fixed ABI framing and zero bytes) no verifier can lower its cost. Other signatures change zero bytes, about 240 gas here.

## 4. Limits

Measured gas is for these implementations and settings only. A cheaper verifier can only lower the upper bounds. Lower-layer and FORS values come from a deterministic PRF, not a full upstream signer. The top layer is a genuine XMSS tree. This is not a security result and does not resolve the aggregation objective.

## 5. Reproduce the 3,044 B row

Test vector (`mini/sign1.py` below, deterministic, ~35 s): pkSeed `0x1e69e043389a10e7f80828a79a5dfd5b` + 16 zero bytes, pkRoot `0x36b37d3281175cada08f4a2f919aff9b` + 16 zero bytes, message `0x0f09850c763d14e62c9276a2f8518190be36e35407421652b1697886ffa9a7e4`, sig (3,044 B) sha256 `d53f966454db1b34409b9fa1cc2da81d04b2a3c4064303ca1612c552b2c6e002`, counter 87959. Body of `verify(bytes32 pkSeed, bytes32 pkRoot, bytes32 message, bytes calldata sig) external pure returns (bool valid)` inside `assembly {}`:

```
let N_MASK := 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF00000000000000000000000000000000
if iszero(eq(sig.length, 3044)) { revert(0, 0) }
if or(iszero(eq(pkSeed, and(pkSeed, N_MASK))), iszero(eq(pkRoot, and(pkRoot, N_MASK)))) { revert(0, 0) }
let seed := pkSeed
let root := pkRoot
mstore(0x00, seed)
mstore(0x20, root)
mstore(0x40, and(calldataload(sig.offset), N_MASK))
mstore(0x60, message)
mstore(0x80, not(0))
let digest := keccak256(0x00, 0xA0)
if and(shr(136, digest), 0xfffff) { mstore(0x00, 0) return(0x00, 0x20) }
let htIdx := and(shr(156, digest), 0x1fff)
let sigBase := sig.offset
let idxLeaf0 := and(htIdx, 0x1fff)
let idxTree0 := shr(13, htIdx)
let forsBase := or(shl(128, idxTree0), or(shl(96, 3), shl(64, idxLeaf0)))
let dVal := digest
let authPtr := add(sigBase, 160)
for { let i := 0 } lt(i, 8) { i := add(i, 1) } {
 let tIdx := or(shl(17, i), and(dVal, 0x1ffff))
 dVal := shr(17, dVal)
 mstore(0x20, or(forsBase, tIdx))
 mstore(0x40, and(calldataload(add(sigBase, add(16, shl(4, i)))), N_MASK))
 let node := and(keccak256(0x00, 0x60), N_MASK)
 let heightAdrs := forsBase
 let authEnd := add(authPtr, 272)
 for { } lt(authPtr, authEnd) { authPtr := add(authPtr, 16) } {
  let s := shl(5, and(tIdx, 1))
  tIdx := shr(1, tIdx)
  heightAdrs := add(heightAdrs, 0x100000000)
  mstore(0x20, or(heightAdrs, tIdx))
  mstore(xor(0x40, s), node)
  mstore(xor(0x60, s), and(calldataload(authPtr), N_MASK))
  node := and(keccak256(0x00, 0x80), N_MASK)
 }
 mstore(add(0x80, shl(5, i)), node)
}
mstore(0x20, or(forsBase, shl(17, 8)))
mstore(0x40, and(calldataload(add(sigBase, 144)), N_MASK))
mstore(0x180, and(keccak256(0x00, 0x60), N_MASK))
mstore(0x40, seed)
mstore(0x60, or(shl(128, idxTree0), or(shl(96, 4), shl(64, idxLeaf0))))
let currentNode := and(keccak256(0x40, 0x160), N_MASK)
let idxTree := htIdx
let sigPtr := add(sigBase, 2336)
{
 let idxLeaf := and(idxTree, 0x1fff)
 idxTree := shr(13, idxTree)
 let wotsAdrs := or(shl(224, 0), or(shl(128, idxTree), shl(64, idxLeaf)))
 let countPtr := add(sigPtr, 496)
 mstore(0x20, wotsAdrs)
 mstore(0x40, currentNode)
 mstore(0x60, shr(224, calldataload(countPtr)))
 let d := keccak256(0x00, 0x80)
 if iszero(lt(d, 0xfffffffffffffffffffffffffffffffea019dbf6acc4c736e78266c100000000)) { mstore(0x00, 0) return(0x00, 0x20) }
 d := mod(d, 0x268612632a32d73f994f8d19c80000000)
 let digitSum := 0
 let outPtr := 0x80
 for { } lt(sigPtr, countPtr) { sigPtr := add(sigPtr, 16) } {
  let digit := mod(d, 18)
  d := div(d, 18)
  digitSum := add(digitSum, digit)
  mstore(0x40, and(calldataload(sigPtr), N_MASK))
  let adrsEnd := or(wotsAdrs, 17)
  for { let adrs := or(wotsAdrs, digit) } lt(adrs, adrsEnd) { adrs := add(adrs, 1) } {
   mstore(0x20, adrs)
   mstore(0x40, and(keccak256(0x00, 0x60), N_MASK))
  }
  mstore(outPtr, mload(0x40))
  outPtr := add(outPtr, 0x20)
  wotsAdrs := add(wotsAdrs, 0x100000000)
 }
 if iszero(eq(digitSum, 375)) { mstore(0x00, 0) return(0x00, 0x20) }
 mstore(0x40, seed)
 mstore(0x60, or(shl(224, 0), or(shl(128, idxTree), or(shl(96, 1), shl(64, idxLeaf)))))
 let merkleNode := and(keccak256(0x40, 0x420), N_MASK)
 let treeAdrs := or(shl(224, 0), or(shl(128, idxTree), shl(96, 2)))
 let mIdx := idxLeaf
 let merklePtr := add(countPtr, 4)
 sigPtr := add(merklePtr, 208)
 for { } lt(merklePtr, sigPtr) { merklePtr := add(merklePtr, 16) } {
  let s := shl(5, and(mIdx, 1))
  mIdx := shr(1, mIdx)
  treeAdrs := add(treeAdrs, 0x100000000)
  mstore(0x20, or(treeAdrs, mIdx))
  mstore(xor(0x40, s), merkleNode)
  mstore(xor(0x60, s), and(calldataload(merklePtr), N_MASK))
  merkleNode := and(keccak256(0x00, 0x80), N_MASK)
 }
 currentNode := merkleNode
}
valid := eq(currentNode, root)
mstore(0x00, valid)
return(0x00, 0x20)
```

Signer:

```python
# d=1 test-vector signer for K=9 A=17 Z=20 (u,w,l,S)=(13,18,31,375). pip install pycryptodome
from Crypto.Hash import keccak
K,A,Z,u,w,l,S=9,17,20,13,18,31,375;T=b'pq-gas-v2/Q16Bytes';M=w**l;LIM=2**256//M*M
def kk(b):h=keccak.new(digest_bits=256);h.update(b);return int.from_bytes(h.digest(),'big')
H=lambda x:x.to_bytes(32,'big');N=lambda x:x&~(2**128-1)
def th(a,*v):return N(kk(H(sd)+H(a)+b''.join(map(H,v))))
c=0
def rnd():
 global c;c+=1;return N(kk(T+c.to_bytes(8,'big')))
def digs(d):x=d%M;return[x//w**i%w for i in range(l)]
def ch(a,v,s,n):
 for j in range(s,s+n):v=th(a|j,v)
 return v
def wpk(f,e):return th((1<<96)|(f<<64),*e)
sd=rnd();msg=kk(T+b'message')
sk=[[rnd() for _ in range(l)] for _ in range(1<<u)]
lv=[wpk(f,[ch((f<<64)|(i<<32),sk[f][i],0,w-1) for i in range(l)]) for f in range(1<<u)];tr=[lv]
for h in range(1,u+1):p=tr[-1];tr.append([th((2<<96)|(h<<32)|j,p[2*j],p[2*j+1]) for j in range(len(p)//2)])
rt=tr[u][0];i=0
while 1:
 R=N(kk(i.to_bytes(8,'big')+b'R'));dg=kk(H(sd)+H(rt)+H(R)+H(msg)+H(2**256-1))
 if (dg>>(K-1)*A)%2**Z==0:break
 i+=1
f0=dg>>((K-1)*A+Z)&(2**u-1);fb=(3<<96)|(f0<<64);sec=[rnd() for _ in range(K)];au=[];ro=[]
for t in range(K-1):
 x=dg>>(t*A)&(2**A-1);n=th(fb|(t<<A)|x,sec[t])
 for h in range(A):
  s=rnd();au.append(s);x2=x>>1;n=th(fb|((h+1)<<32)|(t<<(A-1-h))|x2,*((n,s) if x%2==0 else (s,n)));x=x2
 ro.append(n)
ro.append(th(fb|((K-1)<<A),sec[K-1]));cur=th((4<<96)|(f0<<64),*ro);wa=f0<<64;n=0
while 1:
 d=kk(H(sd)+H(wa)+H(cur)+H(n))
 if d<LIM and sum(digs(d))==S:break
 n+=1
g=digs(d);v=[ch(wa|(i<<32),sk[f0][i],0,g[i]) for i in range(l)]
B=lambda x:(x>>128).to_bytes(16,'big')
sig=B(R)+b''.join(map(B,sec+au+v))+n.to_bytes(4,'big')+b''.join(B(tr[h][(f0>>h)^1]) for h in range(u))
print('0x%064x'%sd,'0x%064x'%rt,'0x%064x'%msg,'0x'+sig.hex())
```

Run `cast send <addr> $(cast calldata 'verify(bytes32,bytes32,bytes32,bytes)' <4 printed values>)` on `anvil --hardfork prague --steps-tracing`. Expected: valid, exec 68,072, 314 KECCAK256. The full harness (both generators, all signatures, compressed traces, results) is at DikaCream/post-quantum-signatures@5f7d8eb9 (branch measured-gas-harness).
