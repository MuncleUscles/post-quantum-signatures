# ethpq.org — Track 1: CORRECTION v2 — pr-119 "insecure" is withdrawn; corrected SPHINCS+ floors

**Submission type:** research note (not a compiled Lean proof).
**Track:** Post-Quantum Signature Aggregation — flagship: exact proven SPHINCS+ floor N*, Regime A (verifier ≤ 450, signer ≤ 10M, n = 16, z = a).
**Date:** 2026-12-05. **Version:** v2 (corrects the v1 draft of the same date, never filed; v1 preserved alongside). **Account / wallet:** jejeje26 / `0x1789E592023c9229Ff966E8da7F17646d6A8bf33`
**Status:** DRAFT (condensed for the 12,000-byte cap — §9.3). Not submitted; no signature, payment, or account created.

## 0. Summary of claims
1. **The v1 draft was wrong about pr-119; its headline is withdrawn.** The v1 tuple (h=20, d=2, a=15, k=7, w=8, S_wn=170) does not exist. The correct pr-119 — native record `pr-119-5272d20edcaf-561e2b64d022`, PR #119 (credited 240/300) — is **(h=26, d=2, k=7, a=17, z=17, w=24, v=34, T=660)**, signing 15,351,808. It achieves **128.00 bits at q_s = 2^16 under BOTH predicates** (plain FORS and FORS+C). **"pr-119 insecure" does NOT survive. pr-119 is secure at the track's bar (2^16).** It falls short only at 2^20 (plain 123.96, FORS+C 124.41), outside the ladder's bar (§1).
2. **l (v) is FREE, not `ceil(128/log2 w)`.** pr-119 uses l=34 for w=24 (ceil gives 28). T (S_wn) is likewise free.
3. **Regime A and the ladder are different acceptances, with two different "signing" numbers.** Regime A caps **costs.sage** `compute_signing_time` at 10M and imposes **no** ν ≥ 2^112 floor and **no** grinding ≤ 2^18 cap (those belong to the ladder). The ledger's `signingHashes` (anchor formula, §2) is a different, smaller number omitting the WOTS search.
4. **Corrected floors (FORS+C ≥ 128, costs.sage signing ≤ 10M, ops ≤ 450): 3,272 B at 2^20 (all d)** — #128's w20Opt, confirmed; **3,144 B at 2^16, d ≥ 2** (w=20 — 64 B below #128's 3,208 B); **3,108 B at 2^16, d ≥ 1** (fills #128's d = 1 gap); **3,288 B both-predicates audit** (w=20; 3,352 B if power-of-2 w only).
5. **Ladder smallest size 2,548 B is NOT a Pareto improvement** — its signing is ~10^4× pr-119's (§6). pr-119 remains the best credited Pareto point.
## 1. Which acceptance applies where (the v1 draft's central confusion)
- **The ladder (README line 49).** Pareto improvement over C13/pr-111/pr-119. Criteria: ≥ 128-bit **conditional (FORS+C)** security at q ≥ 2^16, **grinding `d·(2^128/ν) + 2^a ≤ 2^18`**, ν ≥ 2^112. **No signing/verifier cap.** pr-119 is credited here (240/300).
- **Regime A (README lines 30–32, the exact-floor goal).** **verifier ≤ 450 AND signing (costs.sage) ≤ 10M, at q_s = 2^16 AND 2^20, all d ≥ 1 (and d ≥ 2)**, with ≥ 128-bit FORS+C security. **No grinding cap, no ν floor** — the WOTS search cost is bounded through the signing cap. #128 proved 3,272 B (@2^20) and 3,208 B (@2^16, d ≥ 2, power-of-2 WOTS).
- **The track's acceptance predicate is FORS+C (ConditionalSec128), not plain FORS.** The README states it; `security.sage`'s `compute_all_results()` asserting with plain FORS is the study script's internal check. The v1 draft treated plain FORS as "the acceptance model" — corrected here. The both-predicates audit (§5, row 4) is a stricter robustness check.
## 2. Model (exact formulas used)
Scheme: SPHINCS+ with WOTS+C and FORS+C (`W+C_F+C`), n = 16 bytes, counter 4 bytes, randomness 32 bytes. **`l (= v) is free**, `l ≥ ceil(128/log2 w)`; **`T (= S_wn)` is free** subject to the caps.
- **Size:** `sigBytes = 32 + 16·(k−1)·(a+1) + d·((l + h/d)·16 + 4)`, `h % d == 0`.
- **Verifier cost** (ledger "verifier hashes" = calibrated `estimate_contract_verify_gas` ops): `ops = [(k−1)·(a+1) + 3] + d·[((w−1)·l − T + 2) + h/d]`. Cap: `ops ≤ 450`.
- **Signer cost — TWO definitions.** (a) **costs.sage `compute_signing_time` (Regime A cap; #128's number; `nconsigny/EVM-SPHINCs-Parameters@00d42449`):** `signing_C = d·[2^(h/d)·(l + l·(w−1) + 1) + (2^(h/d) − 1)] + d·ceil(w^l / ν(l, T, w)) + (k−1)·(3·2^a − 1) + 1 + 2^(a+1)`, ν = exact count of base-w length-l digit strings summing to T. Cap: `signing_C ≤ 10,000,000`. **Verified:** w20Opt 9,946,701, w16D2Opt 9,823,623 (match #128 exactly). (b) **Anchor `signingHashes` (ledger records):** `signing_A = d·[2^(h/d)·l·w + (2^(h/d) − 1)] + [k·2^(a+1) + 2^a + 2]` — reverse-engineered here; reproduces **all four** ledger signing numbers exactly (C13 3,940,352; pr-111 2,164,736; pr-119 15,351,808; pr-124 10,371,072). It omits the WOTS search (`w^l/ν`) and the Thl (+1) term. The ledger records use (b); Regime A's 10M cap uses (a). For w=24, l=34 they diverge — pr-119's (a) is 32,302,947,228,447 while its (b) is 15,351,808. **pr-119 does NOT satisfy Regime A's signing cap under (a) — but it is a ladder submission, and the ladder caps anchor grinding, not costs.sage signing.**
- **Anchor grinding (ladder cap):** `grind_A = d·(2^128/ν) + 2^a ≤ 2^18 = 262,144`. pr-119: 261,059 ✓.
- **Security:** plain FORS (`security.sage`): `σ = Σ_r C(q_s,r)·2^(−r·h)·(1−2^(−h))^(q_s−r)·(1−(1−2^(−a))^r)^k`, `bits = −log2(max(2⁻¹²⁸, σ))`. **FORS+C** (README, ConditionalSec128 — **the track's acceptance predicate**): same sum with `2^(−z)·(1−(1−2^(−a))^r)^(k−1)`, `z = a`.
- **T choice:** for each (h,d,a,k,l,w) the sweep takes the **largest T with signing_C ≤ 10M** (minimising ops); feasible if that minimum ops ≤ 450.
## 3. Validation — the model reproduces the ledger exactly (corrected pr-119)

| entry | tuple (h,d,a,k,w,l,T) | size (B) | ops | signing_A | signing_C | plain 2^16/2^20 |
|---|---|---|---|---|---|---|---|
| C13 | 24,2,16,8,8,43,151 | **3,704** ✓ | **450** ✓ | 3,940,352 ✓ | 4,341,828 ✓ | 128.00/128.00 | 128.00/128.00 |
| pr-111 | 20,2,16,8,16,32,335 | **3,288** ✓ | **436** ✓ | 2,164,736 ✓ | 2,678,260 ✓ | 128.00/115.98 | 128.00/118.22 |
| **pr-119** | **26,2,17,7,24,34,660** | **3,272** ✓ | **385** ✓ | **15,351,808** ✓ | 32,302,947,228,447 | **128.00/123.96** | **128.00/124.41** |
| w20Opt (#128) | 24,2,18,7,16,32,344 | 3,272 | 417 | 8,134,656 | **9,946,701** ✓ | 128.00/127.37 | 128.00/128.00 |

Sizes, ops, and ledger signing_A match exactly for C13, pr-111, pr-119 (pr-124: signing_A 10,371,072, signing_C 11,161,077 — above the 10M cap). signing_C matches the study's 4.34M (C13) and #128's exact Finset.card counts. Security code also validated on `security.sage`'s SPHINCS+-128f demo: **128.00 bits**.

## 4. Finding 1 — the pr-119 "insecure" headline is withdrawn
Correct pr-119 is `(h=26, d=2, a=17, k=7, w=24, l=34, T=660)`. FORS entropy `k·a = 119` (v1 said 105 — wrong tuple); `h + a·k = 145`, clearing the 144 required at 2^16. The r = 1 forgery term is `2^16 · 2^(−26) · (2^(−17))^7 = 2^(−129)` (plain; FORS+C gives the identical 2^(−129) at r = 1) — below 2⁻¹²⁸, so the full sum gives **128.00 bits (plain) / 128.00 bits (FORS+C) at q_s = 2^16**. The v1 numbers (106.4 / 107.3) came from the nonexistent tuple and are withdrawn. At 2^20 the r = 1 term is 2⁻¹²⁵ and the sum gives **123.96 / 124.41** — below 128, but 2^20 is outside the ladder's bar and pr-119 is a ladder submission. Grinding 261,059 ≤ 2^18 ✓, ν = 2^112.01 ≥ 2^112 ✓. **pr-119 is secure where it counts. The 3,272 B figure stands as a valid ladder point.**
## 5. Finding 2 — the corrected floors
| # | floor | tuple (h,d,a,k,w,l,T) | size | ops | signing_C | plain 2^16/2^20 | FORS+C 2^16/2^20 |
|---|---|---|---|---|---|---|---|
| 1 | Regime A @2^20, all d | 24,2,18,7,16,32,344 | **3,272** | 417 | 9,946,701 | 128.00/127.37 | 128.00/128.00 |
| 2 | Regime A @2^16, d ≥ 2 | 20,2,18,7,20,30,422 | **3,144** | 437 | 9,569,233 | 127.37/116.22 | **128.00**/118.33 |
| 3 | Regime A @2^16, d ≥ 1 | 13,1,16,10,32,26,600 | **3,108** | 377 | 9,917,615 | 124.80/89.53 | **128.00**/96.62 |
| 4 | Both-predicates audit | 24,2,16,8,20,30,422 | **3,288** | 446 | 9,532,368 | **128.00/128.00** | **128.00/128.00** |

- **Row 2 beats #128's power-of-2 floor by 64 B** (3,144 vs 3,208). #128's proof is restricted to power-of-2 WOTS (`IsPow2Wots`) and **w=20 is not a power of 2**. The README does not restrict w to powers of 2, so 3,144 B is a valid Regime-A witness — but a proven-floor claim needs the Lean formalisation extended beyond `IsPow2Wots`. #128's w16D2Opt (3,208 B) is 3rd in my sweep. **Non-power-of-2 w yields a smaller floor.**
- **Row 3 fills #128's d = 1 gap.** #128 claimed the 2^16 floor only for d ≥ 2; the d = 1 floor is smaller (3,108 B). It passes FORS+C at 2^16 but fails plain FORS (124.80) — a Regime-A floor point, not a both-predicates point. The v1 draft listed this (h,d,a,k,w,l) as a "near-miss" under plain FORS; under FORS+C it IS a valid 2^16 d = 1 floor point.
- **Row 4 is the v1 audit contract corrected.** The v1 floor was 3,352 B because l was fixed to ceil and w was restricted to powers of 2. With l free and w=20 allowed, the both-predicates floor is **3,288 B — 64 B smaller**. Restricted to power-of-2 w the floor is still **3,352 B** (w=16, T=330, 58% of cap).
## 6. The ladder: 2,548 B is not a Pareto improvement over pr-119
Under the ladder's criteria (FORS+C ≥ 128 at 2^16, grind_A ≤ 2^18, ν ≥ 2^112, no signing cap), the smallest size is **2,548 B** `(h=26, d=1, a=17, k=7, w=128, l=23, T=2623)` — but its signing is **197,637,570,561 (anchor) / 530,042,180,632,364 (costs.sage)**, ~10^4× pr-119's. **pr-119 remains the best credited Pareto point.**
## 7. Predicate sensitivity (corrected)
The two predicates agree on pr-119 at the track's bar (both 128.00 at 2^16) and agree it fails at 2^20 (123.96 vs 124.41 — a 0.45-bit gap). But they disagree on near-boundary tuples by enough to flip acceptance: §5 row 3 (3,108 B) is 124.80 plain vs **128.00** FORS+C at 2^16; §5 row 2 (3,144 B) is 127.37 plain vs **128.00** FORS+C at 2^16. **Recommendation to the track (unchanged from v1): state one predicate in the acceptance path.**
## 8. Method and reproducibility
Sweep: h ∈ 8..40, d ∈ {1..6} (h % d == 0), a ∈ 4..24, k ∈ 2..24, w ∈ {4, 6, 8, 12, 16, 20, 24, 32, 48, 64, 128, 256} (non-power-of-2 w included); l free from `ceil(128/log2 w)` to +16; T = largest with signing_C ≤ 10M. 8,660 (h,k,a) pass FORS+C ≥ 128 at 2^16 (7,818 also at 2^20); 45,304 candidates scanned for d ≥ 1 (33,937 for the 2^20 set). Feasibility: ops ≤ 450, signing_C ≤ 10M (Regime A); grind_A ≤ 2^18, ν ≥ 2^112 only for the ladder. Pure Python 3 (no SageMath here); `math.comb` exact integers, `math.lgamma` log-domain binomials (terms < 2⁻³⁰⁰ dropped after the peak). Runs in ~6 s. (script `ethpq-floor-sweep-v5.py` held by the author.) **NOT done:** no Lean proof compiled (no Lean/Mathlib toolchain on this machine).

## 9. Limitations and open questions
1. **Predicate (§7).** README states FORS+C; `security.sage` asserts with plain FORS. Floors here are claimed under FORS+C; the both-predicates floor (§5 row 4) is the stricter audit. The track should still pick one.
2. **Two signing numbers (§2).** Regime A caps costs.sage signing; the ledger records anchor signingHashes. They diverge for w=24 (pr-119: 3.2e13 vs 15.4M). The track should state which number its 10M cap binds.
3. **Condensation note.** Condensed from the author's full v2 draft (25,660 bytes) to fit the 12,000-byte .md artifact cap; no claim, number, or table row changed. **Needs the account holder's approval before filing.**
## 10. Submission status
DRAFT for the account holder's approval. Not submitted. **The v1 draft's approval does NOT carry over — the headline and floors changed.** Record: `research/submissions/sphincs-floor-correction.json` (schema v3) + this artifact, two new files in one commit, PR to `MuncleUscles/post-quantum-signatures:research`, signed claim as PR comment, Studio (chain 61999) submission.
