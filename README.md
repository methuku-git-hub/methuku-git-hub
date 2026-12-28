# Abhishek Methuku

I work in **probabilistic and extremal combinatorics**.

[Website](https://sites.google.com/view/abhishekmethuku/home) · [Publications](https://sites.google.com/view/abhishekmethuku/research) · [Research and PDFs](https://methuku-git-hub.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=cJOfkakAAAAJ&hl=en)

## Research projects

### [On the number of uncovered vertices of a random greedy matching](https://github.com/methuku-git-hub/random-greedy-matching-lean)

**Paper authors:** Dong Yeap Kang, Yongjin Lee and Abhishek Methuku.

The Lean formalisation proves both parts of the weighted Theorem 1.4 and derives Theorems 1.2 and 1.3 and Corollary 1.5 from it.

[Lean formalisation](https://github.com/methuku-git-hub/random-greedy-matching-lean/blob/c3534aa673bcda7d4c18a607925e5e7a30b36907/Solution.lean) (19 December 2026, [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-21-000084&version=1)) · [Statements](https://github.com/methuku-git-hub/random-greedy-matching-lean/blob/c3534aa673bcda7d4c18a607925e5e7a30b36907/Challenge.lean)

**Paper abstract**

Let $k\ge3$ be fixed and let $H$ be a $D$-regular linear $k$-uniform hypergraph on $n$ vertices, where $D\ge1$. Choose a uniformly random ordering of the edges of $H$. Starting with the empty matching, scan the edges one by one in this order, adding each edge to the matching if and only if it is disjoint from all edges already in the matching.

We prove that the expected number of vertices left uncovered by this matching is $O(nD^{-1/(k-1)})$. This proves a conjecture of Alon, Kim and Spencer (1997) in a stronger form, removing the polylogarithmic factor in $n$ from their conjectured bound.

We also show that, with high probability as $D\to\infty$, the matching covers all but $O(nD^{-1/(k-1)})$ vertices. This establishes the upper bound in a conjecture of Grable (1997). A result of Keevash (2026) shows that these estimates are sharp up to constant factors for every $k\ge3$.

More generally, let $H$ be a $D$-regular $k$-uniform multi-hypergraph on $n$ vertices with maximum codegree $\Lambda$, where we allow repeated edges and count each copy separately. The number of vertices left uncovered is $O(n(\Lambda/D)^{1/(k-1)})$ in expectation and, as $D/\Lambda\to\infty$, with high probability.

### [Hitting times for designs in random hypergraphs](https://github.com/methuku-git-hub/ordinary-designs-lean)

**Paper authors:** Dong Yeap Kang, Jaehoon Kim, Hyunwoo Lee and Abhishek Methuku.

All the main results of the paper have been formalised in Lean, including Theorem 1 on simultaneous hitting times and online schedules, Lemma 2 on prescribing a packing at the hitting times, and Corollary 3 on the critical window and sharp threshold.

[Lean formalisation](https://github.com/methuku-git-hub/ordinary-designs-lean/blob/5cfa8c31c6c37b527ba1541de214ee1827c43cb7/Solution.lean) (17 December 2026, [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-19-000196&version=1))

**Paper abstract**

Fix integers $k>t\ge 1$ and $\lambda\ge 1$. Let $n$ tend to infinity through values satisfying the necessary divisibility conditions for a $t\text{-}(n,k,\lambda)$ design. Expose the $k$-subsets of an $n$-element set one at a time in a uniformly random order. We prove that, with high probability, a simple $t\text{-}(n,k,\lambda)$ design first appears exactly when every $t$-set has been covered at least $\lambda$ times. For $\lambda=1$, this determines the hitting time for Steiner systems.

In particular, we show that, for each fixed $x\in\mathbb R$, if

$$
p=\frac{\log\binom{n}{t}+(\lambda-1)\log\log\binom{n}{t}-\log((\lambda-1)!)+x}{\binom{n-t}{k-t}},
$$

then the probability that $H^k(n,p)$ contains a simple $t\text{-}(n,k,\lambda)$ design tends to $\exp(-e^{-x})$.

### [Hitting times for resolvable designs in random hypergraphs](https://github.com/methuku-git-hub/resolvable-designs-lean)

**Paper authors:** Dong Yeap Kang, Jaehoon Kim, Hyunwoo Lee and Abhishek Methuku.

All the main results of the paper have been formalised in Lean, including Theorem 1 on simultaneous hitting times and the number of resolutions, Proposition 2 on forcing resolutions, and Corollary 3 on the critical window and sharp threshold. The proof of Theorem 1 uses the formalised prescribed-packing lemma from the companion paper.

[Lean formalisation](https://github.com/methuku-git-hub/resolvable-designs-lean/blob/a3c373e0e45358c03d18f3d78119b5887f6ffaf3/ResolvableSolution.lean) (17 December 2026, [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-19-000197&version=1)) · [Proof with Lemma I.2](https://github.com/methuku-git-hub/resolvable-designs-lean/blob/a3c373e0e45358c03d18f3d78119b5887f6ffaf3/WithPaperI.lean)

**Paper abstract**

A design is resolvable if its blocks can be partitioned into parallel classes, each of which partitions the point set. Fix integers $k>t\ge 1$ and $\lambda\ge 1$, and let $n$ tend to infinity through multiples of $k$ satisfying the necessary divisibility conditions for a $t\text{-}(n,k,\lambda)$ design.

Expose the $k$-subsets of an $n$-element set in a uniformly random order. We prove that, with high probability, a simple resolvable $t\text{-}(n,k,\lambda)$ design first appears exactly when every $t$-set has been covered at least $\lambda$ times. When $n\equiv 3\pmod{6}$, a Kirkman triple system appears with high probability as soon as the last pair is covered in the random triple process.

Let $M$ be the number of blocks in a $t\text{-}(n,k,\lambda)$ design and $r$ the number of blocks through a point. For $t\ge 2$ and any fixed $0<\varepsilon<1$, with high probability some design present at this hitting time admits at least $r^{(1-\varepsilon)M}$ distinct partitions of its blocks into parallel classes. This bound is asymptotically optimal in the exponent, since there are at most $r^M$ such partitions.

In particular, we show that, for each fixed $x\in\mathbb R$, if

$$
p=\frac{\log\binom{n}{t}+(\lambda-1)\log\log\binom{n}{t}-\log((\lambda-1)!)+x}{\binom{n-t}{k-t}},
$$

then the probability that $H^k(n,p)$ contains a simple resolvable $t\text{-}(n,k,\lambda)$ design tends to $\exp(-e^{-x})$. For $t\ge 2$, the same limit holds for the probability that $H^k(n,p)$ contains a design admitting at least $r^{(1-\varepsilon)M}$ distinct partitions into parallel classes.

### [Ramsey numbers of loose triangles versus cliques](https://github.com/methuku-git-hub/loose-triangle-ramsey-lean)

**Paper authors:** Ayush Basu, Abhishek Dhawan, Bowen Li and Abhishek Methuku.

The repository formalizes both bounds in Theorem 1.2 in Lean.

[Lean formalisation](https://github.com/methuku-git-hub/loose-triangle-ramsey-lean/blob/f96ab4768a7b6b1a0bafa53715ac7fefefa24fbb/Solution.lean#L14) (18 December 2026, [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-20-000024&version=1))

**Paper abstract**

An $r$-uniform loose triangle $C_3$ consists of three edges of size $r$ that intersect pairwise in exactly one vertex and have no vertex common to all three.
Write $R(C_3,K_t^{(r)})$ for its Ramsey number versus the $r$-uniform clique on $t$ vertices. For graphs, $C_3$ is the usual triangle, and $R(C_3,K_t)$ has order of magnitude $t^2/\log t$ by celebrated results of Ajtai, Komlós, and Szemerédi and of Kim.

Kostochka, Mubayi, and Verstraëte proved that $R(C_3,K_t^{(r)})=O_r(t^{3/2})$ for every fixed $r\ge3$ and showed that this bound is sharp up to a logarithmic factor.
Motivated by the logarithmic saving in the graph case, they conjectured in 2013 that the upper bound could be improved to $o(t^{3/2})$.
This conjecture has since received significant attention and has been reiterated in several papers.
We prove the conjecture and determine the order of magnitude by showing that

$$
R(C_3,K_t^{(r)})=\Theta_r\left(\frac{t^{3/2}}{\sqrt{\log t}}\right).
$$

### [List Erdős–Faber–Lovász conjecture and its generalizations for bounded codegree](https://github.com/methuku-git-hub/list-efl-lean)

**Paper authors:** Dong-yeap Kang, Abhishek Methuku, Aaditya Raghavan and Minh-Quan Vo.

The repository formalizes Theorem 1.1, its minimum-edge-size formulation and Corollary 1.2 in Lean.

[Lean formalisation](https://github.com/methuku-git-hub/list-efl-lean/blob/b14be5d12ecd3ae13dfa59ad005748d08dfce0f1/Solution.lean) (16 December 2026, [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-19-000119&version=1))

**Paper abstract**

We prove that for all sufficiently large integers $n$ and all integers $t\ge 1$, every $n$-vertex multihypergraph with maximum degree at most $tn$ and maximum codegree at most $t$ has list chromatic index at most $tn$. In particular, taking $t=1$ answers a longstanding question of Faber for all sufficiently large $n$.

### [A proof of the Erdős–Nešetřil conjecture for large Δ](https://github.com/methuku-git-hub/erdos-nesetril-lean)

**Paper authors:** Ramon I. Garcia, Bernard Lidický and Abhishek Methuku.

The repository formalizes Theorems 1.2 and 1.3 in Lean, including the exact rational certificate for Proposition 3.5.

[Lean formalisation](https://github.com/methuku-git-hub/erdos-nesetril-lean/blob/2928ef5789f42bd9859f6dc562f6d54288f79431/ENPalomar/Solution.lean) (12 December 2026) · [Certificate and data for Proposition 3.5](https://github.com/methuku-git-hub/erdos-nesetril-certificate)

**Paper abstract**

A strong edge-colouring of a graph is a partition of its edges into induced matchings. In 1985 Erdős and Nešetřil conjectured that every graph of maximum degree $\Delta$ has a strong edge-colouring with at most $\Delta^2 + \lfloor\Delta/2\rfloor^2$ colours, which would be best possible. We prove this conjecture for all sufficiently large $\Delta$.

### [A proof of Vu’s conjecture](https://github.com/methuku-git-hub/vu-list-coloring)

**Paper authors:** Peter Bradshaw and Abhishek Methuku.

The repository formalizes Theorem 1.1 in Lean.

[Lean formalisation](https://github.com/methuku-git-hub/vu-list-coloring/blob/8a54f935dfd47a17174ca3002a8373bd3ff49cc5/Solution.lean) (27 November 2026, [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-11-27-000050&version=1))

**Paper abstract**

In 2002, Vu conjectured that, for every fixed $\zeta>0$, every graph of maximum degree $\Delta$ in which any two distinct vertices have at most $\zeta\Delta$ common neighbors can be properly colored from arbitrary lists of $(\zeta+o(1))\Delta$ colors per vertex. In this paper we prove Vu’s conjecture.

### [On the Ramsey number of a tight path of length 3 versus a clique](https://github.com/methuku-git-hub/tp3-ramsey-lean)

**Paper authors:** Abhishek Dhawan and Abhishek Methuku.

The Lean formalisation proves Theorems 1.1 and 1.2 unconditionally, including both Ramsey bounds.

[Lean formalisation](https://github.com/methuku-git-hub/tp3-ramsey-lean/blob/2538c74948791a887540080f27ab3dde9a6316ae/Solution.lean) (25 December 2026, [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-25-000122&version=1)) · [Statements](https://github.com/methuku-git-hub/tp3-ramsey-lean/blob/2538c74948791a887540080f27ab3dde9a6316ae/Challenge.lean)

**Paper abstract**

Let $r(P_s,t)$ be the least $n$ such that every red–blue colouring of
the triples of an $n$-element set gives either a red tight path $P_s$
or a blue clique of size $t$. The path consists of $s$ consecutive
triples on $s+2$ distinct vertices. In the clique every triple is blue.
Results of Phelps and Rödl [\[33\]](https://combinatorialpress.com/ars/vol21/) give $r(P_2,t)=\Theta(t^2/\log t)$.
In 2013, Cooper and Mubayi [\[14\]](https://arxiv.org/abs/1312.0813) proved that $r(P_s,t)=\Theta(t^2)$
for every fixed $s\ge4$. They asked for the order of $r(P_3,t)$, a
question later reiterated by Bohman, Mubayi and Picollelli [\[9\]](https://arxiv.org/abs/1407.7192).
We show that

$$
r(P_3,t)=\Theta(t^2/\log t),
$$

as suggested by Mattheus, Mubayi, Nie and Verstraëte [\[28\]](https://arxiv.org/abs/2409.01442).
In fact, we prove a stronger statement that yields the upper bound.
For all sufficiently large $d$, every triple system on $n$ vertices
with average degree at most $d$ and containing no $P_3$ has an independent
set of size at least $c n\sqrt{(\log d)/d}$, where $c>0$ is an absolute constant.
For a fixed 3-uniform tight tree $T$ with at least two edges,
we prove that its Ramsey number $r(T,t)$ versus a clique of size
$t$ has order $t^2/\log t$ if all edges of $T$ share a vertex.
In the remaining case, Nie [\[32\]](https://doi.org/10.1002/jgt.70054) proved that $r(T,t)$ has order $t^2$.


### [Upper and lower bounds for locally Ramsey graphs](https://github.com/methuku-git-hub/locally-ramsey-lean/tree/superpolylog)

**Paper authors:** József Balogh, Matija Bucić, Haoran Luo and Abhishek Methuku.

The repository formalizes the upper and lower bounds in Theorem 1 in Lean.

[Lean formalisation](https://github.com/methuku-git-hub/locally-ramsey-lean/blob/8b73c26e8647dc9347a6f5165e4deb59e7c8128d/Solution.lean) (14 December 2026, [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-11-26-000030&version=2)) · [Verification records](https://github.com/methuku-git-hub/locally-ramsey-lean/tree/8b73c26e8647dc9347a6f5165e4deb59e7c8128d/verification/december)

**Paper abstract**

Let $m(n)$ be the least $m$ for which there is a graph on $n$ vertices
in which every set of $m$ vertices contains both a clique and an independent
set of order $\lceil\log_2 n\rceil$. We prove that there are absolute
constants $c,C>0$ such that, for all sufficiently large $n$,

$$
c \frac{(\ln\ln n)^2}{\ln\ln\ln n} \le \ln m(n) \le C(\ln\ln n)^2.
$$

Thus the upper and lower bounds on $\ln m(n)$ differ by a factor of
order $\ln\ln\ln n$. In particular, $m(n)$ grows faster than every fixed
power of $\log n$. This gives negative answers to a question of Erdős
(1991) and a question of Alon and Sudakov (2007).

### [Sharp Dirac thresholds for the generalized Oberwolfach problem](https://github.com/methuku-git-hub/generalized-oberwolfach-lean)

**Paper authors:** Dong Yeap Kang, Abhishek Methuku and Pablo Oviedo.

The repository formalizes the paper’s main theorem in Lean.

[Lean formalisation](https://github.com/methuku-git-hub/generalized-oberwolfach-lean/blob/c0d30d23c6c58dc41c03c9ce126e1ce1d846519a/Solution.lean) (18 November 2026, [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-11-18-000003&version=1))

**Paper abstract**

We prove an asymptotically sharp Dirac-type generalization of the
Oberwolfach problem posed by Ringel in 1967, allowing decompositions
into a prescribed list of possibly different spanning $2$-regular graphs.

For $r\ge3$, let $C_r$ denote the cycle of length $r$, and let $\delta_{C_r}$ denote the asymptotic minimum-degree threshold for a $C_r$-decomposition, that is, the infimum of $d\in[0,1]$ such that every sufficiently large $n$-vertex graph $G$ with $\delta(G)\ge dn$, all vertex degrees even and $r\mid e(G)$ has a $C_r$-decomposition.

For any nonempty set $\mathcal S\subseteq\lbrace 3,4,\ldots\rbrace$ and $\alpha>0$, we show that every sufficiently large $n$-vertex $D$-regular graph with $D$ even and $D\ge(\sup_{r\in\mathcal S}\delta_{C_r}+\alpha)n$ admits an edge-decomposition into any prescribed list $F_1,\ldots,F_{D/2}$ of $2$-regular $n$-vertex graphs whose cycle lengths belong to $\mathcal S$.
The degree condition is asymptotically best possible.

Results of Barber–Kühn–Lo–Osthus on even cycles and of Delcourt–Postle, Granet–Horsley, Hou–Hu–Wang and Granet–Horsley–Santrio on odd cycles determine the cycle-decomposition thresholds:

$$
 \delta_{C_r} =
 \begin{cases}
  2/3,&r=4,\\
  1/2,&r\ge6\text{ even},\\
  1/2+1/(2r-2),&r\ge3\text{ odd}.
 \end{cases}
$$

In particular, $D\ge(3/4+\alpha)n$ suffices for any prescribed list of spanning $2$-regular graphs.
Our theorem settles, in a stronger form, conjectures of Glock–Joos–Kim–Kühn–Osthus (*J. Eur. Math. Soc.*, 2021) and Glock–Kühn–Osthus (*Surveys in Combinatorics 2021*) on sharp Dirac thresholds for the Oberwolfach problem.
It also determines the sharp asymptotic degree threshold for resolvable cycle decompositions of regular graphs.

### [A linear bound for directed cycles in vertex-transitive digraphs](https://github.com/methuku-git-hub/linear-directed-cycles-lean)

**Paper authors:** Bowen Li and Abhishek Methuku.

[Lean formalisation of Theorem 1.1](https://github.com/methuku-git-hub/linear-directed-cycles-lean/blob/981ceadc0e33bd07da042286f33d81108d51d7a7/CycleGap/Solution.lean) · [Proof files and scope](https://github.com/methuku-git-hub/linear-directed-cycles-lean/tree/981ceadc0e33bd07da042286f33d81108d51d7a7)

The Lean proof covers both constructions, the exact gaps for the two-generator Cayley digraphs and their path bound. The formalisation of the general linear lower bound in Theorem 1.2 is in progress.

**Earlier version** · [Nearly linear directed cycles in vertex-transitive digraphs](https://github.com/methuku-git-hub/Nearly-linear-directed-cycles-in-vertex-transitive-digraphs) · [Lean proof of the near-linear bound](https://github.com/methuku-git-hub/Nearly-linear-directed-cycles-in-vertex-transitive-digraphs/blob/16f43c7731a2d973e989c5e9006b62088dd3068d/directed-cycles-lean/Solution.lean) · [Palomar, 27 October 2026](https://palomar-registry.org/entry?id=PALOMAR-2026-10-27-000007&version=1)

**Paper abstract**

A digraph is vertex-transitive if its symmetries can take any vertex to any other while preserving every directed edge. How long a directed cycle must a connected vertex-transitive digraph on $n$ vertices contain? In 1978, Trotter and Erdős showed that a longest directed cycle in such a digraph can miss a vertex. This led Alspach to ask whether a longest directed cycle can miss arbitrarily many vertices.

Bucić, Hendrey, Mohar, Steiner and Yepremyan recently answered Alspach's question by constructing examples in which every directed cycle misses at least $(1-o(1))\log n$ vertices, where $o(1)$ tends to zero as $n$ grows. We confirm their conjecture that the number of missed vertices can be linear in $n$. For infinitely many $n$ we construct connected vertex-transitive digraphs in which a longest directed cycle misses exactly $n/6$ vertices and even a longest directed path misses $(1/6-o(1))n$ vertices. The vertices form a finite group, and each directed edge corresponds to right multiplication by one of two fixed elements.

In the other direction, Bucić, Hendrey, Mohar, Steiner and Yepremyan proved that every connected vertex-transitive digraph on $n\ge 2$ vertices contains a directed cycle of length at least a positive constant times $n^{1/3}$. We prove a lower bound of $\delta n$ for an absolute constant $\delta>0$. In particular, the minimum possible lengths of a longest cycle in the directed and undirected settings have the same order of magnitude, as they conjectured.

[Browse all repositories →](https://github.com/methuku-git-hub?tab=repositories)
