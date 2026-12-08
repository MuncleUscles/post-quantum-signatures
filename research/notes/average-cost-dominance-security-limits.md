# Average-Cost, Dominance-Security, and Proof-Friendly Aggregation Limits for Hash-Chain Encodings

## 1. Scope and Model

We resolve four gaps from PRs #7,#10,#14,#15,#16 and ePrint 2025/055, 2025/889: (1) exact deterministic average cost for arbitrary $M$, settling PR #14 at $M=2^{256}$ on $[16]^{66}$; (2) randomized/colliding antichain bounds; (3) non-antichain dominance limits and top-ball collapse; (4) conditional ROM/QROM security and SNARK aggregation.

**Model.** Fix $1\le w_1\le\dots\le w_k$, $R=\sum(w_i-1)$, $V=\prod w_i$, and $B(w)=\prod\{0,\dots,w_i-1\}$ with $y\preceq x\iff\forall i,y_i\le x_i$. As in PR #7, $x_i$ counts remaining verifier hashes on chain $i$, so verifier cost is $v(x)=\sum x_i$, signing cost is $R-v(x)$, and forward hashing reaches $y$ from $x$ iff $y\preceq x$. Set $L_c=\{x:v(x)=c\}$, $N_c=|L_c|=[z^c]\prod_i\sum_{j=0}^{w_i-1}z^j$, $c_m=\min\{c:N_c=N_{\lfloor R/2\rfloor}\}$. Classical facts (de Bruijn et al. 1951; Hsieh–Kleitman 1973; Harper 1974): (i) $N_c=N_{R-c}>0$ is log-concave ($N_c^2\ge N_{c-1}N_{c+1}$), hence strictly increasing on $[0,c_m]$ with $\rho_c:=N_c/N_{c-1}>1$ non-increasing; (ii) any antichain $A\subseteq B(w)$ obeys LYM $\sum_{c=0}^R|A\cap L_c|/N_c\le 1$; (iii) $B(w)$ partitions into $N_{c_m}$ symmetric chains around $R/2$.

## 2. Theorem 1: Deterministic Average Cost & Two-Layer Code

**Theorem 1A (Universal All-Layer Lower Bound).** *For any $w$ and $M\in[1,N_{c_m}]$, let $c^*\in[0,c_m]$ satisfy $N_{c^*-1}<M\le N_{c^*}$ ($N_{-1}:=0$). Every deterministic injective incomparable encoding (antichain $A\subseteq B(w)$, $|A|=M$) satisfies*
$$\bar{c}(A):=\frac{1}{M}\sum_{x\in A}v(x)\ge c^*-\frac{N_{c^*-1}(N_{c^*}-M)}{M(N_{c^*}-N_{c^*-1})}.$$

*Proof.* Trivial for $c^*=0$. For $c^*\ge 1$, set $u_c=1/N_c$. On $[1,c_m]$, $u_{c-1}-u_c=(\rho_c-1)/N_c$ strictly decreases as $\rho_c$ is non-increasing and $N_c$ increases. Hence the piecewise-linear interpolant of $(u_c,c)$ on $[0,c_m]$ is strictly convex and decreasing. Its chord through $(u_{c^*-1},c^*-1)$ and $(u_{c^*},c^*)$ is $\ell(u)=\beta-\alpha u$, $\alpha=(u_{c^*-1}-u_{c^*})^{-1}>0$, $\beta=c^*+\alpha u_{c^*}$. Convexity gives $c\ge\ell(u_c)$ on $[0,c_m]$; for $c>c_m$, $u_c\ge u_{c_m}$ gives $\ell(u_c)\le\ell(u_{c_m})\le c_m<c$. With $p_c=|A\cap L_c|/M$, $\sum p_c=1$ and LYM gives $\sum p_c u_c\le 1/M$, so $\bar{c}(A)=\sum c p_c\ge\beta-\alpha/M$. $\square$

**Theorem 1B (Prefix-Shadow Recurrence & Optimal Two-Layer Encoder).** *Order $L_d$ in descending lex order ($w_1\le\dots\le w_k$); let $P_r(d)$ be its first $r$ elements ($0\le r\le N_d$). Its upper shadow $\partial^+P_r(d)\subseteq L_{d+1}$ is the descending-lex prefix $P_{s(r)}(d+1)$, computable in $O(\sum w_i)$ steps from suffix counts $N^{(i)}_t=|L_t(\prod_{j\ge i}[w_j])|$: $s_i(d,0)=0$, $s_i(d,N^{(i)}_d)=N^{(i)}_{d+1}$, and for $0<r<N^{(i)}_d$ with unique $a$ such that $r=\sum_{b=a+1}^{w_i-1}N^{(i+1)}_{d-b}+r'$ ($0\le r'<N^{(i+1)}_{d-a}$),*
$$s_i(d,r)=\sum_{b=a+1}^{w_i-1}N^{(i+1)}_{d+1-b}+s_{i+1}(d-a,r').$$
*With $r^*=\max\{r\le N_{c^*-1}:s(r)-r\le N_{c^*}-M\}$, $E^*(n)=\mathrm{unrank}_{c^*-1}(n)$ ($n<r^*$) and $\mathrm{unrank}_{c^*}(s(r^*)+n-r^*)$ ($r^*\le n<M$) gives a deterministic injective incomparable encoder with max cost $c^*$, average cost $c^*-r^*/M$, $O(\sum w_i)$ Cover work (PR #16 + 1 check), and minimal average cost over all two-layer antichains in $L_{c^*-1}\cup L_{c^*}$.*

*Proof.* Induct on $k-i$. For $0<r<N^{(i)}_d$, $P_r(d)=\{v\in L_d:v_i>a\}\cup(\{a\}\times P')$, $P'=P_{r'}(d-a)$. Clearly $u\in\partial^+P_r(d)\implies u_i\ge a$. Conversely, any $u\in L_{d+1}$ with $u_i>a$ lies in $\partial^+P_r(d)$: if $u_i\ge a+2$, decrement $u_i$; if $u_i=a+1$ and $\sum_{j>i}u_j=d-a\ge 1$, decrement a nonzero suffix digit; if $u_i=a+1$ with zero suffix, then $a=d$, so $N^{(i+1)}_0=1$ forces $r'=0$ and $(d,0,\dots,0)\in P_r(d)$ increments to $(d+1,0,\dots,0)$. On slice $u_i=a$, $(a,u')\in\partial^+P_r(d)\iff u'\in\partial^+P'$, a descending-lex prefix of size $s_{i+1}(d-a,r')$ by induction. Thus $P_{r^*}(c^*-1)\cup(L_{c^*}\setminus P_{s(r^*)}(c^*))$ is an antichain of size $\ge M$. Under $x_i\mapsto w_i-1-x_i$, descending-lex upper shadows map to ascending-lex lower shadows on $w_1\le\dots\le w_k$, minimizing shadow size by Clements–Lindström (1969). $\square$

**Resolution of PR #14 ($M=2^{256}$):**
- **$[16]^{66}$ (PR #7/#14/#16):** $N_{441}\approx 2^{255.953271}$, $N_{442}\approx 2^{256.008141}$. Thm 1A: $\bar{c}\ge\mathbf{441.854031}$ (max saving $0.145969$). Thm 1B: $r^*=14627917851435275551087201511485527786076477680942517845575407644223355640621\approx 0.126329\cdot 2^{256}$ (**zero slack**: $s(r^*)-r^*=N_{442}-2^{256}$), giving $\mathbf{441.873671}$ ($86.55\%$ of LYM headroom; gap $0.019640$; max $442$).
- **$[15]^{52}\times[16]^{15}$ (PR #10, $k=67,R=953$):** Thm 1A: $\mathbf{441.942375}$; Thm 1B: $r^*/2^{256}=0.045951$ (slack $1$), giving $\mathbf{441.954049}$ (gap $0.011675$).

## 3. Theorem 2: Randomized Antichain Bound

Let $P$ be any distribution (randomized, non-uniform, possibly colliding) on an antichain $A\subseteq B(w)$, with $\delta(P)=\sum_{A}P(x)^2=2^{-H_2(P)}=M_e^{-1}$ and $p_c:=P(A\cap L_c)$.

**Theorem 2 (Weighted LYM–Cauchy–Schwarz).** *Every antichain distribution $P$ satisfies $\sum_{c=0}^R p_c/\sqrt{N_c}\le\sqrt{\delta(P)}=M_e^{-1/2}$. Hence for $N_{c^*-1}<M_e\le N_{c^*}$ ($c^*\le c_m$),*
$$E_{X\sim P}[v(X)]\ge c^*-\frac{M_e^{-1/2}-N_{c^*}^{-1/2}}{N_{c^*-1}^{-1/2}-N_{c^*}^{-1/2}}.$$
*In particular, $H_2(P)\ge\log_2 N_c$ forces $E[v(X)]\ge c$ for all randomized/colliding antichains.*

*Proof.* With $a_c=|A\cap L_c|$, Cauchy–Schwarz per nonempty layer gives $\sum_{A\cap L_c}P(x)^2\ge p_c^2/a_c$; Cauchy–Schwarz across layers and LYM ($\sum a_c/N_c\le 1$) give $(\sum_{a_c>0} p_c/\sqrt{N_c})^2\le(\sum p_c^2/a_c)(\sum a_c/N_c)\le\delta(P)$. Since $v_c:=N_c^{-1/2}$ has $v_{c-1}-v_c=(\sqrt{\rho_c}-1)/\sqrt{N_c}$ strictly decreasing on $[1,c_m]$, Thm 1A's supporting-line proof yields the bound. $\square$

## 4. Theorem 3: Non-Antichain Dominance & Top-Ball Collapse

For **any** distribution $P$ on $B(w)$, let $\delta(P):=\Pr_{X,Y\sim P}[Y\preceq X]=\sum_{y\preceq x}P(x)P(y)$ and $\Delta_c:=N_c-N_{c-1}>0$ ($0\le c\le c_m$).

**Theorem 3A (Universal SCD Dominance Bound).**
1. *(Worst-case cap)* *If $\mathrm{supp}(P)\subseteq B_{\le d}:=\{x:v(x)\le d\}$ ($d\le c_m$), then $\delta(P)\ge (2N_d)^{-1}+(2|B_{\le d}|)^{-1}>(2N_d)^{-1}$: dropping incomparability on $B_{\le d}$ gains $<1$ bit over $L_d$.*
2. *(Expected-cost duality)* *If $E[v(X)]\le\mu$, then for any $\alpha>0,\beta\ge 0$ with $\alpha-\beta\mu>0$,*
   $$\delta(P)\ge\frac{(\alpha-\beta\mu)^2}{2\sum_{c=0}^{c_m}\Delta_c\max(0,\alpha-\beta c)^2},$$
   *whose supremum equals $\frac{1}{2}\min\{\sum s_c^2/\Delta_c:s_c\ge 0,\sum s_c=1,\sum c s_c\le\mu\}$.*

*Proof.* Partition $B(w)$ into symmetric chains $C_1,\dots,C_T$; $\Delta_c$ chains start at cost $m_t=c$. Let $q_t=P(C_t)$, $s_c=\sum_{m_t=c}q_t$. Since each $C_t$ is totally ordered, $\sum_{x,y\in C_t:y\preceq x}P(x)P(y)=\frac{1}{2}(q_t^2+\sum_{C_t}P(x)^2)$, so $\delta(P)\ge\frac{1}{2}\sum q_t^2+\frac{1}{2}\sum P(x)^2$. For (1), only $N_d$ chains meet $B_{\le d}$, giving $\sum q_t^2\ge 1/N_d$ and $\sum P(x)^2\ge 1/|B_{\le d}|$. For (2), $v(x)\ge m_t$ gives $\sum c s_c\le\mu$ and Cauchy–Schwarz per $m_t=c$ group yields $\delta(P)\ge\frac{1}{2}\sum s_c^2/\Delta_c$. Letting $g_c=\max(0,\alpha-\beta c)\ge\alpha-\beta c$, $\sum s_c g_c\ge\alpha-\beta\mu>0$, and Cauchy–Schwarz on $I=\{c:g_c>0\}$ gives $(\sum_I s_c g_c)^2\le(\sum_I s_c^2/\Delta_c)(\sum_I\Delta_c g_c^2)$. $\square$

**Theorem 3B (Exact Top-Ball Collapse).** *Every $x\in B_{\le d}$ dominates $\prod_i(x_i+1)$ vectors (all in $B_{\le d}$), so for uniform $U(B_{\le d})$,*
$$\delta(U(B_{\le d}))=\frac{\sum_{c=0}^d[z^c]\prod_{i=1}^k\sum_{j=0}^{w_i-1}(j+1)z^j}{(\sum_{c=0}^d N_c)^2}.$$
On $[16]^{66}$ at $d=442$, $\log_2|B_{\le 442}|=260.37$, yet $-\log_2\delta(U(B_{\le 442}))=\mathbf{88.40}$ bits (168-bit loss vs. $L_{442}$'s $256.01$); its peak over $d\in[1,495]$ is **$103.87$ bits** ($d=249$). Thus top-of-hypercube codes (2025/889) cannot sample $B_{\le d}$ uniformly.

## 5. Theorem 4: ROM/QROM Security & SNARK Aggregation

Incomparability is combinatorial, not a security theorem. For salted OTS over $B(w)$ with tweakable chains $F_{\mathrm{pk},i,j}$ and oracle $H_{\mathrm{pk}}(m,\rho)\sim P$ (fresh salt $\rho\leftarrow\{0,1\}^r$), any 1-EUF-CMA forgery $(m',\rho',\sigma')\neq(m^*,\rho^*,\sigma^*)$ splits into:
- **Dominance ($E(m',\rho')\preceq E(m^*,\rho^*)$):** Zero chain inversions. In **ROM** ($q_H$ queries), salt collision is $\le q_H/2^r$ and each pre-/post-signing query hits the downward cone w.p. $\delta(P)$, giving $\le q_H/2^r+q_H\delta(P)$. In **QROM** (O2H; Zhandry CRYPTO 2019 compressed-oracle search), salt guessing is $O(q_H/2^{r/2})$, $q_1$ pre-signing queries store $\le q_1$ entries independent of fresh $X\sim P$, and $q_2$ post-signing queries succeed w.p. $\le 8(q_2+1)^2\delta_P(X)$ per $X$, giving $\le O(q_H/2^{r/2})+q_1\delta(P)+8(q_2+1)^2\delta(P)$. Without fresh salt, adaptive $m^*$ replaces $\delta(P)$ by $\max_x\delta_P(x)$; without $\mathrm{pk}$-separation over $N$ signers, multi-target queries lose factor $N$.
- **Chain inversion ($E(m',\rho')\not\preceq E(m^*,\rho^*)$):** Some $i$ has $c'_i>c^*_i$, inverting a chain step; W-OTS+ tweakable-chain reductions (Hülsing 2013; Hülsing–Rijneveld–Song PKC 2016) bound this by $\mathrm{Adv}^{\mathrm{M-SPR/OW}}_{F,k,w}$ (tight with per-key/chain/step tweaks).

**SNARK aggregation & retry conservation.** Target-sum onto $L_d$ (ePrint 2025/055) checks $\sum c_i=d$ in-SNARK ($k$ adds vs. $\le\sum w_i$ 256-bit steps in PR #16), while retries $T_r=V/N_d$ obey $\log_2 T_r+\lambda_d=\sum\log_2 w_i$ ($\lambda_d:=\log_2 N_d$).

| Scheme / Layout | B | Verify | Sign | $\lambda_d$ | Thm 2 | Thm 3A | Retries | SNARK Check |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| W-OTS+ (RFC 8391, $[16]^{67}$) | 2144 | ~495/990 | ~495 | 256 | — | — | 0 | $O(k)$ csum |
| PR #7/#16 $L_{442}$ ($[16]^{66}$) | 2112 | 442/442 | 548 | 256.01 | 441.853 | 405.883 | 0 | $\le 1056$ big-int |
| **Thm 1B** ($[16]^{66}$) | 2112 | **441.874**/442 | 548.1 | 256.00 | 441.854 | 405.883 | 0 | $\le 1056$+1 cmp |
| TS $L_{442}$ ($[16]^{66}$) | 2112 | 442/442 | 548 | 256.01 | 441.853 | 405.883 | 254.6 | $k=66$ adds |
| PR #10 TS ($[15]^{52}\times[16]^{15}$) | 2144 | 442/442 | 511 | 256.00 | 441.942 | 400.022 | **142.6** | $k=67$ adds |
| TS $L_{400}$ ($[16]^{67}$) | 2144 | 400/400 | 605 | 256.10 | 399.067 | 376.263 | 3825 | $k=67$ adds |
| TS $L_{211}$ ($[16]^{34}$) | 1088 | 211/211 | 299 | 128.01 | 210.937 | 187.540 | 255.0 | $k=34$ adds |
| $L_{67}$ ($[16]^{66}$) | 2112 | 67/67 | 923 | 128.13 | 66.889 | 64.452 | $2^{135.9}$ | Rank req. |

At $\lambda_d=128$ on $[16]^{66}$, $L_{67}$ sits $2.55$ steps above Thm 3A ($64.452$) and $1$ step above the worst-case cap ($d\ge 66$); at $\lambda_d=256$, PR #10 cuts retries $44\%$ ($142.6$ vs. $254.6$).

## 6. Verification, Limitations, and References

**Verification:** Small-poset brute-force checks ($w\in\{(4,2),(2,3,4),(2,3,5),(3,3,3),(2,2,3,4)\}$), 2-layer round trips, exact `Fraction` duality certificates (Thm 3A), and all table values passed in Python 3.13.15 ($N_c,W_c$ convolution).

**Limitations:** Written note, not Lean-checked. External results (SCD 1951; Clements–Lindström 1969; Hsieh–Kleitman 1973; Harper 1974; Cover 1973; Hülsing 2013/2016; Zhandry 2019) are cited. Thm 1B is two-layer optimal, leaving a $0.01964$-step gap to Thm 1A on $[16]^{66}$. Thm 4 assumes ROM/QROM and tweakable chains; SNARK circuits, Merkle paths, and lattices are out of scope.

**References:** PRs #7,#10,#14,#15,#16; de Bruijn et al. 1951; Clements–Lindström, JCT 7:230 (1969); Hsieh–Kleitman 1973; Harper 1974; Cover 1973; Hülsing 2013, RFC 8391, Hülsing–Rijneveld–Song PKC 2016; Zhandry CRYPTO 2019; ePrint 2023/850, 2025/055, 2025/889.
