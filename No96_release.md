---
title: "Structural Stabilization and Exact Extremal Bounds for Dense Sidon Set Systems"
author: "Ryutaro Yonezu"
date: "Research No. 96 — v1.0 — 2026-12-09"
lang: en
---

DOI: https://doi.org/10.5281/zenodo.24982050

# Abstract

We study Sidon systems of subsets of an integer interval whose cardinality differs from the interval length by a fixed deficit $r$. We prove stabilization at $N\geq 3r+2$, characterize exact sumset-row equivalence, and show that $3r+2$ is the first permanent availability threshold for the full stable signature universe. The threshold need not be the first permanent onset of the extremal value. Finite exact computations yield $M_1=3$, $M_2=5$, $M_3=7$, and $M_4=12$, where $M_r$ denotes the stable maximum. We also obtain $17\leq M_5\leq60$ and $20\leq M_6\leq117$. These results use no companion entropy bounds. The finite upper bounds are computer-assisted. A separately implemented AI audit reproduced the profile enumeration and the exclusion of all 415 size-13 representatives for $r=4$, and a subsequent delta audit reproduced the aggregate upper bounds. Human peer review and proof-level priority verification remain outstanding.

# 1. Definitions and context

Let $I_N=\{0,\ldots,N-1\}$, $r\geq1$, $N>r$, and $k=N-r$. For subsets $A,B$ of $I_N$, write $A+B=\{a+b:a\in A,b\in B\}$. A Sidon system is a family of $k$-subsets for which all sumsets of unordered member pairs, including self-pairs, are distinct. Let $F_k(N)$ denote the maximum size of such a family. Translation to $\{1,\ldots,N\}$ preserves all comparisons. This is a set-system problem, not the ordinary Sidon-subset problem.

Cilleruelo, Serra and Wötzel [1] studied the fixed-$k$ regime. Their Theorems 1.3 and 1.4 imply $F_k(N)=\Theta_k(N^{k-1})$ for fixed $k\geq2$, including $F_2(N)=2N-3$ for $N>2$ and $F_3(N)=N^2/2+O(N)$. Here the deficit $r=N-k$, rather than $k$, is fixed. The withdrawn preprint [2] and its related conference abstract [3] are not used as sources of valid theorems. Fringe-based methods also occur in the study of missing sums and differences [4]. We make no priority claim for those methods, or for standard exhaustive-search and capacity-counting techniques.

# 2. Stabilization and exact row classes

**Lemma 1 (central saturation).** For two $r$-hole sets $A,B$, the interval $[2r,2N-2-2r]$ is contained in $A+B$ whenever it is nonempty. Each integer in that interval has at least $2r+1$ ordered representations in $I_N\times I_N$, and the $2r$ deletions destroy at most $2r$ of them. For $N\geq2r+1$, the two output fringes of indices less than $2r$ from their respective ends are disjoint. The left fringe depends only on the first $2r$ input positions; reflection gives the right fringe. Together they determine equality of the full sumsets.

**Theorem 2 (canonical fringe quotient).** For $N\geq3r+2$, let $L(A)$ be the increasing tuple of the first $r+1$ elements of $A$, and $R(A)$ the corresponding tuple of $N-1-A$. Define $C(A)=(L(A),R(A))$. Then the set of admissible signatures is independent of $N$, and

$$M_r:=F_{2r+2}(3r+2)=F_{N-r}(N)\qquad(N\geq3r+2).$$

*Proof.* The tuples are disjoint in original coordinates because $|A|\geq2r+2$. If $s<N$ and the last entry of $L(A)$ is at most $s$, then there are at least $r+1$ summands of $A$ at most $s$. At most $r$ can be invalidated by holes of $B$ at their complementary positions. Otherwise all elements of $A$ up to $s$ occur in $L(A)$. Thus for $s<2r$ membership of $s$ in $A+B$ is determined by $L(A),L(B)$: if either tuple ends at or before $s$ the sum is present; otherwise enumerate the tuple pairs. Reflection determines the other output fringe. Lemma 1 completes the sumset equality test.

Let $a=\max L-r$ and $b=\max R-r$. These count the holes in the corresponding prefixes; $a,b\geq0$, $a+b\leq r$. Conversely, given such increasing tuples of length $r+1$, place their prefixes of lengths $r+1+a$ and $r+1+b$ at opposite ends of $I_N$. The remaining interval has length $N-2r-2-a-b\geq r-a-b$; delete exactly $r-a-b$ positions there. Every signature is thereby realized for every $N\geq3r+2$. Equal signatures give equal rows and equal self-pair labels and cannot coexist in a Sidon family. Distinct signatures can be represented simultaneously, preserving all pair-label comparisons. This proves stabilization. $\square$

**Theorem 3 (exact row equivalence).** For fixed $N\geq3r+2$, $A$ and $A'$ have identical sumset rows against all $r$-hole partners if and only if $C(A)=C(A')$.

*Proof.* Sufficiency follows from Theorem 2. If the left tuples differ, let $s$ be the first membership difference before either common prefix reaches $r+1$ elements. Orient the pair so $s\notin A$ and $s\in A'$. Then $|A\cap[0,s]|\leq r$ and $s\leq2r-1$: otherwise the missing $s$ and preceding holes exceed $r$. Choose $B$ whose holes include $\{s-x:x\in A\cap[0,s]\}$ and place the remaining holes outside $[0,s]$, possible since $N-1-s\geq r$. Hence $s\notin A+B$ but $0\in B$, so $s\in A'+B$. If only the right tuples differ, use reflection. $\square$

At $N=3r+2$ the tuples contain all $2r+2$ present elements, so there are exactly $\binom{3r+2}{r}$ row classes, equivalently

$$\sum_{a+b\leq r}\binom{r+a}{a}\binom{r+b}{b}=\binom{3r+2}{r}.$$

This quotient is minimal among partitions preserving every sumset row, not necessarily among representations preserving the optimum alone.

**Signature threshold.** At $N=3r+1$ the tuples overlap in exactly one present element, their common terminal position, and $a+b=r$. Conversely every admissible signature with $a+b=r$ is realized at this length by that overlap. These signatures number $\binom{3r+1}{r}$, and the signature with both tuples $0,\ldots,r$ is missing. The local fringe argument and Lemma 1 still apply at this length. Therefore $F_{2r+1}(3r+1)\leq M_r$, with equality exactly when a maximum stable family is supported on the saturated signatures. Permanent availability of the entire stable universe begins at $3r+2$; this does not establish a sharp extremal onset.

# 3. General counting and small deficits

For $N\geq5r$, the input fringes of length $2r$ are disjoint. Let $p,q$ denote the total holes of $A,B$ in the left and right fringes. Then $p+q\leq2r$, and every left fringe sum of index at least $p$ is present, by the representation argument; likewise for the right. If $l,t$ are one plus the greatest missing index on each side (zero if none), then $l+t\leq2r$. A missing mask of length $l$ has $f(0)=1$ or $f(l)=2^{l-1}$ possibilities for $l\geq1$. Its generating function is $(1-z)/(1-2z)$. The number of ordered pairs of masks of total length at most $2r$ is the coefficient of $z^{2r}$ in $(1-z)/(1-2z)^2$, namely $(r+1)4^r$. Thus

$$M_r\leq\left\lfloor\frac{\sqrt{1+8(r+1)4^r}-1}{2}\right\rfloor.$$

This counts a superset of possible labels, not necessarily all realizable labels. Exact finite label enumeration at $r=1,\ldots,6$ gives respectively $8,40,163,615,2176,7318$ distinct labels.

The stable maximum is nondecreasing in the deficit: at sufficiently large $N$ add one interior hole to every member of a maximum $r$-hole system, preserving both input fringes of length $2r$. All original distinctions remain by Lemma 1, so $M_{r+1}\geq M_r$. This does not imply monotonicity in $N$ at fixed deficit.

Write $H_r(N)$ for the maximum when every member contains both endpoints, and $H_0=1$. The canonical signature proof preserves both endpoints, so $H_r(N)=H_r(3r+2)=:H_r$ at $N\geq3r+2$. Exact finite searches with two ordering/pruning rules, sharing their label data, give the following values; the positive witnesses are directly checked by ordinary integer set addition.

$$\begin{array}{c|rrrr}
r&1&2&3&4\\\hline
M_r&3&5&7&12\\
H_r&2&3&4&6
\end{array}$$

The $M_4$ proof is given separately below. For $r=1,2,3$, the exact values at successive $N$ from $r+1$ through $3r+2$ are $2,3,3,3$; $2,5,5,5,5,5$; and $3,7,10,9,8,7,7,7$, respectively. Together with stabilization these give permanent extremal onsets $3,4,9$. The last sequence illustrates that pre-onset values may exceed the stable value. No sharp onset is claimed for $r=4$.

# 4. Exact computer-assisted result for deficit four

**Endpoint types and necessary conditions.** A member has type $t=(a,b)=(\min A,N-1-\max A)$, with $a+b\leq r$. Let $x_t$ count selected members of that type. Translating the group by $-a$ produces endpoint-containing sets of deficit $r-a-b$ in an interval of length $N-a-b\geq3(r-a-b)+2$. Consequently $x_t\leq H_{r-a-b}$. For each type $t$ let $D[t]$ count its distinct diagonal labels; $P[t,u]$ count the distinct pair labels of types $t,u$; and $E[s,z]$ count all labels with minimum $s$ and reflected maximum $z$. Reflection of an output uses $2N-2$. These counts are computed in the entire reference universe. Necessary conditions are

$$x_t\leq D[t],\qquad \binom{x_t+1}{2}\leq P[t,t],\qquad x_tx_u\leq P[t,u]\quad(t\ne u).$$

For every $(s,z)$ the sum of the same pair demands over unordered type pairs with componentwise sum $(s,z)$ is at most $E[s,z]$. Two vertices are compatible only if their two diagonal labels and mutual label are all distinct. For each candidate $A$ of type $t$, the number of distinct compatible mutual labels with partners of type $u$ must be at least $x_u-\mathbf1_{t=u}$ if $A$ is selected. Viable candidates in type $t$ must offer at least $x_t$ distinct diagonal labels. These tests are necessary only. Enumerate nonnegative integer counts, rejecting violated necessary conditions; partial assigned demands cannot decrease under extension.

For each surviving profile repeatedly remove candidates that fail the compatible mutual-label requirement against the current viable sets. Any actual family survives each deletion by induction. Reject if the remaining distinct diagonal count is insufficient. At closure check unions of available diagonal and compatible cross labels for each unordered type pair and each endpoint-sum class against their required pair counts (diagonals included only for equal types). Also, for each candidate row and partner type, form a bipartite graph between partner diagonal labels and compatible mutual labels. The required partners must yield a matching of size $x_u-\mathbf1_{t=u}$, since both sets of labels must be distinct. This supplies an additional necessary condition. None of the tests asserts sufficiency.

**Exact search invariant.** Let $S$ be the selected family and $U$ its used labels including diagonals. For each remaining candidate $a$, let $D(a)$ be its diagonal label and all labels of pairs $(a,s)$ with $s\in S$. These must be mutually distinct and disjoint from $U$. Two different candidates $a,b$ can be added simultaneously exactly when $D(a)\cap D(b)=\varnothing$ and the label of $(a,b)$ lies outside $U\cup D(a)\cup D(b)$. This follows by listing every newly introduced unordered pair.

If $x_j$ further members of type $j$ are needed, a candidate of type $i$ must have at least $x_j-\mathbf1_{i=j}$ compatible partners in group $j$ with distinct diagonal labels and distinct cross labels. Each of these two available label sets must meet the required cardinality separately. Delete failing candidates to a fixed point; any valid completion survives. A type with too few distinct surviving diagonals makes the state impossible. Choose a positive-demand type by a heuristic that affects only search order. Branch over its candidates in fixed retained order, keeping only later candidates of the chosen type and admissible candidates of other types. Any valid completion has a first candidate in that type and is represented in one branch. Update $U$ and $D$ exactly when adding a member. Total remaining demand decreases strictly; zero demand produces a valid witness. A node cap is recorded as LIMIT, never ABSENT. Thus a completed ABSENT excludes the entire profile, subject to implementation correctness.

**Computation.** At $r=4,N=14$, the reference universe consists of 1001 ten-element sets and 615 distinct labels from 501501 unordered pairs. At target 13 the initial necessary constraints leave 1315 profiles, the refinement leaves 792, and reflection $A\mapsto13-A$ reduces these to 415 orbit representatives. Reflection preserves injectivity and swaps types. Exhaustive search of all representatives at a cap of 1000000 nodes/profile returns 415 ABSENT, zero LIMIT, zero FOUND, and 1311624 nodes. A separately written AI-auditor solver reproduced the profile sets and all 415 exclusions in two modes (43590179 and 506314 nodes, respectively); the latter mode was rerun during the delta audit. These are not two independent human reviewers. The exclusion of a 13-member family excludes larger families by heredity.

The following twelve decimal masks (bit $i$ denotes element $i\in I_{14}$) give a positive certificate:

```
6138 8166 16105 16354 10234 6137
12280 11119 4089 1535 16356 7155
```

They have ten set bits each; the 78 unordered sums including diagonals are distinct by direct integer set addition. Theorem 2 lifts the certificate and the upper bound to every $N\geq14$. Therefore $\boxed{M_4=12}$ (computer-assisted).

# 5. Aggregate capacities for deficits five and six

For levels $s=a+b$, write $x_s$ for the total selected members in those types. Then $x_s\leq(s+1)H_{r-s}$. A pair of members of levels $i,j$ has output minimum plus reflected maximum $i+j$. Let $E_s$ count all distinct labels of that endpoint total in the reference universe. Injectivity gives

$$\sum_{\substack{i<j\\i+j=s}} x_i x_j+\sum_{\substack{i\\2i=s}}\binom{x_i+1}{2}\leq E_s.$$

For level zero both endpoints belong to every member, so all $H_r(H_r+1)/2$ distinct unordered sums of a maximum endpoint-restricted family lie in class $(0,0)$, counted by $E_0$. Thus $H_r\leq\lfloor(\sqrt{1+8E_0}-1)/2\rfloor$. The exact $E_0$ values 415 and 1286 imply $H_5\leq28$, $H_6\leq50$.

Exact label counts, in ascending $s$, are:

| $r$ | $E_0,\ldots,E_{2r}$ |
|---:|:---|
|5| 415, 484, 468, 292, 225, 120, 84, 40, 27, 10, 11 |
|6| 1286, 1574, 1509, 1040, 780, 438, 315, 160, 108, 50, 33, 12, 13 |

Enumerate integer vectors with the level caps and aggregate inequalities. All terms are nonnegative and nondecreasing in the counts, so pruning of partial assignments cannot remove a feasible extension. The supplied target checker excludes every vector of total 61 for $r=5$ and total 118 for $r=6$. The auditor independently regenerated the label counts and excluded these targets. By heredity, $M_5\leq60$ and $M_6\leq117$. The fixed lower-bound witnesses in `V15/witnesses_v15.json` have respectively 17 and 20 members and 153 and 210 distinct unordered sums. Hence the ranges are $17\leq M_5\leq60$ and $20\leq M_6\leq117$. Neither is an exact value. No companion entropy bound is used.

# 6. Reproducibility and limitations

The companion reproduction ZIP retains the finite-search code, input tables, witness data and recorded outputs from the cumulative v0.23 archive. `REPRODUCTION.md` identifies the critical stages and the optional historical stages. The C++ solvers require GCC with C++17 support; the Python verification uses Python 3. The core stages regenerate capacity and row tables, regenerate/refine size-13 profiles, and replay all 415 representatives. For the aggregate bounds, the target checker uses archived $E_s$ counts; fresh enumeration is a separate expensive stage. A timeout or LIMIT is not an exclusion. Full historical reruns are not asserted.

The prior Linux author replay and the author-reported Windows M4 replay agreed on the 415 results and node count. The Windows run reused archived capacity and row tables; its raw artifacts were not independently retrieved. The AI auditor separately regenerated those tables and reproduced the complete exclusion, and the delta audit re-enumerated the aggregate label counts. The optional CP-SAT model was only partially tested: the fixed positive control passed, but the author-reported Windows size-13 attempt had ten UNKNOWN results before interruption. It is not part of the proof; no complete CP-SAT coverage is claimed. The independent audit and delta audit were performed by the same AI auditor. Neither human peer review nor formal proof verification is claimed.

The structural reduction, completeness of necessary profile generation and exact-search implementation are critical dependencies of the computer-assisted results. Further review of them by a second reviewer and a more comprehensive literature investigation remain outstanding. Novelty is inconclusive; references are partial.

# References

[1] J. Cilleruelo, O. Serra and M. Wötzel, *Sidon set systems*, Rev. Mat. Iberoam. 36 (2020), 1527–1548. [doi:10.4171/RMI/1174](https://doi.org/10.4171/RMI/1174).

[2] M. Wötzel, *The structure of Sidon set systems*, [arXiv:2211.14011v2](https://arxiv.org/abs/2211.14011v2), official version-specific record marked withdrawn on 19 February 2024; the stated reason concerns an unrepaired flaw in Theorem 5. Cited solely for historical context.

[3] M. Wötzel, *The structure of Sidon set systems*, EUROCOMB 2023, 826–831. [doi:10.5817/CZ.MUNI.EUROCOMB23-114](https://doi.org/10.5817/CZ.MUNI.EUROCOMB23-114). No formal withdrawal of the conference version is asserted; its dependent theorem is not invoked.

[4] Y. Zhao, *Sets characterized by missing sums and differences*, [arXiv:0911.2292](https://arxiv.org/abs/0911.2292). Related fringe methods; no priority conclusion is drawn.
