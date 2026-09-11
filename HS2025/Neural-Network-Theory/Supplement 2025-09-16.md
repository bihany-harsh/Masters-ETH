---
tags:
  - eth-notes
  - nnt
---
- $\Vert f \Vert_\infty = \sup_{x \in I_n} |f(x)|$
- "*equipping a space*": we are choosing a specific way to measure the **size** or **distance** of functions in that space, and in the space $C(I_n)$ of continuous function in $I_n$, the *supremum norm* is chosen as that measure.
- "*continuous images of compact sets are compact and, therefore, bounded*":
	- A **closed set** is a set that contains all its limit points, or equivalently, a set whose complement is open.
	- A set $A$ in a metric space is **bounded** if there exists some real number $M$ and a point $x_0$ such that for every $x \in A$, the distance $d(x, x_0) < M$.
	- Collection of sets whose union contains the target set is a **set cover**.
	- Cover where every set in the collection is open is an **open cover**.
	- In Euclidean spaces, a subset is **compact** if and only if it is closed and bounded. Alternatively, a set is compact if every open cover of the set has a finite subcover. This means that if we have a collection of open sets whose union contains the entire set, then we can choose a finite number of those open sets that still cover the set.
	- Let $X, Y$ be topological spaces, $K \subset X$ compact and $f: X \rightarrow Y$ continuous. Let $\mathcal U = \{U_\alpha: \alpha \in A\}$ be an open cover for $f(K)$, i.e. $f(K) \subset \bigcup_{\alpha \in A}U_\alpha$ for open sets $U_\alpha \subset Y$. Consider the pre-image $f^{-1}(U_\alpha)$ for each $\alpha$. It is open in $X$. Further $K \subset f^{-1}(f(K)) \subset \bigcup_{\alpha \in A} f^{-1}(U_\alpha)$. So $\{f^{-1}(U_\alpha)\}$ is an open cover of $K$ and since $K$ is compact there exist a finite subcover of the form $\alpha_1, \dots, \alpha_n \in A$ such that $K \subset \bigcup_{i=1}^N f^{-1}(U_{\alpha_i})$. Applying $f$ both sides, gives the desired result.
- "*$M(I_n)$ denotes the space of finite signed Borel measures $\dots$*"
	- A $\sigma$-algebra of ($\Sigma$) is a non-empty collection of subsets of $X$ such that
		1. $X \in \Sigma$
		2. if $A \in \Sigma$, then $X \backslash A \in \Sigma$
		3. if $A_1, A_2,\dots \in \Sigma$, then $\bigcup_{n=1}^\infty A_n \in \Sigma$
	- The **Borel-sigma-algebra** on $\mathbb R$ ($\mathcal B(\mathbb R))$ is the smallest $\sigma$-algebra containing every open set in $\mathbb R$. Any element of $\mathcal B (\mathbb R)$ is called a Borel set. These include, all open sets, all closed sets, any set made by countable unions, intersections, or complements.
	- A **measure** $\mu$ on $(X, \Sigma)$ is a function $\mu:\Sigma \rightarrow [0, \infty]$ such that
		1. $\mu(\emptyset) = 0$
		2. $\mu(\bigcup_{n=1}^\infty A_n) = \sum_{n=1}^\infty \mu(A_n)$ for disjoint Borel sets, which is called the *countable additivity*.
	- A **signed measure** generalizes this by letting $\mu$ take any real value.
- Let $(X,\Vert\cdot\Vert)$ be a normed space over the field $\mathbb R$ (a normed space could be like a vector space with euclidean norm, or the function space with the sup-norm).
	- A mapping $F: X \rightarrow \mathbb R$ is called **linear functional** on ($X, \Vert \cdot \Vert$) if $$F(\alpha x + \beta y) = \alpha F(x) + \beta F(y)$$ $\forall x, y \in X, \alpha, \beta \in \mathbb R$. 
	- For the Banach space which is $\left(C(I_n), \Vert\cdot\Vert_\infty\right)$ some examples of functionals can be:
		- *Point evaluation functionals*: for a fixed $x_0 \in I_n$ define $F_{x_0}(f) \coloneqq f(x_0)$.
		- *Integration functionals*: for a bounded, weight function $g \in L^1(I_n)$ where $L^1(I_n)$ is a function space consisting of integrable functions, precisely: $$L^1(I_n) = \left\{ g:I_n \rightarrow \mathbb R \vert \int_{I_n} \vert g(x)\vert dx < \infty \right\}$$ we have $F_g(f) = \int_{I_n} f(x) g(x) dx$.
		- Linear combinations of functionals
	- An important fact (**Riesz representation theorem**): every continuous linear functional $F$ on $C(I_n)$ (with the sup norm) can be written as $$F(f) = \int_{I_n} f(x) d\mu(x)$$ where $\mu$ is a finite signed Borel measure on $I_n$.
		- point evaluation corresponds to a Dirac measure at $x_0$, $\mu = \delta_{x_0}$.
		- weighted integration corresponds to absolutely continuous measures $d\mu = g(x)dx$.
- The space of linear functionals on $(X, \Vert\cdot\Vert)$ with the norm: 
  
  $$
  \left\vert\Vert F \Vert\right\vert = \sup_{x\in X}\frac{\vert F(x) \vert}{\Vert x \Vert} = \sup_{x \in X, \Vert x\Vert \leq 1}\vert F(x)\vert
  $$

	The second equality holds due the linearity of functionals involved (use the fact that $F(x) = F(\Vert x\Vert \frac{x}{\Vert x\Vert}))$.
- [Corollary 1.2] **Consequence I of Hahn-Banach theorem** (intuitive understanding): if $x_0$​ is NOT in $\overline M$ (i.e., $x_0$​ is strictly separated from $M$), then there MUST exist a bounded linear functional $F$ that separates them. This means the only way for $x_0$​ to _not_ be in $\overline M$ is for there to be a continuous "measuring rod" $F$ that vanishes on $M$ but "lights up" when applied to $x_0$​. If you cannot find such a separator, the point must be a part of (or on the border of) the subspace.
- A subspace $M$ is dense in $X$ means that $\overline M = X$.
