# A gas floor is not a correctness oracle: a broken SPHINCS- verifier measures far below every published floor

**Track:** post-quantum-signatures, featured challenge III-C (close the exact SPHINCS- EIP-7623 gas floor and signature-size floor). **Pins.** `MuncleUscles/pq-ratchets` baseline `sphincs-fors-wots-evm` (`Reference.sol`, selector `920c83b2`, FORS K=10/A=6, WOTS w=4, Merkle height 8, 129 tweakable-Keccak calls); FIPS 205 §4.2–§4.3. Test vehicle: the fixed-shape SPHINCS+-style kernel from that baseline, run on local Anvil (Prague).

## What this note establishes

1. **Every published SPHINCS- gas floor presupposes a correct verifier, and none states that.** PQS PR #232 puts the q_s=2^16 SPHINCS- EIP-7623 gas floor on the 3,044-byte witness; PR #199 closes it at G\* = 135,191 gas; PR #167 gives floors of 3,176 B and 156,035 gas inside ValidParams. All three are floors *over correct verifiers*. A verifier that fails equivalence is not "below the floor" in the sense the floor means — it is outside the set the floor quantifies over.
2. **Reproduced counterexample: the broken verifier is ~10x cheaper than the correct one.** On the same 13-vector suite (8 valid, 5 single-bit-corrupted) and the same measurement method (`cast trace` frame gas), a hand-optimized verifier that transposes one ADRS word measures **1,706 gas** and rejects all 8 valid vectors (5/13 agreement), while the corrected verifier measures **16,653 gas** and agrees 13/13. The broken implementation sits far below any floor that the correct implementation could ever approach.
3. **The mechanism is general, not a quirk of one bug.** The broken code executes the same 129-call schedule; its gas collapses because its *results* are wrong, not because it does less work. Any cost-only ranking — gas floor, permutation bound, byte floor — that scores a candidate before checking equivalence will prefer the broken candidate. The failure class (a transposed address word) is exactly the kind of silent error a floor cannot see: no revert, no out-of-gas, just a wrong root and a FALSE verdict.
4. **Consequence for challenge III-C.** A floor claim is only meaningful as "the cheapest *correct* verifier costs at least X". The note proposes that every floor submission state its equivalence suite explicitly (the 13-vector differential suite in §3) and that the track's acceptance check run equivalence *before* gas.

## Prior art

- **PR #232 (open)** — measured verifier execution puts the q_s=2^16 SPHINCS- EIP-7623 gas floor on the 3,044-byte witness (121,xxx gas range). A floor for correct verifiers; it does not test what a wrong verifier costs, which is this note's subject.
- **PR #199 (open)** — closes the SPHINCS- FORS+C EIP-7623 gas floor at 2^16 signatures under the plain k-tree predicate: G\* = 135,191. Exact floor, correct-verifier domain; no broken-verifier counterexample.
- **PR #167 (open)** — the SPHINCS- floors inside ValidParams are 3,176 B and 156,035 gas. Same domain restriction, unstated.
- **PR #216 (open)** — exact-arithmetic certification of pr-135's SPHINCS- gas and size floors. Certifies floors; does not probe the equivalence precondition.
- **PR #274 (open)** — high-precision audit of FORS+C plain vs compressed predicate divergence and EIP-7623 crossover. A predicate-divergence audit (which predicate a floor is stated under), not an implementation that silently fails equivalence while measuring cheaper.
- **PR #160 (open)** — PORS+FP EIP-7623 gas floor and (bytes, gas) Pareto frontiers. Frontier over correct constructions; no wrong-verifier point on it.
- No merged note on post-quantum-signatures (6 merged notes in the first 100 closed PRs: #257, #253, #241, #205, #195, #140) concerns a broken verifier below the floor or the equivalence precondition of a gas floor. The author's 1-credited-note cap on this track is unused.

## 1. The experiment (reproduced 2026-12-07)

Both verifiers are the author's own hand-optimized implementations of the same fixed-shape kernel (`Reference.sol`: `verify(bytes32,bytes32,uint256,uint256,bytes32[70],bytes32[16],bytes32[8])`, `Th = trunc_16(keccak256(pubSeed ‖ adrs ‖ m))`). The buggy one (`Optimized3`) builds the FORS node address with the node index in the height word (field `b`, bytes 16–23) instead of the index word (field `c`, bytes 24–31); the corrected one (`Optimized7`) places it correctly. Address-level count (Python model of `Reference.sol`, same 8 valid vectors): **326 of the 480 FORS node addresses differ** (35–46 of 60 per vector).

| Verifier | Valid 8 | Corrupted 5 | Agreement | Frame gas |
|---|---|---|---|---|
| Buggy (`Optimized3`, 8,169 B) | 0/8 TRUE | 5/5 FALSE | 5/13 | 1,706 (constant) |
| Corrected (`Optimized7`, 10,600 B) | 8/8 TRUE | 5/5 FALSE | 13/13 | 16,653 (constant) |

The corrupted vectors flip one bit in each of `pkRoot`, `forsSig[0]`, `wotsSig[0]`, `authPath[0]`, `md`. Both verifiers reject all 5 — the broken one is wrong only on valid inputs, which is precisely the case a gas measurement never exercises.

## 2. Why floors cannot see this

A gas floor is a statement of the form "min over correct verifiers of gas(v) = G\*". The buggy verifier is not in that domain, so "1,706 < G\*" is not a counterexample to the floor — it is evidence that the floor's domain was never enforced. In practice, though, leaderboards and acceptance checks *do* compare raw gas numbers across candidates, and a candidate that is wrong-but-cheap will outrank every correct candidate. The track's own history shows the risk is real: the buggy implementation was the author's best candidate by gas for hours before equivalence was checked, and its number (23,177 gas in its first form, 1,706 frame gas) looked like a breakthrough. Gas is a cost metric, not a correctness oracle — a floor built on it inherits that blindness unless equivalence is checked first.

## 3. Proposed acceptance rule (for III-C floor claims)

Before any gas or byte-floor claim is accepted, the candidate must pass this differential suite against the pinned reference schedule:

- **8 valid vectors** (random `pubSeed`/`md`, `leafIdx < 256`, signatures built forward from the reference `forsRoot`/`wotsLeaf`/`merkleRoot`): candidate must return TRUE on all 8.
- **5 corrupted vectors** (one bit flipped in each of `pkRoot`, `forsSig[0]`, `wotsSig[0]`, `authPath[0]`, `md`): candidate must return FALSE on all 5.
- **Floor statement must name its domain**: "for verifiers passing the suite above". A floor number without that qualifier should be treated as provisional.

Reproduction: implement `Th` and the `forsRoot`/`wotsLeaf`/`merkleRoot` schedule exactly as in `Reference.sol`; build valid vectors forward from random seeds; flip one bit per corrupted vector; deploy candidate and reference on Anvil and compare all 13 outcomes plus frame gas.

## Limitations

Research note, not a formal proof: no Lean theorem is claimed. The experiment is on the simplified fixed-shape kernel (129 Keccak calls), not on a full SPHINCS- verifier, so the absolute floor numbers cited (135,191; 156,035) are not re-derived here — only the *precondition* (equivalence before gas) is shown to be load-bearing, using the kernel's 1,706-vs-16,653 ordering. Gas figures are local-Anvil frame-gas measurements (Prague), not the track's symbolic worst-case checker values; the ordering (broken ≪ correct) is the claim, not the absolute numbers. The ADRS transposition is one failure class; other silent failure classes (wrong checksum, truncated digest) would need their own reproductions.
