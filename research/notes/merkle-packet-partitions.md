# Smaller Merkle authentication packets can require more packets

Consider independent verification of consecutive one-time signatures whose leaves share a complete binary authentication tree. Each packet carries at most C signatures, and each verifier starts with only the common root, public parameters and the packet. At height 20, the 1,024 leaves with indices 1 through 1,024 can be split into either 16 full packets or 17 differently aligned packets of capacity 64. The 17-packet solution saves 2,880 bytes of authentication data and 91 internal parent evaluations. Both possibilities lie on the exact size-versus-packet-count frontier.

## Cut costs

Use half-open intervals of leaf indices. Let N=2^h and let p(n) denote binary popcount. The helper digest count of an independently verified nonempty packet [a,b) is

    H(a,b) = p(a) + p(N-b).

The maximal dyadic subtrees covering the omitted prefix [0,a) have sizes given by the set bits of a. Reflection gives the corresponding suffix count. These two lists are precisely the subtree roots the verifier cannot compute using the packet's leaves. The occupied children and these helper roots form the inputs of a full binary reconstruction tree, so its parent evaluation count is H(a,b)+(b-a)-1. PR 29 provides a formal replay and counting theorem for one packet. These costs exclude message hashes, leaf construction and one-time signatures, which are common to all partitions compared here.

Cutting [a,b) at c increases the total transmitted helpers by

    H(a,c) + H(c,b) − H(a,b) = p(c) + p(N-c) = h + 1 − v₂(c).

Here v₂(c) is the number of trailing zero bits in the strictly interior cut. To prove the second equality, the h-bit representation of N−c is the complement of c−1. Subtracting one from c clears its lowest one bit and fills the v₂(c) lower bits. The charge for cutting at c is therefore independent of both packet endpoints. The increase in parent evaluations is one less than the increase in helpers. This additivity holds for every sequence of cuts.

## Optimal partition under a packet cap

Let q be bytes per helper and f be a fixed overhead per packet. The unrestricted interval contributes qH(a,b)+f bytes. Each internal cut c adds w(c)=q(h+1−v₂(c))+f. A legal increasing sequence of cuts has gaps at most C, including the first and last gaps. To minimize the total additional cost, assign distance 0 to a. For a<x≤b take the minimum distance over y in [max(a,x−C),x), then add w(x) if x<b. At b the cut charge is zero. This considers every legal predecessor, so induction on x proves global optimality. A monotone deque of candidates computes all window minima using O(b−a) pushes and removals. Storing predecessors reconstructs an optimal partition. These operation counts assume precomputed cut weights or word-size valuation operations. Direct division to obtain valuations costs O(b−a+h) across consecutive cut positions, since multiples of successive powers of two form a geometric series.

## A complete two-point frontier

Take h=20, [a,b)=[1,1025), C=64. At least 16 packets are needed. With exactly 16 all packets must have length 64, so their boundaries and costs are forced. For 17 packets, cut at 64,128,...,1024. The first packet has 63 leaves, the last has one, and the 15 intervening packets each have 64.

| Packets | Helper digests | Helper bytes at q=32 | Internal parent evaluations |
|---:|---:|---:|---:|
| 16 | 335 | 10,720 | 1,343 |
| 17 | 245 | 7,840 | 1,252 |

The exact shortest-path calculation below certifies 245 as a lower bound over *all* permitted packet counts. The explicit 17-packet partition attains it. Hence every partition with 18 or more packets is dominated in the pair (number of packets, helper digests). For any nonnegative header size f the minimum transmitted bytes beyond the common signature payload are exactly min(10720+16f,7840+17f). The two choices tie at 2,880 bytes of overhead per packet. Any smaller header favors 17 packets; any larger header favors 16. The Pareto conclusion concerns byte count and packet count. Parent evaluations are shown for the two named schedules.

## Reproduce

Run the following standalone JavaScript with Node. It checks 2,883 small configurations against a second algorithm. The large case also uses an independent shortest-path calculation over every legal last packet, priced by walking its actual sibling sets. All costs in this certificate are exact integers.

```javascript
function check(ok) {
  if (!ok) throw new Error("certificate failed");
}
function pop(x) {
  let count = 0;
  while (x > 0) {
    count += x % 2;
    x = Math.floor(x / 2);
  }
  return count;
}
function order2(x) {
  if (x <= 0) throw new Error("positive cut required");
  let n = 0;
  while (x % 2 === 0) {
    x /= 2;
    n++;
  }
  return n;
}
function helpers(h, a, b) {
  return pop(a) + pop(2**h - b);
}

// Minimize bytes for helper digests and packet headers, excluding common payload.
function optimize(h, start, end, cap, bytes, header) {
  const n = end - start;
  const price = [0], prev = [-1], candidates = [0];
  let first = 0;
  for (let i = 1; i <= n; i++) {
    while (candidates[first] < i - cap) first++;
    const p = candidates[first];
    prev[i] = p;
    const cut = i === n ? 0 : bytes * (h + 1 - order2(start+i)) + header;
    price[i] = price[p] + cut;
    while (candidates.length > first &&
           price[candidates[candidates.length-1]] >= price[i]) candidates.pop();
    candidates.push(i);
  }
  const cuts = [];
  for (let i = prev[n]; i > 0; i = prev[i]) cuts.push(start+i);
  cuts.reverse();
  return {cost: bytes*helpers(h,start,end) + header + price[n], cuts};
}

// Independent oracle: walk the original sibling sets for each possible packet.
// Then optimize using individual packet costs on every legal graph edge.
function walk(h, a, b) {
  let nodes = new Set(Array.from({length:b-a}, (_,i) => i+a));
  let count = 0, work = 0;
  for (let l = 0; l < h; l++) {
    const parents = new Set();
    for (const v of nodes) {
      if (!nodes.has(v % 2 ? v-1 : v+1)) count++;
      parents.add(Math.floor(v/2));
    }
    work += parents.size;
    nodes = parents;
  }
  return [count,work];
}
function oracle(h, a, b, cap, bytes, header) {
  const best = [0];
  for (let y = a+1; y <= b; y++) {
    let v = Infinity;
    for (let x = Math.max(a,y-cap); x < y; x++)
      v = Math.min(v, best[x-a] + bytes*walk(h,x,y)[0] + header);
    best[y-a] = v;
  }
  return best[b-a];
}
let tests = 0;
for (let h=0; h<=4; h++)
  for (let a=0; a<2**h; a++)
    for (let b=a+1; b<=2**h; b++)
      for (let cap=1; cap<=b-a; cap++)
        for (const header of [0,1,7]) {
          check(optimize(h,a,b,cap,3,header).cost === oracle(h,a,b,cap,3,header));
          tests++;
        }
const adj = optimize(20,1,1025,64,1,0);
check(adj.cost === 245 && adj.cuts.length === 16);
const aligned = Array.from({length:16},(_,i)=>64*(i+1));
const packed = Array.from({length:15},(_,i)=>1+64*(i+1));
function totals(cuts) {
  const ends = [1,...cuts,1025];
  let size = 0, work = 0;
  for (let i=1; i<ends.length; i++) {
    check(ends[i]-ends[i-1] <= 64);
    const [p,v] = walk(20,ends[i-1],ends[i]);
    size+=p; work+=v;
  }
  return [size,work];
}
check(String(totals(aligned)) === "245,1252");
check(String(totals(packed)) === "335,1343");
for (const header of [0,2879,2880,2881,5000])
  check(optimize(20,1,1025,64,32,header).cost ===
        Math.min(32*245+17*header,32*335+16*header));
console.log("Small cases",tests,"helpers and work",totals(aligned),totals(packed));
check(oracle(20,1,1025,64,1,0) === 245);
```

## Prior work and scope

Endignoux's Octopus work treats the minimal helper set for a chosen set of leaves. Compact-range decompositions and ordinary multiproofs are established. Abri and Katz derive the proof-size distribution for random leaves. PR 29 formalizes exact replay and counts for a single contiguous interval. Here the input is a fixed interval and the decision is where to partition it into independent, capacity-limited proofs. The new claims concern the additive price of each cut, the optimizer and the exact header breakpoint in the stated example.

All leaves share one complete tree and are already assigned in consecutive order. The model requires each packet to be verifiable on its own. A shared cache, different trusted roots or a single proof streamed to one verifier changes the objective. OTS material, indices beyond the modeled header, batching latency and transport loss are excluded. This is a combinatorial accounting result, with no new cryptographic security claim.

- [Endignoux, Design and implementation of a post-quantum hash-based cryptographic signature scheme, chapter 5](https://gendignoux.com/assets/pdf/2017-07-master-thesis-endignoux-report.pdf)
- [Abri and Katz, analysis of the Octopus algorithm, section 4.2](https://opencryptology.org/2025/2069/versions/20260911T112858Z.pdf)
- [Compact ranges](https://github.com/transparency-dev/merkle/blob/main/docs/compact_ranges.md)
- [PR 29, formal verification of contiguous Merkle batch authentication](https://github.com/MuncleUscles/post-quantum-signatures/pull/29)
