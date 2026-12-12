+-- {: .rightHandSide}
+-- {: .toc .clickDown tabindex="0"}
###Context###
#### String theory
+-- {: .hide}
[[!include string theory - contents]]
=--
#### Duality
+--{: .hide}
[[!include duality - contents]]
=--
=--
=--


#Contents#
* table of contents
{:toc}

## Idea

_Double field theory_ (DFT) is a low-energy theory of gravity for the universal massless sector of closed string theory. It extends [[general relativity]] by treating the spacetime metric $g_{\mu\nu}$, the two-form gauge field $B_{\mu\nu}$ and the [[dilaton]] $\phi$ together as gravitational fields.

In 1993, Warren Siegel used independent left and right frames to describe the metric and the two-form so that $O(d,d)$ duality acts linearly ([Siegel 1993a](#Siegel1993a)). He then extended spacetime duality to superspace using an enlarged coordinate space ([Siegel 1993b](#Siegel1993b)). [Hull and Zwiebach (2009)](#HullZwiebach2009) later derived a cubic action for massless fields on a doubled torus from closed string field theory. In the generalized metric formulation of [Hohm, Hull and Zwiebach (2010)](#HohmHullZwiebach2010b), the spacetime metric and the two-form combine into a single generalized metric on the doubled space, making [[T-duality]] manifest.

Double field theory can also describe [[T-folds]], whose local spacetime descriptions are related by [[T-duality]] transformations.

### Coordinate gauge symmetry

Under the strong section condition, every field takes the same value at doubled coordinates related by

$$
X^A \sim X^A + \sum_i f_i\,\partial^A g_i .
$$

Here $f_i$ and $g_i$ obey the section condition together with the fields, and $\partial^A=\eta^{AB}\partial_B$ uses the invariant $O(D,D)$ metric. Park calls this identification _coordinate gauge symmetry_ ([Park 2013, §2](#Park2013)). Each orbit of these shifts represents one physical spacetime point. On the standard section the shifts vary the dual coordinates $\tilde{x}_\mu$ while keeping $x^\mu$ fixed.

### Semi-covariant differential geometry

[Jeon, Lee and Park (2011)](#JeonLeePark2011) constructed a derivative $\nabla_A$ on the doubled space that preserves the generalized metric, the $O(D,D)$ pairing and the dilaton density. The generalized metric, with one index raised by the pairing, defines two complementary projectors $P$ and $\bar P$ onto its $+1$ and $-1$ eigenspaces, respectively.

The derivative is called _semi-covariant_ because the transformation of $\nabla_C V_D$ under generalized diffeomorphisms contains extra terms involving second derivatives of the gauge parameter. For a generalized covector $V_D$, the mixed projections

$$
P_A{}^C\,\bar P_B{}^D\,\nabla_C V_D \,,\qquad
\bar P_A{}^C\,P_B{}^D\,\nabla_C V_D
$$

remove these terms. Both expressions are fully covariant under generalized diffeomorphisms and transform by the generalized Lie derivative. For a tensor with several lower indices, the same construction projects the derivative index with $P$ and every tensor index with $\bar P$, or vice versa. See [Jeon, Lee and Park (2011), Eqs. (20)–(21)](#JeonLeePark2011).

At second order, [Kawon Lee and Jeong-Hyuck Park (2026)](#LeePark2026) combined semi-covariant derivatives with curvature terms to construct a fully covariant, $O(D,D)$-symmetric d'Alembertian (box operator) acting on generalized tensors of arbitrary rank (their Eq. (20)).

### Non-Riemannian backgrounds

For a fixed physical section, [Morand and Park (2017)](#MorandPark2017) classified the generalized metrics of double field theory by a pair of non-negative integers $(n,\bar n)$ with $n+\bar n\leq D$. Type $(0,0)$ admits the usual parametrization by an invertible spacetime metric and a two-form. For every other type, the block that would be the inverse spacetime metric has a kernel of dimension $n+\bar n$. The full generalized metric is still invertible.

String Newton–Cartan geometry, introduced for nonrelativistic strings by [Andringa et al. (2012)](#AndringaEtAl2012), is an example of type $(1,1)$. The two longitudinal projections of the string embedding obey opposite chirality constraints on the worldsheet. [Gallegos et al. (2021)](#GallegosEtAl2021) give an explicit embedding of this geometry in double field theory.

### Einstein Double Field Equation

At two-derivative order, the _Einstein Double Field Equation_ of [Angus, Cho and Park (2018)](#AngusChoPark2018) is a unified field equation for the universal massless sector of closed string theory. It takes the $\mathrm{O}(D,D)$-covariant form

$$
  G_{AB} = T_{AB} \,.
$$

Here $A,B$ are doubled indices, $G_{AB}$ is the Einstein tensor constructed from the generalized metric and the generalized dilaton, and $T_{AB}$ is the energy-momentum tensor of the matter coupled to these fields. This normalization absorbs the gravitational coupling into $T_{AB}$, as in [Park (2025), §2.8](#Park2025DFT).

The Einstein tensor obeys a differential Bianchi identity off shell. The energy-momentum tensor is conserved on shell, once the matter fields satisfy their Euler–Lagrange equations. Both divergences contract the derivative with the first tensor index.

$$
  \nabla_A G^{A}{}_{B} = 0 \quad \text{(off shell)}, \qquad
  \nabla_A T^{A}{}_{B} = 0 \quad \text{(on shell)} \,.
$$

Here $\nabla_A$ is the semi-covariant derivative on the doubled space. In the divergences $\nabla_A G^{A}{}_{B}$ and $\nabla_A T^{A}{}_{B}$, the non-tensorial terms cancel. Both divergences are therefore fully covariant under generalized diffeomorphisms, even before imposing any equations of motion. The DFT connection preserves the $\mathrm{O}(D,D)$ pairing, the generalized metric and the dilaton density $e^{-2d}$. It is distinct from the Levi-Civita connection of the spacetime metric $g_{\mu\nu}$. In a Riemannian parametrization, the matter conservation law contains both the dilaton gradient and the three-form field strength $H$ in addition to spacetime Levi-Civita derivatives. See [Park (2025), Eqs. (1.6), (2.64)–(2.66), (2.115), (2.144) and (2.150)](#Park2025DFT).

On a physical section with the usual Riemannian parametrization, this tensor equation encodes three sets of equations of motion. After conversion to spacetime indices, the symmetric and antisymmetric parts of the mixed equation give the equations for the spacetime metric $g_{\mu\nu}$ and the two-form gauge field $B_{\mu\nu}$, respectively. The scalar equation follows from varying the generalized dilaton $d$. Together these govern the massless NS–NS fields.

### Type II supersymmetry

[Jeon, Lee, Park and Suh (2013)](#JeonLeeParkSuh2013) constructed a ten-dimensional $\mathcal{N}=2$ supersymmetric double field theory with 32 supercharges. Type IIA and type IIB supergravity arise as two classes of solutions of this single theory.

## Proposal of formalization in para-Hermitian geometry

The most popular proposal of formalization of double field theory is in the context of para-Hermitian geometry.

### Doubled space as para-Hermitian manifold
The use of para-hermitian geometry in Double Field Theory was introduced by Izu Vaisman in ([Vai 12](#Vaisman)), then by David Svoboda ([Svo 18](#Svoboda)).

\begin{defn} An _almost para-complex manifold_ is a [[manifold]] $M$ equipped with a vector bundle endomorphism $F\in\mathrm{End}(T M)$ such that $F^2=1$ and its $\pm 1$ eigenbundles $T^\pm M$ have same rank. \end{defn}

\begin{defn} The _para-complex projectors_ are the canonical projectors onto $T^\pm M$ defined by $P_\pm = \frac{1}{2}(1\pm F)$ \end{defn} 

\begin{defn} A $\pm$_-para-complex manifold_ is an almost para-complex manifold $(M,F)$ such that $T^\pm M$ of $F$ is Frobenius integrable as a distribution. A _para-complex_ manifold is a manifold that is both $+$-para-complex and $-$-para-complex. \end{defn}

\begin{rmk} A doubled manifold $M$ equipped with the $O(d,d)$-structure $\eta$ carries a natural almost para-hermitian structure. On patches $U$ with coordinates $(x^\mu,\tilde{x}_\mu)$ we have the canonical para-complex structure
$$F\frac{\partial}{\partial x^\mu} = \frac{\partial}{\partial x^\mu},\,\, F\frac{\partial}{\partial \tilde{x}_\mu} = - \frac{\partial}{\partial \tilde{x}_\mu}$$
with eigenbundles 

* $T^+U=\big\langle\frac{\partial}{\partial x^\mu}\big\rangle$,

* $T^-U=\big\langle\frac{\partial}{\partial \tilde{x}_\mu}\big\rangle$,

with associated foliations

* $\mathcal{F}_+=\{\tilde{x}_\mu = \mathrm{const}\}$,

* $\mathcal{F}_-=\{x^\mu = \mathrm{const}\}$. 


In analogy with [[complex geometry]], if we define $\Omega^{r,s}(M)$ as the space of sections of $\Lambda^r((T^+M)^\ast)\otimes\Lambda^s((T^-M)^\ast)$, we have the decomposition
$$
    \Omega^k(M)=\bigoplus_{k=r+s}\Omega^{r,s}(M)
$$
Let us call $\pi^{r,s}:\Omega^{r+s}(M)\rightarrow\Omega^{r,s}(M)$ the canonical projector induced by $P_\pm$.

For an integrable para-complex structure, the _para-Dolbeault operators_ are

* $\mathrm{d}^+=\pi^{r+1,s}\circ\mathrm{d} : \Omega^{r,s}(M)\longrightarrow \Omega^{r+1,s}(M)$,

* $\mathrm{d}^-=\pi^{r,s+1}\circ\mathrm{d} : \Omega^{r,s}(M)\longrightarrow \Omega^{r,s+1}(M)$.

with properties:

* $\mathrm{d} = \mathrm{d}^+ + \mathrm{d}^-$,

* $(\mathrm{d}^\pm)^2= 0$,

* $\mathrm{d}^+\mathrm{d}^-+\mathrm{d}^-\mathrm{d}^+ =0$.

We can also define [[Lie derivatives]] on the eigenbundles $T^\pm M$ by 
$$
    \mathcal{L}^\pm_{X_\pm}\xi = (\mathrm{d}^\pm\iota_{X_\pm} + \iota_{X_\pm}\mathrm{d}^\pm)\xi
$$
for any vector $X_\pm\in\Gamma(T^\pm M)$ and $\xi\in\Omega^{r,s}(M)$.
\end{rmk}

\begin{defn} An _almost para-hermitian manifold_ is an almost para-complex manifold $M$ equipped with a compatible metric, i.e. a nondegenerate symmetric tensor $\eta\in\mathrm{Sym}^2(T^\ast M)$ such that $\eta(F\cdot\,,F\cdot\,)=-\eta(\,\cdot\,,\,\cdot\,)$. \end{defn}

\begin{rmk} The contraction with the metric $\eta$ defines two isomorphisms 

$$
  \phi^\pm : T^\pm M \rightarrow (T^\mp M)^\ast
$$

by 

* $\phi^\pm(X_\pm) =  X_\pm^\flat$ and

* $(\phi^\pm)^{-1}(\xi_\pm)=\xi^\sharp$

that map a vector in $T^\pm M$ to a $1$-form in $(T^\mp M)^\ast$ and vice-versa. We used the notation $\flat,\sharp$ for the musical isomorphisms induced by the metric $\eta$ between $T M$ and $T^\ast M$.

This can be used to define a new couple of isomorphisms
$$
    \Phi^\pm : T M \longrightarrow T^\pm M\oplus(T^\pm M)^\ast 
$$
which send a vector $X=X_++X_-$ with $X_\pm\in T^\pm M$ to $X_\pm + X_\mp^\flat$, respectively. \end{rmk}

\begin{defn} A _para-hermitian manifold_ is an almost para-hermitian manifold $(M,\eta,F)$ such that $(M,F)$ is a para-complex manifold. \end{defn}


###Foliated Courant algebroid and spacetime
Given a $+$-para-hermitian manifold $(M,\eta,F)$, consider the triple $\big(T^+ M,[\,\cdot\,,\,\cdot\,]_+,1_{T^+M}\big)$ where 

* the skew-symmetric bracket $[\,\cdot\,,\,\cdot\,]_+:=[\,\cdot\,,\,\cdot\,]|_{T^+ M}$

* the anchor $1_{T^\pm M}:=1_{T M}|_{T^\pm M}$
are the restrictions of Lie bracket and identity of $T M$.

Since $M$ is $+$-para-hermitian we have that $T^+M$ is integrable and therefore it is the tangent bundle $T^+M = T\mathcal{F}_+$ of a foliation $\mathcal{F}_+$. This means that this triple is just the tangent Lie algebroid of the foliation $\mathcal{F}_+$:
$$
    \big(T^+ M,[\,\cdot\,,\,\cdot\,]_+,1_{T^+ M}\big) = \big(T\mathcal{F}_+,[\,\cdot\,,\,\cdot\,]_{T\mathcal{F}_+},1_{T\mathcal{F}_+}\big). 
$$
There is a natural Courant algebroid structure on the bundle $T^+ M\oplus(T^+ M)^\ast$ with the leafwise Dorfman bracket 
$$
    [X+\alpha,Y+\beta]_{+} = [X,Y]_+ + \mathcal{L}_X^+\beta -\mathcal{L}_Y^+\alpha +\mathrm{d}_+(\iota_Y\alpha)
$$
and symmetric pairing
$$
    \langle X+\alpha,Y+\beta\rangle_+ = \iota_X\beta + \iota_Y\alpha.
$$

The inverse isomorphism $(\Phi^+)^{-1}:T^+ M\oplus (T^+ M)^\ast\rightarrow T^+ M\oplus T^- M = T M$ previously defined induces a Courant algebroid isomorphism and hence a Courant algebroid structure on $T M$. This induces a metric $\eta$ on $M$ and the transported Dorfman bracket on $T M$ given by
$$
   [[X_++X_-,Y_++Y_-]]_+ := [X_+,Y_+] + \Big[\mathcal{L}_{X_+}^+ Y_-^\flat -\mathcal{L}_{Y_+}^+ X_-^\flat +\mathrm{d}_+\big(\eta(X_-,Y_+)\big)\Big]^\sharp,
$$
where $X\in T M$ is split in $X_\pm=P_\pm X$. 

\begin{rmk} Since $M$ is assumed $+$-para-hermitian, $T^+ M\oplus (T^+ M)^\ast$ can be written as $T\mathcal{F}_+\oplus T^\ast\mathcal{F}_+$. Therefore we constructed an isomorphism between the Courant algebroid on the whole $T M$ and the generalized tangent bundle $T\mathcal{F}_+\oplus T^\ast\mathcal{F}_+$ of the foliation. In other terms para-hermitian geometry of the doubled manifold $M$ reduces to Generalized Geometry of physical spacetime. \end{rmk}

\begin{rmk} The same argument can be clearly applied to $T^-M$ too. \end{rmk}

###C-bracket
In previous section we assumed that the $+1$-eigenbundle $T^+M$ is integrable. This is equivalent to assuming that there exists a well defined foliation that can be interpreted as the physical spacetime. However it is possible to construct a more general bracket that does not require such an assumption, but only an almost para-complex structure. Therefore it works even when a global physical spacetime foliation is not defined. This is achieved by Vaisman with the definition of _C-bracket_ by using a generalization of the notion of Levi-Civita connection (look ([Vai 2012](#Vaisman))).

On an integrable para-Hermitian manifold, antisymmetrizing the D-bracket gives the C-bracket ([Svoboda, Eq. (27) and the following formula](#Svoboda))

$$
    [[ X+\alpha,Y+\beta ]]_{\mathrm{C}} = [X,Y] + \mathcal{L}_X\beta -\mathcal{L}_Y\alpha + \tfrac12\mathrm{d}\big(\alpha(Y)-\beta(X)\big) +
    [\alpha,\beta]^\ast + \mathcal{L}^\ast_\alpha Y -\mathcal{L}^\ast_\beta X + \tfrac12\mathrm{d}^\ast\big(\beta(X)-\alpha(Y)\big)
$$

where $[\,\cdot\,,\,\cdot\,]$, $\mathcal{L}_X$ and $\mathrm{d}$ are usual Lie bracket, Lie derivative and differential on $T\mathcal{F}_+$. On the other hand $[\,\cdot\,,\,\cdot\,]^\ast$, $\mathcal{L}^\ast_\alpha$ and $\mathrm{d}^\ast$ are Lie bracket, Lie derivative and differential on $T\mathcal{F}_+^\ast$ induced by the former ones. 

### Analogy with geometric quantization

The analogy between [[geometric quantization]] and DFT was firstly noticed by [[David Berman]]. 

Given a symplectic manifold $(M,\omega)$ there exist couples of lagrangian foliations $\mathcal{F}_+,\mathcal{F}_-$ of $M$ defined by
$$
\forall X,Y\in T\mathcal{F}_\pm, \: \omega(X,Y)=0.
$$
For example for a symplectic space $(\mathbb{R}^{2d},\omega=\mathrm{d}x^\mu\wedge\mathrm{d}p_\mu)$ we can have $\mathcal{F}_+ = \{x^\mu = \mathrm{const} \}$ and $\mathcal{F}_-= \{p_\mu = \mathrm{const} \}$. But notice that any symplectic rotation of this choice is a couple of lagrangian foliations that works fine.

Heuristically, in geometrical quantization we make a choice of a couple of lagrangian foliations $\mathcal{F}_\pm$ to "select" a physical spacetime $\mathcal{F}_+$ from the whole symplectic-covariant theory on $M$.

Similarly in DFT, when $M$ is an (integrable) para-hermitian manifold we make a choice of a couple of lagrangian foliations $\mathcal{F}_\pm$ to "select" a physical spacetime $\mathcal{F}_+$ from the whole T-duality-covariant theory on $M$.

## Relation between para-Hermitian geometry and gerbes

Let us start from a [[bundle gerbe]] $\pi:P\rightarrow M$ on a $d$-dimensional [[smooth manifold]] $M$. This is locally isomorphic to $P|_U \cong U\times \mathbf{B}U(1)$, where $\mathbf{B}U(1)$ is the [[circle 2-group]] and $U$ is an open set. If we consider an [[atlas]] $\mathbb{R}^d\rightarrow U$, we immediately have an [[atlas]] $\mathbb{R}^d\times \mathbf{B}U(1)\rightarrow U\times \mathbf{B}U(1)$ which extends the former. In other words the [[bundle gerbe]] is locally modelled on the [[Lie 2-group]] $\mathbb{R}^d\times \mathbf{B}U(1)$.

The [[Lie 2-algebra]] of $\mathbb{R}^d\times \mathbf{B}U(1)$ is 
 $\mathbb{R}^d \oplus \mathbf{b}\mathfrak{u}(1)$. An [[atlas]] for this [[Lie 2-algebra]] will be just an ordinary [[Lie algebra]] $\mathfrak{a}$ and a [[homomorphism]] of [[Lie n-algebras]]

$$ f: \mathfrak{a} \longrightarrow \mathbb{R}^d \oplus \mathbf{b}\mathfrak{u}(1) $$

which is surjective in the lowest degree. What choice of $\mathfrak{a}$ can we make?

To find a working atlas we can consider the dual [[homomorphism]] of [[Chevalley-Eilenberg algebras]], i.e. the injective [[homomorphism]]

$$ f^\ast: \mathrm{CE}(\mathbb{R}^d \oplus \mathbf{b}\mathfrak{u}(1)) \longrightarrow \mathrm{CE}(\mathfrak{a}). $$

The [[dg-algebra]] $\mathrm{CE}(\mathbb{R}^d \oplus \mathbf{b}\mathfrak{u}(1))$ has a degree $2$ generator $b$ which is annihilated by the differential, i.e. $\mathrm{d} b=0$. Therefore its image $\omega := f^\ast b$ in $\mathrm{CE}(\mathfrak{a})$ is an element of degree $2$ which satisfies the equation

$$ \mathrm{d} \omega = 0 .$$

Since $\mathbb{R}^d$ must be a subalgebra of $\mathfrak{a}$ and $\omega$ must be rotation-invariant, we have no other choice than $\mathfrak{a}=\mathbb{R}^d \oplus (\mathbb{R}^d)^\ast $ and

$$ \omega = \mathrm{d}\tilde{x}_\mu \wedge \mathrm{d}x^\mu. $$

where $\mathrm{d}\tilde{x}_\mu$ and $\mathrm{d}x^\mu$ are respectively generators of $\mathrm{CE}((\mathbb{R}^d)^\ast)$ and $\mathrm{CE}(\mathbb{R}^d)$. 

The vector space $\mathbb{R}^d \oplus (\mathbb{R}^d)^\ast$ equipped with $\omega = \mathrm{d}\tilde{x}_\mu \wedge \mathrm{d}x^\mu \in \Omega_{\mathrm{LI}}^2(\mathbb{R}^d \oplus (\mathbb{R}^d)^\ast)$ is nothing but the local space on which para-Hermitian geometry is modelled. On the other side of the [[atlas]] map $f: \mathfrak{a} \longrightarrow \mathbb{R}^d \oplus \mathbf{b}\mathfrak{u}(1)$ we have an [[extended Minkowski spacetime]], on which [[bundle gerbes]] are modelled. 

This relation is introduced in ([Alf20](#Alfonsi20)).


## Relation with non-geometry

Double field theory is supposed to formalize the [[non-geometric backgrounds]] of [[type II string theory]].

### Examples

* [[T-fold]],

* [[Exotic branes]] of [[type II string theory]].

## Related concepts

* [[type II supergravity]]

* [[doubled geometry]], [[generalized geometry]]

* [[non-geometry]]

  * [[T-fold]]

  * [[exotic brane]]

* [[exceptional field theory]], [[exceptional generalized geometry]]

* [[generalized Scherk-Schwarz reduction]], [[gauged supergravity]], [[tensor hierarchy]]


## References

### General

Original articles:

Siegel's early frame and superspace formulations of duality are given in

* {#Siegel1993a} Warren Siegel, _Two-vierbein formalism for string-inspired axionic gravity_, Phys. Rev. D **47** (1993), 5453–5459 ([arXiv:hep-th/9302036](https://arxiv.org/abs/hep-th/9302036), [doi:10.1103/PhysRevD.47.5453](https://doi.org/10.1103/PhysRevD.47.5453)).

* {#Siegel1993b} Warren Siegel, _Superspace duality in low-energy superstrings_, Phys. Rev. D **48** (1993), 2826–2837 ([arXiv:hep-th/9305073](https://arxiv.org/abs/hep-th/9305073), [doi:10.1103/PhysRevD.48.2826](https://doi.org/10.1103/PhysRevD.48.2826)).

The idea of "doubled spacetime geometry" is a variant of the idea of [[T-folds]], due to

* {#Hull06} [[Chris Hull]], _Doubled geometry and T-folds_ JHEP0707:080,2007  ([arXiv:hep-th/0605149](http://arxiv.org/abs/hep-th/0605149))

The terminology "section condition" in double field theory originates with the following article (which is more generally concerned with a kind of [[exceptional field theory]]):

* [[David S. Berman]], [[Malcolm J. Perry]]: *Generalized Geometry and M theory*,  J. High Energ. Phys. **2011** 74 (2011)  &lbrack;[arXiv:1008.1763v4](https://arxiv.org/abs/1008.1763v4), <a href="https://doi.org/10.1007/JHEP06(2011)074">doi:10.1007/JHEP06(2011)074</a>&rbrack;

  > &lbrack;p 3:&rbrack; "One half of the \[doubled\] space is the usual geometry and the other is its T-dual. Of course one also must define a *section* on the doubled space to relate it to a particular duality frame in order to retrieve some kind of conventional spacetime picture."

  > &lbrack;p. 4:&rbrack; "a kind of section condition describing how one takes a section through the extended space that results in our usual spacetime view. \[...\] there are many possible ways of taking a section through the doubled space and these are of course related by T-duality transformations. The absence of a globally defined section is also possible and it is this possibility that gives rise to so called nongeometric backgrounds such as T-folds where local geometric patches are related by transition function given by T-duality transformations. "


The coinage of the term "double field theory" for field theory on such doubled geometry goes back to

* {#HullZwiebach2009} [[Chris Hull]], [[Barton Zwiebach]], _Double Field Theory_, JHEP 0909:099,2009 ([arXiv:0904.4664](http://arxiv.org/abs/0904.4664))

The background-independent action and its generalized metric formulation were developed in

* {#HohmHullZwiebach2010a} [[Olaf Hohm]], [[Chris Hull]], [[Barton Zwiebach]], _Background independent action for double field theory_, JHEP **07** (2010), 016 ([arXiv:1003.5027](https://arxiv.org/abs/1003.5027)).

* {#HohmHullZwiebach2010b} [[Olaf Hohm]], [[Chris Hull]], [[Barton Zwiebach]], _Generalized metric formulation of double field theory_, JHEP **08** (2010), 008 ([arXiv:1006.4823](https://arxiv.org/abs/1006.4823)).

For a differential geometry treating the metric, two-form and dilaton together, see

* {#JeonLeePark2011} Imtak Jeon, Kanghoon Lee, [[Jeong-Hyuck Park]], _Stringy differential geometry, beyond Riemann_, Phys. Rev. D **84** (2011), 044022 ([arXiv:1105.6294](https://arxiv.org/abs/1105.6294)).

* {#LeePark2026} Kawon Lee, [[Jeong-Hyuck Park]], _Universal box operator: $O(D,D)$-symmetry and $\alpha^{\prime}$-corrections_, Phys. Lett. B **872** (2026), 140116 ([arXiv:2506.21143](https://arxiv.org/abs/2506.21143), [doi:10.1016/j.physletb.2025.140116](https://doi.org/10.1016/j.physletb.2025.140116)).

On coordinate gauge symmetry and finite coordinate transformations, see

* {#Park2013} [[Jeong-Hyuck Park]], _Comments on double field theory and diffeomorphisms_, JHEP **06** (2013), 098 ([arXiv:1304.5946](https://arxiv.org/abs/1304.5946), [doi:10.1007/JHEP06(2013)098](https://doi.org/10.1007/JHEP06%282013%29098)).

For the supersymmetric theory unifying type IIA and type IIB supergravity, see

* {#JeonLeeParkSuh2013} Imtak Jeon, Kanghoon Lee, [[Jeong-Hyuck Park]], Yoonji Suh, _Stringy unification of type IIA and IIB supergravities under $N=2$ $D=10$ supersymmetric double field theory_, Phys. Lett. B **723** (2013), 245–250 ([arXiv:1210.5078](https://arxiv.org/abs/1210.5078), [doi:10.1016/j.physletb.2013.05.016](https://doi.org/10.1016/j.physletb.2013.05.016)).

On the classification of non-Riemannian backgrounds and the string Newton–Cartan example, see

* {#MorandPark2017} Kevin Morand, [[Jeong-Hyuck Park]], _Classification of non-Riemannian doubled-yet-gauged spacetime_, Eur. Phys. J. C **77** (2017), 685 ([arXiv:1707.03713](https://arxiv.org/abs/1707.03713), [doi:10.1140/epjc/s10052-017-5257-z](https://doi.org/10.1140/epjc/s10052-017-5257-z)).

* {#AndringaEtAl2012} Roel Andringa, Eric Bergshoeff, Joaquim Gomis, Mees de Roo, _‘Stringy’ Newton–Cartan gravity_, Class. Quantum Grav. **29** (2012), 235020 ([arXiv:1206.5176](https://arxiv.org/abs/1206.5176), [doi:10.1088/0264-9381/29/23/235020](https://doi.org/10.1088/0264-9381/29/23/235020)).

* {#GallegosEtAl2021} A. D. Gallegos, U. Gürsoy, S. Verma, N. Zinnato, _Non-Riemannian gravity actions from double field theory_, JHEP **06** (2021), 173 ([arXiv:2012.07765](https://arxiv.org/abs/2012.07765), [doi:10.1007/JHEP06(2021)173](https://doi.org/10.1007/JHEP06%282021%29173)).

The field equation with matter sources is derived in

* {#AngusChoPark2018} Stephen Angus, Kyoungho Cho, [[Jeong-Hyuck Park]], _Einstein double field equations_, Eur. Phys. J. C **78** (2018), 500 ([arXiv:1804.00964](https://arxiv.org/abs/1804.00964), [doi:10.1140/epjc/s10052-018-5982-y](https://doi.org/10.1140/epjc/s10052-018-5982-y)).

Review:

* Gerardo Aldazabal, Diego Marques, Carmen Nunez: *Double Field Theory: A Pedagogical Review*, Class. Quant. Grav. **30** (2013) 163001 &lbrack;[arXiv:1305.1907](https://arxiv.org/abs/1305.1907), [doi:10.1088/0264-9381/30/16/163001](https://doi.org/10.1088/0264-9381/30/16/163001)&rbrack;

* [[Olaf Hohm]], [[Dieter Lüst]], [[Barton Zwiebach]]: *The Spacetime of Double Field Theory: Review, Remarks, and Outlook*, **61** 10 (2013) 926-966 &lbrack;[arXiv:1309.2977](https://arxiv.org/abs/1309.2977), [doi:10.1002/prop.201300024](https://doi.org/10.1002/prop.201300024)&rbrack;

* {#Park2025DFT} [[Jeong-Hyuck Park]], _Gravitational core of double field theory: lecture notes_, Eur. Phys. J. C **85** (2025), 1104 ([arXiv:2505.10163](https://arxiv.org/abs/2505.10163), [doi:10.1140/epjc/s10052-025-14813-7](https://doi.org/10.1140/epjc/s10052-025-14813-7)).

See also:

* [[Falk Hassler]], [[David Osten]], [[Yuho Sakatani]]: *Duality covariant curvatures for the heterotic string* &lbrack;[arXiv:2412.17893](https://arxiv.org/abs/2412.17893)&rbrack;



### Formalization in para-Hermitian geometry

Discussion about para-Hermitian formalism started in

* {#Vaisman} Izu Vaisman, _On the geometry of double field theory_ Journal of Mathematical Physics 53, 033509 (2012)  ([arXiv:1203.0836](https://arxiv.org/abs/1203.0836v1))

Para-Hermitian formalism further developed and generalized in

* {#Svoboda} David Svoboda, _Algebroid structures on para-Hermitian manifolds_ Journal of Mathematical Physics 59, 122302 (2018)  ([arxiv:1802.08180](https://arxiv.org/abs/1802.08180))

### Formalization in higher geometry
  {#ReferencesFormalizationInHigherGeometry}

Discussion of [[double field theory]] using [[higher differential geometry]]:

Discussion in the context of [[L-infinity algebra]] includes

* [[Andreas Deser]], [[Jim Stasheff]], _Even symplectic supermanifolds and double field theory_, Communications in Mathematical Physics November 2015, Volume 339, Issue 3, pp 1003-1020 ([arXiv:1406.3601](http://arxiv.org/abs/1406.3601))

Discussion of an extended version of Riemannian geometry suitable for the description of double field theory

* [[Andreas Deser]], [[Christian Saemann]], _Extended Riemannian Geometry I: Local Double Field Theory_, ([arXiv:1611.02772](https://arxiv.org/abs/1611.02772))

Comprehensive discussion in [[higher differential geometry]]:
{#ReferencesInHigherDifferentialGeometry}

* {#Alfonsi19} [[Luigi Alfonsi]], _Global Double Field Theory is Higher Kaluza-Klein Theory_, Fortsch. d. Phys. 2020 &lbrack;[arXiv:1912.07089](https://arxiv.org/abs/1912.07089), [doi:10.1002/prop.202000010](https://doi.org/10.1002/prop.202000010)&rbrack;
  > (relating [[Kaluza-Klein compactification]] on [[principal ∞-bundles]] to [[double field theory]], [[T-folds]], [[non-abelian T-duality]], [[type II geometry]], [[exceptional geometry]], ...)

* {#Alfonsi20} [[Luigi Alfonsi]]: *The puzzle of global Double Field Theory: open problems and the case for a Higher Kaluza-Klein perspective*, Fortschr. Phys. **69** 7 (2021) &lbrack;[arXiv:2007.04969](https://arxiv.org/abs/2007.04969), [doi:10.1002/prop.202000102](https://doi.org/10.1002/prop.202000102)&rbrack;

* [[Luigi Alfonsi]], _Towards an extended/higher correspondence -- Generalised geometry, bundle gerbes and global Double Field Theory_, Complex Manifolds **8** special issue "Generalized Geometry" (2021) 302-328 &lbrack;[arXiv:2102.10970](https://arxiv.org/abs/2102.10970), [doi:10.1515/coma-2020-0121](https://doi.org/10.1515/coma-2020-0121)&rbrack;




