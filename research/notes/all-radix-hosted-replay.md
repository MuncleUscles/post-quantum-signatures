# Standalone hosted replay of the global all-radix SPHINCS− theorem

## Scope

This note audits the one open PnP objective that the `post-quantum-signatures` brief names explicitly:

> "Open targets: a standalone hosted replay of that global theorem …"

The theorem is `SignatureSize.full_word_minima` in
`hrishikeshio/post-quantum-signatures@e82a5546`, file
`certificates/all-radix-floor/global/Global.lean` (197,424 bytes). Its recorded standalone replay is
`global-replay.json` (source SHA-256
`029f285a94d25602a04e10039d40add292cfb5b36197faa4cf70bcd06a27a9b1`; export SHA-256
`19916025224512ed01608a7d3306f042ab7591b984cf4809d26cbd117408fa09`; 10,301 reachable
declarations; six kernels; 1,037.5 s). This note does **not** claim to have re-run that Docker replay. It
checks the published arithmetic and then identifies the concrete bundle/credit gap that prevents the
existing hosted PnP tooling from accepting the certificate as-is.

## Arithmetic check of the two advertised minima

The external theorem's own `bytes` definition is

`bytes d u k m l = 32 + 16*(k+m) + d*((l+u)*16+4)`, with `u = h/d`.

For the 65,536-query witness `(h,d,k,a,w,l,S,m) = (24,2,9,13,24,28,480,83)`:

- `32 + 16*(9+83) = 32 + 1,472 = 1,504`;
- `d*((l+u)*16+4) = 2*((28+12)*16+4) = 2*644 = 1,288`;
- total `1,504 + 1,288 = 2,792` bytes.

For the 1,048,576-query witness `(24,2,8,16,22,29,450,95)`:

- `32 + 16*(8+95) = 32 + 1,648 = 1,680`;
- `d*((l+u)*16+4) = 2*((29+12)*16+4) = 2*660 = 1,320`;
- total `1,680 + 1,320 = 3,000` bytes.

Both advertised values therefore match the formula in `Global.lean`; the table's `m` column is the
FORS byte helper count, not the FORS height `a`. Capacity also holds on the stated full-word model:
`24^28 > 2^128` and `22^29 > 2^128`. These are arithmetic checks only; they do not re-prove
`IsLeast`, the exhaustive parameter boxes, or the 10,301-declaration kernel replay.

## Why the existing PnP track cannot simply host it

`pr-137` hosted only `SingleTree.result` (the single-tree `d = 1` PORS+FP bound, 2,804 / 3,012 bytes).
The global `d >= 1` theorem is strictly larger: `source-pins.json` lists 13 source-pinned components:

`SingleTree.result`, `PorsGeometry.many_layers`, `PorsDouble.geometry`, `PorsEndpoints.packed`,
`PorsOrder.risk_antitone`, `PorsTwo.secure`, `TermPors.terminal`, `PorsModel.terminal`,
`PorsFloor.result`, `ForsRisk.fors_floor`, `PorsWords.actual_witness_counts`, `PorsProof.result`,
`PorsUpper.result`.

The current hosted track's full-Lean policy imposes `source <= 30,000` bytes, `maxImports = 8`,
`maxDirect = 4`, `maxImported = 8`, `maxClosure = 262,144` bytes and `maxDepth = 4`. The root
`Global.lean` is 197,424 bytes and has 13 direct components. Neither the source cap nor the direct
import cap admits a one-file host. Even if all 13 components were credited, a single root cannot import
all of them: one needs a binary intermediate DAG, and the components are not currently credited PnP
bundles (only `SingleTree.result` is hosted).

The external `global-replay.json` is evidence for the external repository, not a PnP `full-lean`
bundle: it is a 52,037,069-byte export report, not a source bundle under the 30,000-byte cap. The
checker can verify a submitted Lean source; it cannot turn a JSON replay report into a hosted theorem.

## Minimal integration path

1. Host the missing component bundles in dependency order, starting with the already-hosted
   `SingleTree.result`; each must carry its own credited PnP record and source-pin hash.
2. Build a **binary** intermediate DAG respecting `maxDirect = 4` and `maxDepth = 4`; do not attempt
   a 13-way root import.
3. Add a final wrapper whose theorem is exactly `SignatureSize.full_word_minima` and whose source is
   under 30,000 bytes; the wrapper must import the intermediate nodes, not restate 197 KB of helpers.
4. Only then can `pnp preflight` replace the external report with a hosted six-checker result.

## Conclusion

The global theorem is mathematically certified in its external fork and its advertised numerical
witnesses are arithmetically consistent with `Global.lean`. The blocker to the named open target is
not the theorem's truth; it is the PnP bundle/credit layout: 13 unhosted components, a 197 KB root
source, and Policy v6 caps of 30 KB source, 8 imports, 4 direct imports and depth 4. A standalone
hosted replay is therefore an integration project, not a copy of `Global.lean`.
