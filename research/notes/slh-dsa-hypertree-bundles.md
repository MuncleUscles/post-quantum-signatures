# Lossless bundles for independently generated SLH-DSA signatures

Fix one public key, FIPS 205 profile, ordered nonempty message list and signing contexts known to both parties. The packer sees ordinary signatures after signing. The decoder produces each original signature in order for an ordinary verifier. No signer coordination, secret key or persistent cache is required. This measures payload bytes only.

**Construction.** Write $b$ for the number of signatures, $h$ for total height, $t=h/d$ for XMSS height, $n$ for bytes per digest and $L=2n+3$ for WOTS+ length. For each input transmit its randomizer and full FORS signature, $c=1+k(a+1)$ digest units. FIPS 205 Algorithm 20 derives its $h$-bit index from the randomizer, public key and formatted message. Let $P_j$ be the occupied prefixes at depth $j$ and $U_j=|P_j|$, so $U_0=1$. Keep one WOTS+ signature per occupied prefix at depths $t,2t,\ldots,h$. A fixed upper WOTS+ address signs a fixed child XMSS root. A fixed bottom address signs a fixed FORS public key, even if different messages select different FORS leaves there. Honest repeated components therefore agree.

The dictionary stores every distinct authentication sibling, keyed by depth and prefix. The frontier stores only siblings outside $P_j$ (the Octopus rule). The wire order is the $b$ individual heads followed by distinct blocks sorted by (kind, depth, prefix), WOTS+ before siblings. The decoder derives all keys and widths. A dictionary lookup restores every signature, with no tree hashing. For a frontier, derive the bottom FORS keys, recover WOTS+ leaves and combine occupied children with supplied siblings up each XMSS subtree using its FIPS addresses. At each layer boundary authenticate the lower root with the next WOTS+ before ascending. Saving each reconstructed sibling restores each ordinary authentication path. This induction proves byte equality for honestly produced inputs. For general packer input, require byte equality after decoding or reject. Apply ordinary verification to the restored records.

**Exact costs.** Set $K=bc+L\sum_{i=1}^{d}U_{it}$. A sibling flip is a bijection on depth-$j$ positions, giving dictionary size $D/n=K+\sum_{j=1}^{h}U_j$. Each occupied parent has two children and $U_j$ children are occupied, giving frontier size $F/n=K+\sum_{j=1}^{h}(2U_{j-1}-U_j)$. Subtraction telescopes to $D-F=2n(U_h-1)$ for every nonempty batch, including repeated addresses. For independent uniform indices with replacement, $E[U_j]=2^j[1-(1-2^{-j})^b]$ by summing prefix-hit indicators. Linearity gives exact expectations without assuming independence between depths. The realized formulas hold for arbitrary indices.

Expected payload bytes per signature at $b=1024$, rounded to 0.01 byte. Both hash families have the same sizes.

| Profile | Ordinary | Dictionary | Frontier |
|---|---:|---:|---:|
| 128s | 7856 | 7394.83 | 7362.86 |
| 128f | 17088 | 15472.94 | 15440.97 |
| 192s | 16224 | 15313.56 | 15265.60 |
| 192f | 35664 | 32231.48 | 32183.53 |
| 256s | 29792 | 27873.03 | 27809.09 |
| 256f | 49856 | 45578.68 | 45514.75 |

Palaniswamy proposed sharing same-signer SLH-DSA paths in TRUST-Court §16.2 (2026). Neikes cached index-dependent components during SPHINCS signing (2020). Our post-signing codecs apply Aumasson–Endignoux's Octopus rule (2017/933) at FIPS 205 boundaries and quantify the byte gap with complete WOTS+ and FORS accounting. Each signature remains independently verifiable.

**Reproduce.** Run the block with Python 3.10+ and an OpenSSL executable supporting SLH-DSA. It exhausts all 69,904 ordered batches of sizes 1 through 4 on 16 leaves, evaluates exact rationals, and round-trips fresh OpenSSL signatures for all twelve profiles (pure mode, empty context). Assertions must be enabled.

```python
from fractions import Fraction
from hashlib import shake_256, sha256, sha512
from itertools import product
from pathlib import Path
from subprocess import run
from tempfile import TemporaryDirectory
from struct import pack

params = {  # n, h, d, a, k, standard bytes
    "128s": (16, 63, 7, 12, 14, 7856), "128f": (16, 66, 22, 6, 33, 17088),
    "192s": (24, 63, 7, 14, 17, 16224), "192f": (24, 66, 22, 8, 33, 35664),
    "256s": (32, 64, 8, 14, 22, 29792), "256f": (32, 68, 17, 9, 35, 49856)}

def units(u, t, length, constant):
    wots = length * sum(u[t::t])
    dictionary = constant + wots + sum(u[1:])
    frontier = constant + wots + sum(2*x-y for x,y in zip(u,u[1:]))
    assert dictionary-frontier == 2*(u[-1]-1)
    return dictionary, frontier

def occupancy(h, b):
    return [Fraction(s**b-(s-1)**b, s**(b-1)) for s in (1<<j for j in range(h+1))]

def positions(ids, h):
    return [{i >> (h-j) for i in ids} for j in range(h+1)]

def census():
    for name, (n,h,d,a,k,size) in params.items():
        t, length, keep = h//d, 2*n+3, 1+k*(a+1)
        assert n*(keep+length*d+h) == size
        for b in [16,256,1024]:
            x,y = units(occupancy(h,b),t,length,b*keep)
            print(name,b,float(round(n*x/b,2)),float(round(n*y/b,2)))
    for b in range(1,5):
        h,t = 4,2
        totals = [0,0]
        for ids in product(range(1<<h),repeat=b):
            levels = positions(ids,h)
            siblings = [{p^1 for p in row} for row in levels[1:]]
            direct = (sum(map(len,siblings)),
                      sum(len(s-row) for s,row in zip(siblings,levels[1:])))
            assert direct == units(list(map(len,levels)),t,0,0)
            totals = [x+y for x,y in zip(totals,direct)]
        assert tuple(Fraction(v,16**b) for v in totals) == units(occupancy(h,b),t,0,0)

# Pure mode, empty context. Parameters are set by the test driver.
def parse_head(head, msg, pk):
    m,tb,lb = ((v+7)//8 for v in (k*a,h-t,t))
    inp = head[:n]+pk+b'\0\0'+msg
    size = m+tb+lb
    if family=="SHAKE":
        dig = shake_256(inp).digest(size)
    else:
        hf = sha256 if n==16 else sha512
        seed = head[:n]+pk[:n]+hf(inp).digest()
        blocks = (size+hf().digest_size-1)//hf().digest_size
        dig = b''.join(hf(seed+pack(">I",z)).digest() for z in range(blocks))[:size]
    tree = int.from_bytes(dig[m:m+tb],"big") % (1<<(h-t))
    leaf = int.from_bytes(dig[m+tb:],"big") % (1<<t)
    return (tree<<t) | leaf, int.from_bytes(dig[:m],"big") >> (8*m-k*a)

def slots(i):
    for j in range(h,0,-1):
        prefix = i >> (h-j)
        if j%t == 0:
            yield (0,j,prefix), n*length
        yield (1,j,prefix^1), n

def keep_slot(key, levels, prune):
    kind,j,p = key
    return not prune or kind == 0 or p not in levels[j]

def encode(messages, signatures, pk, prune):
    heads, ids, table = [], [], {}
    for msg,sig in zip(messages,signatures,strict=True):
        head = sig[:keep]
        i,_ = parse_head(head,msg,pk)
        heads.append(head)
        ids.append(i)
        off = keep
        for key,size in slots(i):
            block = sig[off:off+size]
            assert len(block)==size and table.setdefault(key,block)==block
            off += size
        assert off==len(sig)
    levels = positions(ids,h)
    blob = b''.join(heads+[table[s] for s in sorted(table) if keep_slot(s,levels,prune)])
    assert decode(blob,messages,pk,prune)==signatures
    return blob

def tagged(pk,layer,tree,kind,leaf,height,index,data):
    adr = pack(">I",layer)+tree.to_bytes(12,"big")+pack(">4I",kind,leaf,height,index)
    if family=="SHAKE":
        return shake_256(pk[:n]+adr+data).digest(n)
    hf = sha256 if n==16 or len(data)==n else sha512
    compressed = adr[3:4]+adr[8:16]+adr[19:20]+adr[20:]
    return hf(pk[:n]+bytes(hf().block_size-n)+compressed+data).digest()[:n]

def fors(head,md,idx,pk):
    tree,leaf = divmod(idx,1<<t)
    def digest(height,node,data):
        return tagged(pk,0,tree,3,leaf,height,node,data)
    roots = []
    off = n
    for r in range(k):
        node = (r<<a) + ((md >> ((k-1-r)*a)) % (1<<a))
        v = digest(0,node,head[off:off+n])
        off += n
        for z in range(1,a+1):
            sib = head[off:off+n]
            off += n
            v = digest(z,node//2,sib+v if node%2 else v+sib)
            node //= 2
        roots.append(v)
    return tagged(pk,0,tree,4,leaf,0,0,b''.join(roots))

def wots(sig,msg,layer,p,pk):
    tree,leaf = divmod(p,1<<t)
    digits = [v for byte in msg for v in divmod(byte,16)]
    check = sum(15-v for v in digits)
    digits.extend([check>>8,(check>>4)%16,check%16])
    ends = []
    for r,start in enumerate(digits):
        v = sig[n*r:n*(r+1)]
        for step in range(start,15):
            v = tagged(pk,layer,tree,0,leaf,r,step,v)
        ends.append(v)
    return tagged(pk,layer,tree,1,leaf,0,0,b''.join(ends))

def decode(blob,messages,pk,prune):
    b = len(messages)
    assert b and len(blob)>=b*keep
    heads = [blob[i*keep:(i+1)*keep] for i in range(b)]
    parsed = [parse_head(s,m,pk) for s,m in zip(heads,messages)]
    levels = positions([i for i,_ in parsed],h)
    sizes = {key:size for i,_ in parsed for key,size in slots(i)}
    table = {}
    off = b*keep
    for key,size in sorted(sizes.items()):
        if keep_slot(key,levels,prune):
            block = blob[off:off+size]
            assert len(block)==size
            table[key] = block
            off += size
    assert off==len(blob)
    if prune:
        nodes = {}
        for head,(i,md) in zip(heads,parsed):
            value = fors(head,md,i,pk)
            assert nodes.setdefault(i,value)==value
        for j in range(h,0,-1):
            layer,z = divmod(h-j,t)
            if z==0:
                nodes = {p:wots(table[0,j,p],v,layer,p,pk) for p,v in nodes.items()}
            for p in levels[j]:
                other = p^1
                if other in nodes:
                    table[1,j,other] = nodes[other]
                else:
                    nodes[other] = table[1,j,other]
            upper = {}
            for p in levels[j-1]:
                tree,local = divmod(p,1<<(t-z-1))
                upper[p] = tagged(pk,layer,tree,2,0,z+1,local,nodes[2*p]+nodes[2*p+1])
            nodes = upper
        assert nodes[0]==pk[n:]
    return [head+b''.join(table[s] for s,_ in slots(i)) for head,(i,_) in zip(heads,parsed)]

def interop(name,count):
    with TemporaryDirectory() as directory:
        path = Path(directory)
        def openssl(*args):
            return run(["openssl",*args],cwd=path,check=True,capture_output=True).stdout
        openssl("genpkey","-algorithm","SLH-DSA-"+family+"-"+name,"-out","sk")
        der = openssl("pkey","-in","sk","-pubout","-outform","DER")
        pk = der[-2*n:]  # SubjectPublicKeyInfo ends in the raw public key
        openssl("pkey","-in","sk","-pubout","-out","pub")
        msgs = [str(i).encode() for i in range(count)]
        sigs = []
        for m in msgs:
            (path/"msg").write_bytes(m)
            sigs.append(openssl("pkeyutl","-sign","-rawin","-inkey","sk","-in","msg"))
        msgs += msgs[:1]
        sigs += sigs[:1]  # exercise repeated address and message occurrence
        levels = positions([parse_head(s,m,pk)[0] for s,m in zip(sigs,msgs)],h)
        counts = units(list(map(len,levels)),t,length,len(msgs)*keep//n)
        for prune,expected in zip([False,True],counts):
            blob = encode(msgs,sigs,pk,prune)
            assert len(blob)==n*expected
            copies = decode(blob,msgs,pk,prune)
            assert copies==sigs
            for msg,sig in zip(msgs,copies):
                (path/"msg").write_bytes(msg)
                (path/"sig").write_bytes(sig)
                openssl("pkeyutl","-verify","-rawin","-pubin","-inkey","pub",
                        "-in","msg","-sigfile","sig")
        print(family,name,"bytewise round trips and",2*len(msgs),"OpenSSL verifications passed.")

census()
for name,(n,h,d,a,k,_) in params.items():
    t, length, keep = h//d, 2*n+3, n*(1+k*(a+1))
    for family in ["SHAKE","SHA2"]:
        interop(name,16 if name=="128f" else 2)
```
