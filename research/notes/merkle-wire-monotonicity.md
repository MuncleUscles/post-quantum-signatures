# Sharp condition for prefix-monotone Merkle packet bytes

PR #81 proves that a cold-cache Merkle helper cap is not prefix-monotone and
therefore gives a general exact packet optimizer that never stops after the
first cap violation.  Real packet limits are usually byte limits, however,
and every appended transaction contributes its own bytes.  This note gives
the exact condition under which that contribution restores monotonicity.

## The theorem

Let a packet contain `m` ordered transaction queries and `B` exact cold-cache
helper digests.  Ignore the fixed packet header, which cancels when a packet
is extended, and write its variable wire size as

    W = t m + d B,

where `t >= 0` is the number of per-transaction bytes and `d >= 0` is the
number of bytes per helper digest.

**The wire size `W` is prefix-monotone for every perfect Merkle forest and
every ordered query stream if and only if `t >= d`.**

For an appended duplicate query, the helper marginal is zero.  Starting a
previously untouched wallet of height `h` has helper marginal `h`.  For a new
leaf in an active wallet, let `r` be the number of newly marked internal
addresses.  The identity `B=I-L+A` from PRs #41, #80 and #81 gives

    Delta B = r - 1 >= -1.

Therefore every append satisfies

    Delta W = t + d Delta B >= t - d.

If `t >= d`, the wire size never decreases.  Conversely, in a height-one
tree the packet containing only leaf 0 has one helper, while appending sibling
leaf 1 removes it.  This append has `Delta B=-1` and `Delta W=t-d`, so universal
monotonicity fails whenever `t<d`.  Both directions are sharp.

## Algorithmic consequence

For the byte-cap-only specialization of PR #81, a backward candidate scan may
safely stop after exceeding the byte cap exactly when `t >= d`: adding further
transactions cannot restore feasibility.  This is the ordinary practical
regime whenever each transaction's serialized body is at least one digest.
It yields a useful fast path without weakening the exactness of PR #81.

The result does **not** make a separate helper-count cap monotone, and it does
not make an arbitrary price objective monotone.  With either of those present,
PR #81's no-early-break Bellman recurrence remains necessary.

## Reproducible certificate

This Python 3 certificate checks the helper marginal and the sufficient
condition for every subset and possible append across two wallet trees of
each height through three, including duplicates and empty states.  It checks
1,050,696 forest-state/appends and independently verifies sharp necessity for
all small nonnegative byte prices.

```python
from itertools import combinations

def helpers(leaves, heights):
    answer=0
    for wallet in {w for w,_ in leaves}:
        touched={leaf for w,leaf in leaves if w==wallet}
        for _ in range(heights[wallet]):
            answer += sum((node^1) not in touched for node in touched)
            touched={node//2 for node in touched}
    return answer

def wire(m,B,t,d): return t*m+d*B

checked=0
for height in range(4):
    heights=(height,height)
    universe=tuple((w,x) for w in range(2) for x in range(1<<height))
    for size in range(len(universe)+1):
        for values in combinations(universe,size):
            leaves=frozenset(values); before=helpers(leaves,heights)
            for x in universe:
                duplicate=x in leaves
                after=helpers(leaves|{x},heights)
                delta_b=0 if duplicate else after-before
                assert delta_b>=-1
                for t in range(5):
                    for d in range(5):
                        if t>=d: assert t+d*delta_b>=0
                checked+=1

heights=(1,); first=frozenset({(0,0)}); both=first|{(0,1)}
assert helpers(first,heights)==1 and helpers(both,heights)==0
for t in range(5):
    for d in range(5):
        assert (wire(2,0,t,d)>=wire(1,1,t,d))==(t>=d)
assert checked==1050696
print('checked',checked,'forest-state/appends')
print('universal byte-prefix monotonicity iff transaction_bytes >= digest_bytes')
```

## Prior work and limitations

Octopus by Aumasson and Endignoux supplies the path-sharing setting.  PR #41
proves the exact cold-cache helper boundary count.  PR #80 gives the arbitrary
ordered packet model.  Credited PR #81 supplies the hard-cap optimizer and the
height-one re-entry example; the contribution here is the sharp theorem that
characterizes exactly when transaction bytes eliminate that re-entry for wire
size, plus its checked practical fast path.

This theorem counts variable wire bytes in perfect binary trees with known
indices, fixed transaction order, no cross-packet cache and constant
nonnegative `t,d`.  Address encoding, packet headers and signature formats may
add bytes but cannot invalidate the sufficient condition if their marginal is
nonnegative.  The executable certificate is a finite check supporting the
general proof above, not production verification or a formal proof.
