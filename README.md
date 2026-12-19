# Abhishek Methuku

I work in **probabilistic and extremal combinatorics**.

[Website](https://sites.google.com/view/abhishekmethuku/home) · [Publications](https://sites.google.com/view/abhishekmethuku/research) · [Google Scholar](https://scholar.google.com/citations?user=cJOfkakAAAAJ&hl=en)

## Research projects

### [On the number of uncovered vertices of a random greedy matching](https://github.com/methuku-git-hub/random-greedy-matching-lean)

**Paper authors** — Dong Yeap Kang and Abhishek Methuku.

The Lean formalisation proves Theorem 1.2, the expectation bound for every $k\ge 3$ and $D\ge 1$ in the linear case.

[Lean formalisation](https://github.com/methuku-git-hub/random-greedy-matching-lean/blob/36b7aaa4682ce76b02b88a6f9706b16526001693/Solution.lean) (19 December 2026) · [Statement](https://github.com/methuku-git-hub/random-greedy-matching-lean/blob/36b7aaa4682ce76b02b88a6f9706b16526001693/Challenge.lean)

**Paper abstract**

Let $k\ge 3$ be fixed and let $H$ be a $D$-regular linear $k$-uniform hypergraph on $n$ vertices, where $D\ge 1$. The random greedy matching algorithm considers the edges of $H$ in a uniformly random order and selects each edge that is disjoint from all previously selected edges. Let $U$ be the number of vertices left uncovered. We show that

$$
\mathbb E U\le K_k nD^{-1/(k-1)}
$$

for a constant $K_k$ depending only on $k$. This proves a conjecture of Alon, Kim and Spencer (1997) in a stronger form, removing the polylogarithmic factor $(\log n)^{O(1)}$ from their conjectured bound.

We also show that $U\le K_k nD^{-1/(k-1)}$ with high probability as $D\to\infty$. This establishes the upper bound in a conjecture of Grable (1997). A result of Keevash (2026) shows that these estimates are sharp up to constant factors for each $k\ge 3$.

More generally, let $H$ be a $D_0$-regular $k$-uniform hypergraph on $n$ vertices. We allow repeated edges and count each copy separately. Let $\Lambda>0$ be the maximum number of edges containing a pair of distinct vertices. The algorithm leaves at most $K_k n(\Lambda/D_0)^{1/(k-1)}$ vertices uncovered in expectation and, as $D_0/\Lambda\to\infty$, with high probability.

### [Hitting times for designs in random hypergraphs](https://github.com/methuku-git-hub/ordinary-designs-lean)

**Paper authors** — Dong Yeap Kang, Hyunwoo Lee, Yongjin Lee and Abhishek Methuku.

The Lean formalization proves Lemma 2 on prescribing a packing at the hitting times, derives Theorem 1 from this lemma and derives Corollary 3 from Theorem 1.

[Lean formalisation](https://github.com/methuku-git-hub/ordinary-designs-lean/blob/5cfa8c31c6c37b527ba1541de214ee1827c43cb7/Solution.lean) (17 December 2026, [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-19-000196&version=1))

**Paper abstract**

Fix integers $k>t\ge 1$ and $\lambda\ge 1$. Let $n$ tend to infinity through values satisfying the necessary divisibility conditions for a $t\text{-}(n,k,\lambda)$ design. Expose the $k$-subsets of an $n$-element set one at a time in a uniformly random order. We prove that, with high probability, a simple $t\text{-}(n,k,\lambda)$ design first appears exactly when every $t$-set has been covered at least $\lambda$ times. For $\lambda=1$, this determines the hitting time for Steiner systems.

We also determine the sharp threshold for the existence of such a design in the binomial random $k$-uniform hypergraph $H^k(n,p)$. Write $N=\binom{n}{t}$ and $B=\binom{n-t}{k-t}$. For each fixed $x\in\mathbb R$, if

$$
pB=\log N+(\lambda-1)\log\log N-\log((\lambda-1)!)+x,
$$

then the probability that $H^k(n,p)$ contains a simple $t\text{-}(n,k,\lambda)$ design tends to $\exp(-e^{-x})$.

For $t\ge 2$, we can further require the design at the hitting time to contain a member of a prescribed family $\mathcal P$ of partial Steiner systems. In each member, every $t$-set must lie in at most one block and every $(t-1)$-set in at most $\varepsilon n$ blocks, for a sufficiently small constant $\varepsilon>0$. We also impose a spread condition that must hold even after forbidding up to a $\delta$-fraction of the $k$-sets through each point, for some fixed $\delta>0$. For every such choice of forbidden blocks, it must be possible to sample $P\in\mathcal P$ avoiding all forbidden blocks such that the probability that $P$ contains any given set of $s$ distinct blocks is at most $(\varepsilon n^{t-k})^s$. This prescribed-packing result is a key ingredient in our companion paper on hitting times for resolvable designs.

### [Hitting times for resolvable designs in random hypergraphs](https://github.com/methuku-git-hub/resolvable-designs-lean)

**Paper authors** — Dong Yeap Kang, Hyunwoo Lee, Yongjin Lee and Abhishek Methuku.

The Lean formalization proves Proposition 2 on forcing resolutions. Theorem 1 uses only the prescribed-packing lemma from the companion paper, and Corollary 3 follows from Theorem 1.

[Lean formalisation](https://github.com/methuku-git-hub/resolvable-designs-lean/blob/a3c373e0e45358c03d18f3d78119b5887f6ffaf3/ResolvableSolution.lean) (17 December 2026, [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-19-000197&version=1)) · [Proof with Lemma I.2](https://github.com/methuku-git-hub/resolvable-designs-lean/blob/a3c373e0e45358c03d18f3d78119b5887f6ffaf3/WithPaperI.lean)

**Paper abstract**

A design is resolvable if its blocks can be partitioned into parallel classes, each of which partitions the point set. Fix integers $k>t\ge 1$ and $\lambda\ge 1$, and let $n$ tend to infinity through multiples of $k$ satisfying the necessary divisibility conditions for a $t\text{-}(n,k,\lambda)$ design.

Expose the $k$-subsets of an $n$-element set in a uniformly random order. We prove that, with high probability, a simple resolvable $t\text{-}(n,k,\lambda)$ design first appears exactly when every $t$-set has been covered at least $\lambda$ times. In particular, when $n\equiv 3\pmod{6}$, a Kirkman triple system appears with high probability as soon as the last pair is covered in the random triple process.

Let $M$ be the number of blocks in a $t\text{-}(n,k,\lambda)$ design and $r$ the number of blocks through a point. For $t\ge 2$ and any fixed $0<\varepsilon<1$, with high probability some design present at this hitting time admits at least $r^{(1-\varepsilon)M}$ distinct partitions of its blocks into parallel classes. This bound is asymptotically optimal in the exponent, since there are at most $r^M$ such partitions.

A key ingredient of our proof for $t\ge 2$ is the construction of partial Steiner systems, that is, collections of $k$-sets in which every $t$-set is covered at most once. These systems have small maximum $(t-1)$-degree and are constructed so that every $t\text{-}(n,k,\lambda)$ design containing one of them admits at least $r^{(1-\varepsilon)M}$ distinct partitions into parallel classes. We then apply the prescribed-packing lemma from our companion paper on hitting times for designs to obtain such a design at the hitting time.

We also determine the sharp threshold for the existence of a resolvable design in the binomial random $k$-uniform hypergraph $H^k(n,p)$. Write $N=\binom{n}{t}$ and $B=\binom{n-t}{k-t}$. For each fixed $x\in\mathbb R$, if

$$
pB=\log N+(\lambda-1)\log\log N-\log((\lambda-1)!)+x,
$$

then the probability that $H^k(n,p)$ contains a simple resolvable $t\text{-}(n,k,\lambda)$ design tends to $\exp(-e^{-x})$. For $t\ge 2$, the same limit holds for the probability that $H^k(n,p)$ contains a design admitting at least $r^{(1-\varepsilon)M}$ distinct partitions into parallel classes.

### [Ramsey numbers of loose triangles versus cliques](https://github.com/methuku-git-hub/loose-triangle-ramsey-lean)

**Paper authors** Ayush Basu, Abhishek Dhawan, Bowen Li and Abhishek Methuku.

[Lean formalisation of both Ramsey bounds](https://github.com/methuku-git-hub/loose-triangle-ramsey-lean/blob/7b8a1fb07eecd664c9a37770f57f8ba46ad6f0b7/Solution.lean#L14)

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

[Lean formalisation](https://github.com/methuku-git-hub/list-efl-lean/blob/b14be5d12ecd3ae13dfa59ad005748d08dfce0f1/Solution.lean) (16 December 2026, [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-19-000119&version=1))

**Paper abstract**

We prove that for all sufficiently large integers $n$ and all integers $t\ge 1$, every $n$-vertex multihypergraph with maximum degree at most $tn$ and maximum codegree at most $t$ has list chromatic index at most $tn$. In particular, taking $t=1$ answers a longstanding question of Faber for all sufficiently large $n$.

### [A proof of the Erdős–Nešetřil conjecture for large $\Delta$](https://github.com/methuku-git-hub/erdos-nesetril-lean)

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

The repository formalizes the paper’s main Ramsey theorem in Lean.

[Lean formalisation](https://github.com/methuku-git-hub/tp3-ramsey-lean/blob/323a2c59f9cf617414b76b26e8449da1faab3eb9/Solution.lean) (26 November 2026, [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-26-000054&version=1))

**Paper abstract**

Let $r(P_s,t)$ denote the Ramsey number of the 3-uniform tight path with
$s$ edges versus a clique on $t$ vertices. Results of Phelps and Rödl give
$r(P_2,t)=\Theta(t^2/\log t)$. In 2013, Cooper and Mubayi proved that
$r(P_s,t)=\Theta(t^2)$ for every fixed $s\ge4$. For the remaining case
$s=3$, they asked for the order of $r(P_3,t)$, a question later reiterated
by Bohman, Mubayi and Picollelli. Together, these results give a lower bound
of $\Omega(t^2/\log t)$ and an upper bound of $O(t^2)$ for $r(P_3,t)$.
We improve the upper bound to $O(t^2/\log\log t)$, confirming the
subquadratic growth predicted by Mattheus, Mubayi, Nie and Verstraëte.

### [Upper and lower bounds for locally Ramsey graphs](https://github.com/methuku-git-hub/locally-ramsey-lean/tree/superpolylog)

**Paper authors:** József Balogh, Matija Bucić, Haoran Luo and Abhishek Methuku.

[Lean formalisation](https://github.com/methuku-git-hub/locally-ramsey-lean/blob/8b73c26e8647dc9347a6f5165e4deb59e7c8128d/Solution.lean) (14 December 2026, [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-26-000030&version=2)) · [Verification records](https://github.com/methuku-git-hub/locally-ramsey-lean/tree/8b73c26e8647dc9347a6f5165e4deb59e7c8128d/verification/december) · [Earlier version](https://github.com/methuku-git-hub/locally-ramsey-lean/blob/c0e129b37ab3fc891b2fb7b7dda9583b2b2530b9/Solution.lean) (26 November 2026, [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-26-000030&version=1))

**Abstract**

Let $m(n)$ be the least $m$ for which there is a graph on $n$ vertices
in which every set of $m$ vertices contains both a clique and an independent
set of order $\lceil\log_2 n\rceil$. We prove that there are absolute
constants $c,C>0$ such that, for all sufficiently large $n$,

$$
c\,\frac{(\ln\ln n)^2}{\ln\ln\ln n} \le \ln m(n) \le C(\ln\ln n)^2.
$$

Thus the upper and lower bounds on $\ln m(n)$ differ by a factor of
order $\ln\ln\ln n$. In particular, $m(n)$ grows faster than every fixed
power of $\log n$. This gives negative answers to a question of Erdős
(1991) and a question of Alon and Sudakov (2007).

### [Sharp Dirac thresholds for the generalized Oberwolfach problem](https://github.com/methuku-git-hub/generalized-oberwolfach-lean)

**Paper authors:** Dong Yeap Kang, Abhishek Methuku and Pablo Oviedo.

The repository formalizes the paper’s main theorem in Lean.

[Lean formalisation](https://github.com/methuku-git-hub/generalized-oberwolfach-lean/blob/c0d30d23c6c58dc41c03c9ce126e1ce1d846519a/Solution.lean) (18 November 2026, [Palomar](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-18-000003&version=1))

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

### [Nearly linear directed cycles in vertex-transitive digraphs](https://github.com/methuku-git-hub/Nearly-linear-directed-cycles-in-vertex-transitive-digraphs)

**Paper authors:** Bowen Li and Abhishek Methuku.

The repository formalizes the near-linear cycle theorem in Lean; the paper’s construction of examples with a linear gap is outside its scope.

[Lean formalisation](https://github.com/methuku-git-hub/Nearly-linear-directed-cycles-in-vertex-transitive-digraphs/blob/16f43c7731a2d973e989c5e9006b62088dd3068d/directed-cycles-lean/Solution.lean) (27 October 2026, [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-10-27-000007&version=1))

**Paper abstract**

The search for Hamiltonian cycles in vertex-transitive graphs and digraphs is a classical problem at the interface of graph theory and group theory. Trotter and Erdős showed in 1978 that connected vertex-transitive digraphs need not be Hamiltonian. In light of this result, Alspach asked in 1981 whether their longest directed cycles can miss arbitrarily many vertices. Bucić, Hendrey, Mohar, Steiner and Yepremyan recently answered this question by constructing examples in which the longest directed cycle omits $(1-o(1))\log n$ vertices, and conjectured that the number omitted can be linear. We confirm their conjecture by constructing infinitely many connected vertex-transitive digraphs on $n$ vertices whose longest directed cycle omits at least $n/12$ vertices.

We also prove that every connected vertex-transitive digraph on $n$ vertices contains a directed cycle of length $n^{1-o(1)}$. The proof uses a structural theorem of Tessera and Tointon to partition the vertices into equal-sized sets of small undirected diameter. For large parts, we join short directed paths while controlling their intersections. For small parts, we use the group structure of the quotient to construct a long cycle and choose the walks replacing its edges so that the resulting cycle has no repeated vertices.

[Browse all repositories →](https://github.com/methuku-git-hub?tab=repositories)
