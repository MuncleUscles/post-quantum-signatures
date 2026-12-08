# Exact Merkle packetization under hard helper and byte caps

PR #80 optimizes packet boundaries for an arbitrary ordered stream of wallet
openings, but deliberately assumes no hard per-packet byte constraint.  That
case cannot be obtained by stopping its scan at the first infeasible prefix:
Merkle helper counts are not monotone as a packet grows.  This note gives a
safe exact optimizer under simultaneous transaction, helper-digest and wire
byte caps.

## The obstruction

For a nonempty packet, let `A` be its number of active wallet roots, `L` its
number of distinct queried leaves and `I` its number of marked internal
addresses, counted separately per wallet.  PRs #41 and #80 prove that the
exact cold-cache helper count is

    B = I - L + A.

Adding a leaf can increase `I`, but it also increases `L`.  In the smallest
example, a height-one tree opened at leaf 0 has `B=1`; the packet containing
both leaves 0 and 1 has `B=0`.  Thus the one-opening prefix violates a zero
helper cap while the longer two-opening prefix satisfies it.  With zero
header and transaction bytes, the same example violates and then re-enters a
zero-byte cap.  Feasibility is not prefix-monotone, so early-break and ordinary
two-pointer algorithms are unsound.

## Exact Bellman optimizer

Let the fixed input contain `n` ordered wallet/leaf queries, and let every
packet contain at most `C` transactions.  For each right endpoint `r`, scan
the at most `C` possible starts `s` backwards.  Maintain sets of active
wallets, distinct leaves and marked internal addresses for `(s,r]`.  Adding
one opening inserts at most `H+2` features for maximum tree height `H`, after
which `B=I-L+A`, the wire size and the chosen additive price are exact.

Let `D(r)` be the minimum price of a feasible partition of the first `r`
queries, with `D(0)=0`.  Then

    D(r) = min { D(s) + price((s,r]) : max(0,r-C) <= s < r,
                                         (s,r] satisfies every hard cap }.

Every feasible partition has exactly one last cut `s`, and replacing its
prefix by an optimum cannot harm feasibility of the last packet.  Induction
on `r` therefore proves the recurrence.  Storing the minimizing `s` recovers
the cuts.  No monotonicity assumption is used.  Expected time is
`O(n C (H+1))` set operations and space is `O(n + C H)`.  This is slower than
PR #80's unconstrained range-min sweep, but remains correct under hard caps.

The hard constraints checked here are

    transactions <= C,
    B <= helper_cap,
    header_bytes + transaction_bytes * transactions + digest_bytes * B
        <= byte_cap.

The objective may independently price packets, helpers and parent hashes.
Duplicates still incur transaction bytes but do not add leaf or path
features.  Wallet addresses remain disjoint even when their numeric leaf
indices coincide.  Height-zero roots are included.

## Reproducible certificate

The following Python 3 certificate compares the incremental optimizer with
independent enumeration of every ordered partition and explicit sibling scans
on 4,095 sequence/profile instances.  It includes duplicates, interleaved
wallets, height-zero trees, infeasible inputs and the minimal cap re-entry.

```python
from dataclasses import dataclass
from itertools import product
from math import inf

@dataclass(frozen=True)
class Limits:
    C:int; helpers:int; bytes:int; header:int; transaction:int; digest:int

@dataclass(frozen=True)
class Prices:
    packet:int; helper:int; parent:int

def counts(packet, heights):
    B=I=0
    for w in {w for w,_ in packet}:
        touched={x for u,x in packet if u==w}
        assert all(0<=x<1<<heights[w] for x in touched)
        for _ in range(heights[w]):
            B += sum((x^1) not in touched for x in touched)
            touched={x//2 for x in touched}
            I += len(touched)
    return B,I

def packet(packet, heights, L, P):
    B,I=counts(packet,heights)
    wire=L.header+L.transaction*len(packet)+L.digest*B
    ok=0<len(packet)<=L.C and B<=L.helpers and wire<=L.bytes
    return ok,P.packet+P.helper*B+P.parent*I

def optimize(q, heights, L, P):
    n=len(q); best=[0]+[inf]*n; back=[-1]*(n+1)
    for r in range(1,n+1):
        wallets=set(); leaves=set(); internal=set()
        for s in range(r-1,max(-1,r-L.C-1),-1):
            w,x=q[s]; h=heights[w]
            assert 0<=x<1<<h
            wallets.add(w); leaves.add((w,x)); node=x
            for level in range(1,h+1):
                node//=2; internal.add((w,level,node))
            A,distinct,I=len(wallets),len(leaves),len(internal)
            B=I-distinct+A
            assert (B,I)==counts(q[s:r],heights)
            wire=L.header+L.transaction*(r-s)+L.digest*B
            if B>L.helpers or wire>L.bytes or best[s]==inf:
                continue                 # never break: feasibility can re-enter
            value=best[s]+P.packet+P.helper*B+P.parent*I
            if value<best[r]: best[r],back[r]=value,s
    if best[n]==inf: return inf,()
    ends=[]; r=n
    while r: ends.append(r); r=back[r]
    return best[n],tuple(reversed(ends))

def brute(q, heights, L, P):
    if not q: return 0
    answer=inf
    for mask in range(1<<(len(q)-1)):
        cuts=[0]+[i+1 for i in range(len(q)-1) if mask>>i&1]+[len(q)]
        total=0
        for a,b in zip(cuts,cuts[1:]):
            ok,cost=packet(q[a:b],heights,L,P)
            if not ok: total=inf; break
            total+=cost
        answer=min(answer,total)
    return answer

H=(0,1,2); alphabet=((0,0),(1,0),(1,1),(2,0)); P=Prices(7,2,3)
profiles=(Limits(3,2,80,8,5,16),Limits(5,0,80,0,0,16),
          Limits(2,8,48,4,6,8))
checked=0
for n in range(6):
    for q in product(alphabet,repeat=n):
        for L in profiles:
            score,ends=optimize(q,H,L,P)
            assert score==brute(q,H,L,P)
            if score!=inf:
                a=replay=0
                for b in ends:
                    ok,cost=packet(q[a:b],H,L,P); assert ok and a<b
                    replay+=cost; a=b
                assert a==n and replay==score
            else: assert ends==()
            checked+=1

w=((1,0),(1,1)); zero=Limits(2,0,0,0,0,32)
assert counts(w[:1],H)==(1,1) and counts(w,H)==(0,1)
assert not packet(w[:1],H,zero,P)[0] and packet(w,H,zero,P)[0]
assert optimize(w,H,zero,P)==(P.packet+P.parent,(2,))
assert checked==4095
print('checked',checked,'instances; all hard-cap packet checks passed')
```

## Prior work and limitations

Octopus by Aumasson and Endignoux supplies the path-sharing setting;
Endignoux's 2017 thesis documents it.  PR #41 proves the exact addressed
cold-cache boundary minimum.  PR #80 supplies the signed-feature packet
objective and faster unconstrained optimizer, and explicitly identifies the
hard-byte-cap limitation resolved here.  The recurrence is Bellman's
principle of optimality; see Richard Bellman, *The theory of dynamic
programming*, Bull. AMS 60 (1954), 503–515,
https://doi.org/10.1090/S0002-9904-1954-09848-8.

This is an exact algorithm for a fixed ordered input, not a distributional
claim.  It assumes perfect binary Merkle trees, known indices, independently
verifiable cold-cache packets and additive nonnegative prices.  It does not
price the transaction signatures themselves, permit transaction reordering,
or establish signature security.  The certificate is an executable finite
check, not a formal proof or production verification.
