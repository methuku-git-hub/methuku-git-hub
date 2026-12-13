# Abhishek Methuku

I work in **probabilistic and extremal combinatorics**.

[Website](https://sites.google.com/view/abhishekmethuku/home) · [Publications](https://sites.google.com/view/abhishekmethuku/research) · [Google Scholar](https://scholar.google.com/citations?user=cJOfkakAAAAJ&hl=en)

## Research projects

### [A proof of the Erdős–Nešetřil conjecture for large $\Delta$](https://github.com/methuku-git-hub/erdos-nesetril-lean)

**Paper author:** Abhishek Methuku.

The repository formalizes Theorem 1.2 in Lean, including the exact certificate for Proposition 3.6.

[Certificate and data for Proposition 3.6](https://github.com/methuku-git-hub/erdos-nesetril-certificate)

**Paper abstract**

A strong edge-colouring of a graph is a partition of its edges into induced matchings. In 1985 Erdős and Nešetřil conjectured that every graph of maximum degree $\Delta$ has a strong edge-colouring with at most $\Delta^2 + \lfloor\Delta/2\rfloor^2$ colours, which would be best possible. We prove this conjecture for all sufficiently large $\Delta$.

### [A proof of Vu’s conjecture](https://github.com/methuku-git-hub/vu-list-coloring)

**Paper authors:** Peter Bradshaw and Abhishek Methuku.

The repository formalizes Theorem 1.1 in Lean.

[Lean formalisation (Palomar; registered 27 November 2026)](https://palomar-registry.org/entry?id=PALOMAR-2026-11-27-000050&version=1)

**Paper abstract**

In 2002, Vu conjectured that, for every fixed $\zeta>0$, every graph of maximum degree $\Delta$ in which any two distinct vertices have at most $\zeta\Delta$ common neighbors can be properly colored from arbitrary lists of $(\zeta+o(1))\Delta$ colors per vertex. In this paper we prove Vu’s conjecture.

### [On the Ramsey number of a tight path of length 3 versus a clique](https://github.com/methuku-git-hub/tp3-ramsey-lean)

**Paper authors:** Abhishek Dhawan and Abhishek Methuku.

The repository formalizes the paper’s main Ramsey theorem in Lean.

[Lean formalisation (Palomar; registered 26 November 2026)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-26-000054&version=1)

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

### [Bounds for locally Ramsey graphs](https://github.com/methuku-git-hub/locally-ramsey-lean/tree/superpolylog)

**Paper authors:** József Balogh, Matija Bucić, Haoran Luo and Abhishek Methuku.

The [Lean formalisation of the December note](https://github.com/methuku-git-hub/locally-ramsey-lean/tree/superpolylog)
is in progress. Lean verifies the upper bound and the cubic case. The
stronger lower bound still depends on two sampling arguments.

The [November version](https://github.com/methuku-git-hub/locally-ramsey-lean/tree/c0e129b37ab3fc891b2fb7b7dda9583b2b2530b9) formalizes the earlier lower bound with exponent $7/2-o(1)$ and the upper bound.

[Lean formalisation of the November version (Palomar, registered 25 November 2026)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-26-000030&version=1)

**Abstract of the December note**

Let $m(n)$ be the least $m$ for which there is a graph on $n$ vertices
in which every set of $m$ vertices contains both a clique and an independent
set of order $\lceil\log_2 n\rceil$. We prove that, for all sufficiently
large $n$,

$$
\frac18(\ln\ln n)^{3/2} \le \ln m(n) \le C(\ln\ln n)^2
$$

for an absolute constant $C$. In particular, $m(n)$ grows faster than
every fixed power of $\log n$. This answers negatively a question of
Erdős (1991) about the third power and a question of Alon and Sudakov
(2007) about the hundredth power.

### [Sharp Dirac thresholds for the generalized Oberwolfach problem](https://github.com/methuku-git-hub/generalized-oberwolfach-lean)

**Paper authors:** Dong Yeap Kang, Abhishek Methuku and Pablo Oviedo.

The repository formalizes the paper’s main theorem in Lean.

[Lean formalisation (Palomar; registered 18 November 2026)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-18-000003&version=1)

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

### [Independent sets in hypergraphs with no loose triangle](https://github.com/methuku-git-hub/Independent-sets-in-hypergraphs-with-no-loose-triangle)

**Paper authors:** Ayush Basu, Abhishek Dhawan and Abhishek Methuku.

The repository formalizes the paper’s independent-set theorem in Lean, assuming the stated Li–Postle coloring theorem.

[Lean formalisation (Palomar; registered 27 October 2026)](https://palomar-registry.org/entry?id=PALOMAR-2026-10-27-000016&version=1)

**Paper abstract**

An $r$-uniform loose triangle $C_3$ consists of three edges that intersect pairwise in exactly one vertex and have no vertex common to all three.
For graphs, this is the usual triangle, and the Ramsey number $R(C_3,K_t)$ has order of magnitude $t^2/\log t$ by celebrated results of Ajtai, Komlós, and Szemerédi and of Kim.

Kostochka, Mubayi, and Verstraëte proved that $R(C_3,K_t^{(r)})=O_r(t^{3/2})$ for every fixed $r\ge3$ and showed that this bound is sharp up to a logarithmic factor.
Motivated by the logarithmic saving in the graph case, they conjectured in 2013 that the upper bound could be improved to $o(t^{3/2})$.
This conjecture has since received significant attention and has been reiterated in several papers.
We prove the conjecture by showing that, for every fixed $r\ge3$,

$$
R(C_3,K_t^{(r)}) =O_r\left(\frac{t^{3/2}}{\sqrt{\log\log t}}\right).
$$

### [Nearly linear directed cycles in vertex-transitive digraphs](https://github.com/methuku-git-hub/Nearly-linear-directed-cycles-in-vertex-transitive-digraphs)

**Paper authors:** Bowen Li and Abhishek Methuku.

The repository formalizes the near-linear cycle theorem in Lean; the paper’s construction of examples with a linear gap is outside its scope.

[Lean formalisation (Palomar; registered 27 October 2026)](https://palomar-registry.org/entry?id=PALOMAR-2026-10-27-000007&version=1)

**Paper abstract**

The search for Hamiltonian cycles in vertex-transitive graphs and digraphs is a classical problem at the interface of graph theory and group theory. Trotter and Erdős showed in 1978 that connected vertex-transitive digraphs need not be Hamiltonian. In light of this result, Alspach asked in 1981 whether their longest directed cycles can miss arbitrarily many vertices. Bucić, Hendrey, Mohar, Steiner and Yepremyan recently answered this question by constructing examples in which the longest directed cycle omits $(1-o(1))\log n$ vertices, and conjectured that the number omitted can be linear. We confirm their conjecture by constructing infinitely many connected vertex-transitive digraphs on $n$ vertices whose longest directed cycle omits at least $n/12$ vertices.

We also prove that every connected vertex-transitive digraph on $n$ vertices contains a directed cycle of length $n^{1-o(1)}$. The proof uses a structural theorem of Tessera and Tointon to partition the vertices into equal-sized sets of small undirected diameter. For large parts, we join short directed paths while controlling their intersections. For small parts, we use the group structure of the quotient to construct a long cycle and choose the walks replacing its edges so that the resulting cycle has no repeated vertices.

[Browse all repositories →](https://github.com/methuku-git-hub?tab=repositories)
