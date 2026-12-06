# How many responses guarantee a short 32-of-96 authentication proof?

A collector can sometimes wait for a few more signatures and then choose the cheapest valid quorum. How many responses suffice even if the slowest members are chosen adversarially? For the two layouts in Hex-Capital's #172, **35** and **39** responses respectively turn halihalibt's #184 uniform 99th-percentile helper caps into deterministic guarantees. At a tighter common cap the layout preference reverses.

## Model and result

Fix a public ordered full binary tree T of n roster leaves. Receive valid signatures on one message from any m distinct members. Assume equal votes, permission to omit any excess signatures and access to all authentication data. Send exactly k signatures with their positions and the canonical uncached multiproof of banse's #161. Each maximal empty subtree contributes one digest. For a nonempty signer set S, let I(S) count internal vertices on its paths to the root. The reconstructed full binary tree has k signed leaves and H helper leaves, hence I(S) = k + H - 1. Set I(empty) = 0 separately.

The sharp worst-case helper budget is

$$W_T(m,k)=1-k+\max_{|A|=m}\min_{S\subseteq A,\ |S|=k} I(S).$$

The adversary picks the available pool A before the collector picks S. W cannot increase with m since a collector can ignore an extra response. Thus the same bound holds with at least m responses.

Write F(n) for recursive splitting into floor and ceiling halves until singletons. Compare D = (F(32), F(64)) with B = F(96), at k = 32. Here are exact W values.

| m | 32 | 35 | 38 | 49 | 64 | 73 | 96 |
|---|---:|---:|---:|---:|---:|---:|---:|
| D | 48 | 44 | 41 | 32 | 17 | 13 | 1 |
| B | 64 | 57 | 48 | 31 | 17 | 12 | 4 |

For provisioning, invert the curves. Each entry below gives the **least m** guaranteeing the cap, followed in parentheses by W at m minus one. The checker emits failing pools at each predecessor, bit zero denoting the leftmost leaf.

| Helper cap | 47 | 44 | 32 | 16 | 12 | 4 |
|---|---:|---:|---:|---:|---:|---:|
| D | 33 (48) | 35 (45) | 49 (33) | 65 (17) | 74 (13) | 91 (5) |
| B | 39 (48) | 40 (46) | 48 (33) | 66 (17) | 71 (13) | 89 (5) |

For 32-byte digests, 1,024 helper bytes and 63 internal hashes suffice with 48 responses on B. On D, take one responder per sibling pair. Any 32 selected signers need 32 bottom helpers and leave 16 entire pairs uncovered, requiring at least one further helper. Selecting all responders on the 64-leaf side meets 33. One additional response anywhere guarantees 32 by the computation below. This reversal matters when designing for a hard packet limit.

## Exact algorithm and proof

Fix a maximum requested quorum K. For a known pool A retain the vector v whose jth entry minimizes I for j available leaves, through min(K, |A|). Entry zero is zero. An absent leaf gives (0), a present leaf (0,0). At an internal vertex with child vectors a,b, every nonempty selection occupies that vertex and splits uniquely in size. Conversely every feasible pair of child selections combines. Thus for j positive,

$$c_j=1+\min_i(a_i+b_{j-i}),$$

using only defined entries. Recording an attaining split gives an actual quorum by tracing down from k, in total O(n K²) time and O(n K) space for the known pool.

For an unknown adversarial pool, at each subtree and each exact response count retain all **coordinatewise maximal vectors** and one realizing pool per vector. Enumerate every split of the response count and every retained child pair. Join as above, union the masks in disjoint positions and remove dominated vectors.

Inductively every generated vector is attainable. Every feasible vector is dominated weakly by a retained one, since each child vector can be replaced by a dominating retained vector at the same count and the join is monotone in both children. Removing dominated outputs preserves this coverage by transitivity. At the root take the largest kth entry and add 1-k. Coverage proves sufficiency and its realizing pool proves necessity.

With maximum retained width d there are at most (n+1)² d² candidates per vertex across counts. Each join costs O(K²) arithmetic operations. Even pairwise pruning needs only O(K) comparisons per candidate pair. Width can matter. For K=32 the maximum final root width over m from 32 through 96 is five on D and one on B. No general polynomial bound is assumed.

**Why independent worst costs fail.** Take T=((x,x),((x,x),(x,(x,x)))) with x a leaf, m=3 and k=2. Put one response on the left. The two responses on the right give maximal profiles (0,2,4) and (0,3,3) by direct enumeration. The root cost 1+min(v₂,1+v₁) is four for either. Taking coordinatewise maxima first fabricates (0,3,4) and predicts five. Two responses on the left allow its cherry. Three on the right include two in one of its branches, costing at most three within the right. So the true worst internal cost is four and the helper budget is three.

## Scope and provenance

The inner selection is a unit-edge rooted minimum phylogenetic diversity problem. Its edge count equals I+k-1 for nonempty selections. Restrict to available leaves while preserving path lengths. Credit the fixed-tree optimization literature, including [Manson, Semple and Steel](https://doi.org/10.1007/s00285-022-01779-3). Tree dynamic programming and dominance pruning are standard. The contribution here is the correlated adversarial pool calculation, its scalar counterexample and the sharp response thresholds for these two rosters.

In this repository #143 studies forest bounds, #172 and #184 study random rosters, #223 considers weighted subsets and #222 optimizes worst fixed-set cost over layouts. At m=k selection disappears and our first column recovers fixed-set extremes. We make no optimality claim over other layouts.

Only the roster proof changes. For example the track's unchanged C7 comparator (signature bytes, verification hashes, single-signature modeled gas, signing hashes, signature budget) is (3704, 450, 182773, 3940352, 2^16) with integer-ceiling signing work. The theorem uses neither FORS predicate and works independently of the leaf scheme or its separately enforced usage budget. There is no new signature parameter, security proof or aggregate gas estimate. Count headers and leaf processing separately. Extra responses can increase signing work, key usage and latency. Mandatory signers, fairness rules and weighted quorums need separate analysis.

## Reproduction

Run the following with Python 3.10+ and assertions enabled. It compares every front against direct helper counting over all available pools and subquorums on every ordered shape through seven leaves. For both 96-leaf layouts it computes all 65 budgets and independently checks every extremal pool by maximizing the number of selectable leaves under an internal-node budget. A nonempty selection consumes one root unit and divides the remaining budget arbitrarily. This dual test checks both sides of the optimum without reusing the profile join.

```python
from functools import cache

@cache
def size(t):
    return 1 if t is None else size(t[0])+size(t[1])

def join(a,b,K):
    return (0,)+tuple(1+min(a[i]+b[j-i]
        for i in range(max(0,j+1-len(b)),min(len(a),j+1)))
        for j in range(1,min(K,len(a)+len(b)-2)+1))

@cache
def front(t,m,K):
    if not m:
        return {(0,):0}
    if t is None:
        return {(0,0):1}
    l,r=t
    out={}
    for i in range(max(0,m-size(r)),min(m,size(l))+1):
        for a,x in front(l,i,K).items():
            for b,y in front(r,m-i,K).items():
                c=join(a,b,K)
                if any(all(u<=v for u,v in zip(c,d)) for d in out):
                    continue
                out={d:z for d,z in out.items()
                     if not all(u>=v for u,v in zip(c,d))}
                out[c]=x+(y<<size(l))
    return out

def worst(t,m,k):
    return max((v[k]+1-k,mask) for v,mask in front(t,m,k).items())

def half(n):
    return None if n==1 else (half(n//2),half(n-n//2))

# Independent lower witness check. Allow at most b internal nodes.
def capacity(t,a,B):
    if not a or t is None:
        return [int(bool(a))]*(B+1)
    u=1<<size(t[0])
    L=capacity(t[0],a%u,B)
    R=capacity(t[1],a//u,B)
    return [0]+[max(L[i]+R[b-1-i] for i in range(b)) for b in range(1,B+1)]

def shapes(n):
    if n==1:
        yield None
    for i in range(1,n):
        for l in shapes(i):
            for r in shapes(n-i):
                yield (l,r)

def helpers(t,s):
    if not s or t is None:
        return 0
    b=1<<size(t[0])
    x,y=s%b,s//b
    return int(not x or not y)+helpers(t[0],x)+helpers(t[1],y)
def check():
    count = 0
    for n in range(1, 8):
        for t in shapes(n):
            oracle = {}
            for a in range(1 << n):
                v = [10**6] * (a.bit_count()+1)
                s = a
                while True:
                    k = s.bit_count()
                    v[k] = min(v[k], helpers(t,s)+k-1 if k else 0)
                    if not s:
                        break
                    s = (s-1) & a
                oracle.setdefault(a.bit_count(),set()).add(tuple(v))
                count += 1
            for m,vs in oracle.items():
                expected = {x for x in vs if not any(
                    x != y and all(i<=j for i,j in zip(x,y)) for y in vs)}
                assert set(front(t,m,n)) == expected
    print("availability masks",count)
    trap = ((None,None),((None,None),(None,(None,None))))
    assert worst(trap,3,2)[0] == 3
    assert set(front(trap[1],2,2)) == {(0,2,4),(0,3,3)}
    assert join((0,1),(0,3,4),2)[2] == 5
    for t,values,width,targets,prev in [
        ((half(32),half(64)), [48,44,41,32,17,13,1],5,[33,35,49,65,74,91],[48,45,33,17,13,5]),
        (half(96), [64,57,48,31,17,12,4],1,[39,40,48,66,71,89],[48,46,33,17,13,5])]:
        row = [worst(t,m,32) for m in range(32,97)]
        assert [row[m-32][0] for m in [32,35,38,49,64,73,96]] == values
        assert max(len(front(t,m,32)) for m in range(32,97)) == width
        assert all(x[0]>=y[0] for x,y in zip(row,row[1:]))
        for cap,m,h in zip([47,44,32,16,12,4],targets,prev):
            i = next(i for i,r in enumerate(row) if r[0]<=cap)
            assert i+32 == m and row[i-1][0] == h
            print(cap, i+32, row[i-1][0], hex(row[i-1][1]))
        for m,(h,a) in enumerate(row,32):
            assert 0 <= a < 2**96 and a.bit_count() == m
            q = capacity(t,a,h+31)
            assert q[-2] < 32 <= q[-1]
check()
```
