# A pinned full-block audit of leanVM aggregation

This note connects the track's public leanXMSS parameter bridge in [PR #39](https://github.com/MuncleUscles/post-quantum-signatures/pull/39) to the current full-block aggregation statements and benchmark published by [leanEthereum/leanVM](https://github.com/leanEthereum/leanVM). It pins upstream commit `bf12670566d87b623d5d66f362558a754e01a342` (2026-11-30), which is dual licensed MIT or Apache-2.0.

The result is an audit and integration, not a new SNARK proof. The reproduction program below authenticates the exact upstream source files, checks the named theorem, axiom, capacity, benchmark and limitation commitments in those files, and recomputes the track comparison. It does not rebuild leanVM or independently rerun the benchmark.

## Formal statement reached by the current source

At the pinned commit, `Statement.Corollaries` contains two composed end statements:

- `AggregateSound`: except with leanVM's stated knowledge-soundness bound, an accepted proof for the deployed guest is explained by an extracted execution whose decoded node witness satisfies `NodeRelation`, or by a deployed Keccak-256 collision.
- `GuestProverComplete`: for a node satisfying `NodeRelation` and `DeployedLimits`, the honest guest prover fails or is rejected with probability at most $2^{-256}$ in the random-permutation experiment, unless a child proof exhibits an opening collision.

`LeanVM.corollaries_hold` derives both from `LeanVM.theorems_hold`. The source contains kernel guard messages recording exactly the standard axioms `propext`, `Classical.choice`, and `Quot.sound` for both declarations. This is stronger and more directly block-facing than PR #39: that earlier contribution imported leanXMSS's coefficient theorem and signature accounting, and explicitly did not import aggregation soundness, recursion, the Rust implementation or benchmarks.

The completeness theorem is bounded by the deployed capacities recorded by `NodeRelation` and `DeployedLimits`: at most 16 children, $2^{17}$ claims in the children's lists, 2,048 raw leanXMSS signatures and 512 raw leanSPHINCS signatures. These are simultaneous interface bounds, not a statement that every extremal combination fits the prover's practical resource budget.

## Concrete 1,400-signature point

The pinned README reports the following command and result for the experimental prover:

| Quantity | Published value |
| --- | ---: |
| leanXMSS signatures | 1,400 |
| VM cycles | 1,141,666 |
| Proof size | 203.6 KiB |
| Proving time | 0.702 s |
| Peak memory | 4.682 GiB |
| Throughput | 1,994.397 signatures/s |
| Verification time | 5.416 ms |

PR #39's public formal artifact checks 2,404 bytes and 186 Keccak-f permutations per individual leanXMSS signature. At 1,400 signatures that is 3,365,600 raw signature bytes (3,286.71875 KiB) and 260,400 individual-verification permutations. Dividing by the README's rounded 203.6 KiB proof size gives an indicative $16.143\times$ reduction in signature/proof payload. This compares only the 1,400 raw signature byte strings with the reported proof byte string. It excludes public inputs, wallet keys, transaction data, framing, authentication paths and any setup or verifier material, and the published proof size is rounded to one decimal KiB.

The benchmark therefore supplies a useful concrete answer to the track's block-verification question: one proof can replace the repeated signature witnesses while keeping validator proof verification in the millisecond range. It does not by itself establish an end-to-end blockchain cost win; public-input hashing, authentication and prover infrastructure remain outside this comparison.

## Security and implementation boundary

The pinned `LIMITATIONS.md` is unusually explicit. The formal result is for classical adversaries in an ideal Keccak-f[1600] random-permutation model. It proves one aggregation step, not recursive composition over a whole tree. It assumes no Keccak-256 collision is found in the guest execution. The Rust verifier and prover are tested against Lean rather than proved equal to it. Completeness assumes an adequate node witness and does not prove that an honest implementation always constructs the batching hints or that the Rust root verifier accepts them. Knowledge soundness extracts some valid execution, not necessarily the committed one. The repository also labels the current leanXMSS parameters non-definitive and the implementation not production ready.

Consequently, the appropriate track claim is a pinned, formally stated one-node aggregation result plus a reproducible snapshot of a practical benchmark—not a production-security or post-quantum proof claim.

## Reproduction

Clone leanVM at the pinned commit, then pass its root to this Python 3 standard-library program. It checks the Git revision, exact SHA-256 of ten source/license files, the theorem and corollary names, the allowed-axiom guards, deployed limits, benchmark fields, explicit limitations, and the arithmetic above.

```python
from decimal import Decimal
from hashlib import sha256
from pathlib import Path
import subprocess
import sys

root = Path(sys.argv[1]).resolve()
commit = "bf12670566d87b623d5d66f362558a754e01a342"
got = subprocess.check_output(
    ["git", "-C", str(root), "rev-parse", "HEAD"], text=True
).strip()
assert got == commit, (got, commit)

expected = {
    "formal/Statement/Theorems.lean":
        "f7d9697eb0a1149a879084193580afb49ec17c53f469f0db9c8ca0fbd040ece3",
    "formal/Statement/LeanVmGuestCompleteness.lean":
        "299caecfdc4cdb2ded8c1b10d94eae791d6f39cfbd791ab7a815ae16bcfbb9f4",
    "formal/Statement/LeanVmGuestBatching.lean":
        "bfa50b1805f05d73e172b366c758bc41a84c69c8c64c03b7440ce0f970e7df51",
    "formal/Statement/Corollaries.lean":
        "d13e65d36964d1850ee0c2cffb1bd45d07eb5840069c9d46740607048e0b05b3",
    "formal/lean_vm/LeanVM/Corollaries.lean":
        "a3c00d011744de8391d562e5c6f36c333f25180002d5dda4296cb18c6b4ab9d2",
    "formal/lean_vm/LeanVM.lean":
        "bd9aa915a7a37c9276c8f91802a35ec7735a1b97e458fa8b2f409e7b04901da9",
    "formal/LIMITATIONS.md":
        "ed6c5d9d69094cc6f3008c9f792b48e6676f241d4722a9b516c4ea400138b85e",
    "README.md":
        "0d5432c140108780734254df9754c0a5decb8a5ff70ee18f2d0c9c4973a58396",
    "LICENSE-MIT":
        "a6c93f24f002f1f83604f5b728f6f7ef58dcfd9ab4d7201971b0dc8ceb36e09f",
    "LICENSE-APACHE":
        "ef978bc43daeb1015261f2a57aaad1b76e564836209beca219f2f8d485950f37",
}
texts = {}
for name, digest in expected.items():
    data = (root / name).read_bytes()
    assert sha256(data).hexdigest() == digest, name
    texts[name] = data.decode()

cor = texts["formal/Statement/Corollaries.lean"]
proof = texts["formal/lean_vm/LeanVM.lean"]
limits = texts["formal/LIMITATIONS.md"]
complete = texts["formal/Statement/LeanVmGuestCompleteness.lean"]
batching = texts["formal/Statement/LeanVmGuestBatching.lean"]
readme = texts["README.md"]

for needle in (
    "def AggregateSound", "def GuestProverComplete",
    "knowledgeSoundnessBound Q", "≤ (2 : ℝ≥0∞)⁻¹ ^ 256",
):
    assert needle in cor, needle
for theorem in ("LeanVM.theorems_hold", "LeanVM.corollaries_hold"):
    assert f"theorem {theorem}" in proof
    assert (f"'{theorem}' depends on axioms: "
            "[propext, Classical.choice, Quot.sound]") in proof
assert "def maxRecursions : ℕ := 16" in batching
for needle in (
    "atMost2Pow17ChildClaims", ").sum ≤ 2 ^ 17",
    "witness.xmssSignatures.length ≤ 2048",
    "witness.sphincsSignatures.length ≤ 512",
):
    assert needle in complete, needle
for needle in (
    "Recursion composes", "Classical adversaries only, no quantum security",
    "tested against the Lean, not proved equal to it",
    "not proved that an honest prover can always build the batching hints",
    "not necessarily the committed one",
):
    assert needle in limits, needle
for needle in (
    "aggregation, 1,400 leanXMSS signatures", "1,141,666 = 2^20.123",
    "203.6 KiB", "0.702 s", "4.682 GiB", "1,994.397 signatures/s",
    "5.416 ms",
):
    assert needle in readme, needle

raw_bytes = 1400 * 2404
raw_kib = Decimal(raw_bytes) / 1024
individual_permutations = 1400 * 186
ratio = Decimal(raw_bytes) / (Decimal("203.6") * 1024)
assert raw_bytes == 3365600
assert raw_kib == Decimal("3286.71875")
assert individual_permutations == 260400
assert Decimal("16.14") < ratio < Decimal("16.15")
print(commit, raw_bytes, raw_kib, individual_permutations, ratio)
```

## Provenance

The theorem statements, proof implementation, benchmark and licenses are the work of the leanEthereum/leanVM contributors and are used here by citation and source authentication, not copied into the track. PR #39 supplies the public leanXMSS byte and permutation constants. This note's original work is the exact current-commit audit, the formal-statement/capacity/limitation map, and the track-specific block arithmetic. A separate research agent searched current formal hash-signature and aggregation work and found no published deterministic zero-error 132-chain construction or stronger non-overlapping block result.
