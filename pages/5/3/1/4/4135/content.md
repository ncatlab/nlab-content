
+-- {: .rightHandSide}
+-- {: .toc .clickDown tabindex="0"}
###Context###
#### Riemannian geometry
+--{: .hide}
[[!include Riemannian geometry - contents]]
=--
#### Differential geometry
+--{: .hide}
[[!include synthetic differential geometry - contents]]
=--
=--
=--



\tableofcontents

## Idea

Given an [[orientation|oriented]] finite-dimensional ([[pseudo-Riemannian manifold|pseudo]]-)[[Riemannian manifold]] $(X,g)$ of [[dimension]] $D$, the _Hodge star operator_ is the [[linear map|linear]] [[isomorphism]]

$$
  \star
  \;\colon\;
  \Omega^p(X)
    \overset{\sim}{\longrightarrow}
  \Omega^{D-p}(X)
$$

which "completes" any $p$-[[differential form]] to the [[volume form]] of $(X,g)$, in that the [[wedge product]] $\alpha \wedge \star \alpha$ is the squared norm of $\alpha$ times the volume form (eq:HodgeStarDefiningIdentity).

For example, on [[Euclidean space]] $\mathbb{R}^3$ the Hodge star sends $d x$ to $d y \wedge d z$, and it turns the [[de Rham differential]] into the operations grad, curl and div of traditional vector calculus (Example \ref{OnEuclideanSpace} below).

The Hodge star is the key ingredient of [[Hodge theory]], where it serves to express the [[adjoint operator|adjoint]] of the [[de Rham differential]] and hence the [[Laplace operator]] on differential forms, whose kernel consists of the [[harmonic differential form|harmonic differential forms]]. In [[physics]] it encodes the dependence on the [[metric tensor|metric]] of the [[equations of motion]] of [[higher gauge fields]] such as the [[electromagnetic field]] (see also at _[[constitutive equations]]_ and _[[pre-metric electromagnetism]]_), and its eigenspaces in the middle degree are the home of [[self-dual higher gauge field|self-dual higher gauge fields]] (see [below](#SelfDuality)).


## Definition

Let $(X,g)$ be an [[orientation|oriented]] $D$-[[dimension]]al [[smooth manifold]] $X$ endowed with a ([[pseudo-Riemannian metric|pseudo]]-)[[Riemannian metric]] $g$, and write

$$
  s \;\in\; \{0, 1, \cdots, D\}
$$

for the number of negative eigenvalues of $g$ (so that $s = 0$ for [[Riemannian metric|Riemannian metrics]], while $s = 1$, respectively $s = D-1$, for [[Lorentzian manifold|Lorentzian]] metrics in the "mostly plus", respectively "mostly minus", convention). For $0 \leq p \leq D$, write $\Omega^p(X)$ for the [[vector space]] of $p$-[[differential forms|forms]] on $X$.

### Hodge inner product
 {#HodgeInnerProduct}

The metric $g$ naturally induces a non-degenerate [[symmetric bilinear form]] on $p$-forms

$$
  (-\mid-)
   \;\colon\;
  \Omega^p(X) \otimes \Omega^p(X)
    \longrightarrow
  \Omega^0(X)
$$

given on [[wedge products]] of [[differential 1-forms]] by the [[determinant]] of the matrix of their pairwise inner products under the inverse metric:

\[
  \label{InducedInnerProductOnForms}
  \big(
    \alpha_1 \wedge \cdots \wedge \alpha_p
    \,\big\vert\,
    \beta_1 \wedge \cdots \wedge \beta_p
  \big)
  \;=\;
  det\Big(
    \big(
      g^{-1}(\alpha_i, \beta_j)
    \big)_{i,j = 1}^p
  \Big)
  \,.
\]

In terms of components with respect to a local frame (as [below](#ComponentExpression)) this reads

\[
  \label{InducedInnerProductInComponents}
  (\alpha \mid \beta)
  \;=\;
  \tfrac{1}{p!}
  \,
  \alpha_{i_1 \cdots i_p}
  \beta^{i_1 \cdots i_p}
  \,,
\]

where indices are raised with the inverse metric, $\beta^{i_1 \cdots i_p} \coloneqq g^{i_1 j_1} \cdots g^{i_p j_p} \beta_{j_1 \cdots j_p}$.

For Riemannian $g$ (i.e. for $s = 0$) this is positive definite, hence a fiberwise [[inner product]], while for $s \gt 0$ it is indefinite.

If $X$ is [[compact space|compact]] (or else for [[compact support|compactly supported]] forms) the [[integral]] of this against the [[volume form]] $vol_g$ exists. This is the _Hodge inner product_

$$
  \langle - , - \rangle
  \;\colon\;
  \Omega^p(X)\otimes \Omega^p(X)
  \longrightarrow
  \mathbb{R}
$$

$$
  \langle \alpha, \beta \rangle
  \;\coloneqq\;
  \textstyle{\int_X} (\alpha\mid \beta) \, vol_g
  \,.
$$

### Hodge star operator
 {#HodgeStarOperator}

The **Hodge star operator** is the unique
[[linear function]] (in fact $\Omega^0(X)$-linear, hence given by a [[homomorphism]] of [[vector bundles]])

$$
  {\star}
  \;\colon\;
  \Omega^p (X) \longrightarrow \Omega^{D-p} (X)
$$

satisfying

\[
  \label{HodgeStarDefiningIdentity}
  \alpha \wedge \star\beta
  \;=\;
  (\alpha \mid \beta)\, vol_g
  \,,
  \qquad
  \text{for all}\; \alpha,\beta \in \Omega^p(X)
  \,,
\]

where $vol_g \in \Omega^D(X)$ is the [[volume form]] induced by $g$ and the given [[orientation]].

(This exists and is unique since the [[wedge product]] pairing $\Omega^p(X) \otimes \Omega^{D-p}(X) \to \Omega^D(X)$ is fiberwise non-degenerate, as is $(-\mid-)$.)

Explicitly, if $(e^1, \cdots, e^D)$ is a positively oriented [[orthonormal basis|orthonormal]] frame of [[differential 1-forms]] on some [[open subset]] $U \subset X$, hence such that

$$
  g
  \;=\;
  \eta_{a b}\, e^a \otimes e^b
  \,,
  \qquad
  (\eta_{a b}) \;=\; diag(\pm 1, \cdots, \pm 1)
  \,,
  \qquad
  vol_g\vert_U
  \;=\;
  e^1 \wedge \cdots \wedge e^D
  \,,
$$

then for $a_1 \lt \cdots \lt a_p$ and for $b_1 \lt \cdots \lt b_{D-p}$ the complementary indices, in increasing order, we have

\[
  \label{HodgeStarOnOrthonormalFrame}
  \star\big(
    e^{a_1} \wedge \cdots \wedge e^{a_p}
  \big)
  \;=\;
  \eta^{a_1 a_1} \cdots \eta^{a_p a_p}
  \,
  \epsilon_{a_1 \cdots a_p b_1 \cdots b_{D-p}}
  \;
  e^{b_1} \wedge \cdots \wedge e^{b_{D-p}}
  \qquad
  \text{(no summation)}
  \,,
\]

where $\epsilon$ denotes the [[Levi-Civita symbol]] (see [below](#ComponentExpression)).

In terms of the Hodge operator, the [[Hodge inner product]] reads

$$
  \langle \alpha , \beta\rangle
  \;=\;
  \textstyle{\int_X} \alpha \wedge \star \beta
  \,.
$$

+-- {: .num_remark #DependenceOnOrientation}
###### Remark
**(dependence on the orientation)**

The Hodge star depends on the choice of [[orientation]] of $X$, through the volume form $vol_g$ in (eq:HodgeStarDefiningIdentity): Reversing the orientation replaces $vol_g$ by $-vol_g$ and hence $\star$ by $-\star$. Without any orientation, the Hodge star still exists with values in [[pseudoforms]], see [below](#Generalizations) and Remark \ref{OrientationOfTheFrame}.

=--

+-- {: .num_remark #SignConventions}
###### Remark
**(sign conventions)**

Conventions for the Hodge star differ in the literature, notably in physics: Some authors contract the [[Levi-Civita symbol]] on its last instead of its first indices in (eq:HodgeStarOnOrthonormalFrame) and (eq:ComponentFormulaForHodgeStar), which changes $\star$ on $p$-forms by the sign $(-1)^{p(D-p)}$; and Lorentzian metrics come in a "mostly plus" and a "mostly minus" version, which changes $s$ and hence the signs in Prop. \ref{BasicPropertiesOfHodgeStar}. Here we always use the convention (eq:HodgeStarDefiningIdentity).

=--


### Generalizations
 {#Generalizations}

The [[Riemannian metric|metric]] $g$ is used in two places in the specification of the Hodge operator: in the inner product on forms and in the volume form.  If $X$ is equipped only with a [[volume form]] (not necessarily coming from a metric), then the Hodge operator still takes $p$-forms to $(D-p)$-[[multivector field|vector fields]] (namely by inverting the isomorphism $v \mapsto \iota_v vol$ from $(D-p)$-vector fields to $p$-forms).  If the manifold is not oriented, then the metric only gives a [[volume pseudoform]], but the Hodge operator still takes $p$-forms to $(D-p)$-[[pseudoforms]] (in local frames this is the component formula (eq:ComponentFormulaForHodgeStar) applied in arbitrary frames, see Remark \ref{OrientationOfTheFrame}).  Finally, if $X$ is equipped with only a volume pseudoform (equivalently, a nowhere vanishing smooth density, which, up to sign, is a [[Radon measure]] on $X$ that has a smooth positive density in every chart), then the Hodge operator takes $p$-forms to $(D-p)$-pseudovector fields.  (Of course, in every case, one might apply the operator to pseudoforms or multivector fields to begin with.)


## Properties

### Component expression
 {#ComponentExpression}

Let $(X,g)$ be an [[orientation|oriented]] ([[pseudo-Riemannian manifold|pseudo]]-)[[Riemannian manifold]] of [[dimension]] $D$, and locally, on some [[open subset]] $U \subset X$, let

$$
  e^1, \dots, e^D
  \;\in\;
  \Omega^1(U)
$$

be a frame of [[differential 1-forms]] (a [[vielbein]]) which is _positively oriented_, in that $e^1 \wedge \cdots \wedge e^D$ is a positive multiple of $vol_g\vert_U$. For example if $\{x^i\}$ is a positively oriented [[coordinate chart]] on $U$, then $e^i \coloneqq d x^i$ is such a frame. Write $(E_i)_{i = 1}^D$ for the dual frame of [[vector fields]], $e^i(E_j) = \delta^i_j$, and $\iota_i \coloneqq \iota_{E_i}$ for the operation of [[tensor contraction|contraction]] of [[differential forms]] with these.

With this choice, any [[differential p-form]] $\alpha \in \Omega^p(U)$ has a component expansion

$$
  \alpha
  \;=\;
  \frac{1}{p!}
  \alpha_{i_1 \dots i_p}
  \, e^{i_1} \wedge \cdots \wedge e^{i_p}
$$

for [[smooth function]]-components $\{\alpha_{i_1 \cdots i_p}\}$, skew-symmetric in their indices (where here and in the following we use the [[Einstein summation convention]]), and the volume form is

\[
  \label{VolumeFormInPositivelyOrientedFrame}
  vol_g\vert_U
  \;=\;
  \sqrt{
    \left\vert
      det\big((g_{i j})\big)
    \right\vert
  }
  \;
  e^1 \wedge \cdots \wedge e^D
  \;=\;
  \tfrac{1}{D!}
  \sqrt{
    \left\vert
      det\big((g_{i j})\big)
    \right\vert
  }
  \;
  \epsilon_{i_1 \cdots i_D}
  \,
  e^{i_1} \wedge \cdots \wedge e^{i_D}
  \,.
\]

In terms of these components, the Hodge dual $\star \alpha$ of $\alpha$ is expressed by the following formula:

\[
  \label{ComponentFormulaForHodgeStar}
  \begin{aligned}
    \star \alpha
    & = \;
    \frac{1}{
      p!
     (D-p)!
    }
    \sqrt{
      \left\vert
       det\big((g_{i j})\big)
      \right\vert
    }
    \,
    \alpha_{
      \color{green} j_1 \dots j_p
    }
    g^{
     {\color{green} j_1 }
     {\color{cyan} i_1 }
    }
    \cdots
    g^{
     {\color{green} j_p }
     {\color{cyan} i_p }
    }
    \epsilon_{
      {\color{cyan} i_1 \dots i_p }
      {\color{orange} i_{p+1} \cdots i_D }
    }
    e^{
      \color{orange} i_{p+1}
    }
     \wedge
     \cdots
     \wedge
    e^{
      \color{orange} i_D
    }
    \\
    & =
    \frac{1}{
      p! (D-p)!
    }
    \sqrt{
      \left\vert
       det\big((g_{i j})\big)
      \right\vert
    }
    \,
    \alpha^{ \color{green} i_1 \dots i_p }
    \epsilon_{
      { \color{green} i_1 \dots i_p }
      { \color{orange} i_{p + 1} \cdots i_D }
     }
     e^{
       \color{orange}
       i_{p + 1}
     }
     \wedge
       \cdots
     \wedge
     e^{
       \color{orange}
       i_{D}
     }
  \end{aligned}
\]

Here

* $p!$, $(D-p)!$ are the [[factorials]] of $p$ and $(D-p)$, respectively,

* $\epsilon_{i_1 \cdots i_D} \in \{-1, 0, +1\}$ (the [[Levi-Civita symbol]]) is the [[signature of a permutation|signature]] of the [[permutation]] $(1,2,\dots,D) \mapsto (i_1,i_2,\dots,i_D)$ if the indices are pairwise distinct, and $0$ otherwise,

* $(g_{i j})$ is the [[square matrix]] of components of the [[metric tensor]] in the chosen frame, i.e. such that

  $$
    g \;=\;
    g_{i j} e^i \otimes e^j
    \,,
  $$

  and $(g^{i j})$ is its [[inverse matrix]], used to raise indices: $\alpha^{i_1 \cdots i_p} \coloneqq g^{i_1 j_1} \cdots g^{i_p j_p} \alpha_{j_1 \cdots j_p}$,

* $\left\vert det\big((g_{i j})\big) \right\vert$ is the [[absolute value]] of the [[determinant]] of $(g_{i j})$.

Equivalently, in a form which makes the role of the volume form manifest:

\[
  \label{ComponentFormulaViaContraction}
  \star \alpha
  \;=\;
  \tfrac{1}{p!}
  \,
  \alpha^{ i_1 \cdots i_p }
  \,
  \iota_{i_p} \cdots \iota_{i_1}
  \,
  vol_g
  \,.
\]

(This is how the Hodge star is presented [below](#HodgeStarOperatorOnMinkowskiSpacetime) on [[Minkowski spacetime]].)

+-- {: .num_remark #OrientationOfTheFrame}
###### Remark
**(orientation of the frame)**

Formula (eq:ComponentFormulaViaContraction) holds in any local frame, since it refers to the volume form $vol_g$ itself. But formula (eq:ComponentFormulaForHodgeStar) uses (eq:VolumeFormInPositivelyOrientedFrame) and hence holds as stated only in positively oriented frames: In a negatively oriented frame we have $vol_g\vert_U = - \sqrt{\vert det((g_{i j}))\vert} \, e^1 \wedge \cdots \wedge e^D$, so that the right hand side of (eq:ComponentFormulaForHodgeStar) computes $-\star \alpha$.

For instance, on $\mathbb{R}^2$ with $vol = d x^1 \wedge d x^2$, the orthonormal but negatively oriented frame $e^1 \coloneqq d x^2$, $e^2 \coloneqq d x^1$ would give "$\star d x^2 = d x^1$", while in fact $\star d x^2 = - d x^1$.

Conversely, on a non-orientable manifold, the right hand side of (eq:ComponentFormulaForHodgeStar), formed in arbitrary local frames, changes sign precisely under orientation-reversing changes of frame, and hence defines a [[pseudoform]]: This is the local expression of the pseudoform-valued Hodge operator from [above](#Generalizations).

=--


### Basic properties
 {#BasicProperties}

+-- {: .num_prop #BasicPropertiesOfHodgeStar}
###### Proposition

Let $(X,g)$ be an oriented ([[pseudo-Riemannian manifold|pseudo]]-)[[Riemannian manifold]] of [[dimension]] $D$ whose metric has $s$ negative eigenvalues, and let $\omega,\lambda \in \Omega^p(X)$. Then:

**(double Hodge dual)**

\[
  \label{HodgeSquareOnRiemannian}
  \star(\star\omega)
  \;=\;
  (-1)^{p(D-p) + s}\, \omega
  \;=\;
  \left\{
  \begin{array}{ll}
    (-1)^{p(D-p)} \omega
    & \text{Riemannian:}\; s = 0
    \\
    -(-1)^{p(D-p)} \omega
    & \text{Lorentzian, mostly plus:}\; s = 1
  \end{array}
  \right.
\]

(where $(-1)^{p(D-p)} = (-1)^{p(D+1)}$), so that $\star$ is invertible, with $\star^{-1} = (-1)^{p(D-p)+s} \star$ on $\Omega^{D-p}(X)$.

**(symmetry)**

\[
  \label{SymmetryOfHodgePairing}
  \omega \wedge \star \lambda
  \;=\;
  \lambda \wedge \star \omega
  \;=\;
  (\omega \mid \lambda)\, vol_g
\]

**(isometry up to sign)**

\[
  \label{HodgeStarPreservesHodgeInnerProduct}
  (\star\omega \mid \star\lambda)
  \;=\;
  (-1)^s\, (\omega \mid \lambda)
  \,,
  \qquad
  \text{hence}
  \qquad
  \langle\star\omega , \star\lambda\rangle
  \;=\;
  (-1)^s \langle \omega , \lambda \rangle
\]

**(volume form)**

\[
  \label{HodgeStarOfUnityIsVolume}
  \star 1 \;=\; vol_g
  \,,
  \qquad
  \star vol_g \;=\; (-1)^s
\]

**(conformal weight)** Under a [[conformal transformation|conformal rescaling]] $g \mapsto e^{2 f} g$ of the metric, by any $f \in C^\infty(X)$, the Hodge star on $p$-forms rescales as

\[
  \label{ConformalWeightOfHodgeStar}
  \star
  \;\mapsto\;
  e^{(D - 2p) f}\, \star
  \,.
\]

In particular, on forms of middle degree $p = D/2$ the Hodge star depends only on the [[conformal structure]] of $(X,g)$.

=--

+-- {: .proof}
###### Proof

All statements are pointwise and hence statements of [[linear algebra]]. With a local positively oriented orthonormal frame as in (eq:HodgeStarOnOrthonormalFrame), write $e^I \coloneqq e^{a_1} \wedge \cdots \wedge e^{a_p}$ for $I = (a_1 \lt \cdots \lt a_p)$, $J$ for the complementary increasing multi-index, and $\eta^I \coloneqq \eta^{a_1 a_1} \cdots \eta^{a_p a_p} \in \{\pm 1\}$. Then $\eta^I \eta^J = \prod_a \eta^{a a} = (-1)^s$ and $\epsilon_{J I} = (-1)^{p(D-p)} \epsilon_{I J}$, whence (eq:HodgeStarOnOrthonormalFrame) gives

$$
  \star \star e^I
  \;=\;
  \eta^I \eta^J \epsilon_{I J} \epsilon_{J I}\, e^I
  \;=\;
  (-1)^{p(D-p) + s}\, e^I
  \,.
$$

Similarly $(e^I \mid e^{I'}) = \delta_{I I'} \eta^I$, while $(\star e^I \mid \star e^{I'}) = \delta_{I I'} \eta^J = (-1)^s \delta_{I I'} \eta^I$. The symmetry follows from that of $(-\mid-)$, and $\star 1 = \epsilon_{1 \cdots D}\, e^1 \wedge \cdots \wedge e^D = vol_g$, $\star vol_g = \eta^{1 1} \cdots \eta^{D D} = (-1)^s$. Finally, under $g \mapsto e^{2 f} g$, the pairing (eq:InducedInnerProductOnForms) on $p$-forms rescales by $e^{-2 p f}$ while $vol_g$ rescales by $e^{D f}$.

=--

(e.g. [Frankel 1997 (14.9), (14.5)](#Frankel97); [Padmanabhan 2010 (11.61)](#Padmanabhan10); [Eguchi, Gilkey & Hanson 1980](#EguchiGilkeyHanson80))


### Self-duality in the middle degree
 {#SelfDuality}

In even dimension $D = 2m$, the Hodge star restricts to an endomorphism of the forms of middle degree $m$, where by (eq:HodgeSquareOnRiemannian) it squares to

$$
  \star \star
  \;=\;
  (-1)^{m + s}
  \;\colon\;
  \Omega^m(X) \longrightarrow \Omega^m(X)
  \,.
$$

Moreover, by (eq:ConformalWeightOfHodgeStar) it depends here only on the [[conformal structure]].

* If $m + s$ is even, then $\star$ is an [[involution]] on $\Omega^m(X)$, which hence splits into the $(\pm 1)$-[[eigenspace|eigenspaces]] of _self-dual_ and _anti-self-dual_ forms:

  $$
    \Omega^m(X)
    \;\simeq\;
    \Omega^m_+(X) \oplus \Omega^m_-(X)
    \,.
  $$

  Examples:

  * Riemannian 4-manifolds ($s = 0$, $m = 2$), where (anti-)self-dual 2-forms appear as the field strengths of [[instantons]] in [[Yang-Mills theory]];

  * Lorentzian spacetimes ($s = 1$) of dimension $D = 2, 6, 10$, where real (anti-)self-dual $m$-forms appear as field strengths of [[self-dual higher gauge field|self-dual higher gauge fields]], such as the chiral boson in $D = 2$, the self-dual 3-form field strength on the [[M5-brane]] in $D = 6$, and the self-dual 5-form field strength of [[type IIB supergravity]] in $D = 10$.

* If $m + s$ is odd, then $\star$ is a [[complex structure]] on $\Omega^m(X)$, and (anti-)self-dual forms exist only as complex-valued forms. Examples:

  * Lorentzian 4-dimensional spacetime ($s = 1$, $m = 2$), where this is the setting of [[electric-magnetic duality]] of the [[electromagnetic field]], the complex combinations $F \pm i \star F$ of the [[field strength]] being (anti-)self-dual;

  * oriented Riemannian 2-manifolds ($s = 0$, $m = 1$), where $\star$ on 1-forms is the [[complex structure]] that makes an oriented conformal surface a [[Riemann surface]].


### Co-differential and Laplace operator
 {#CodifferentialAndLaplaceOperator}

The _co-differential_ is the operator $\delta \colon \Omega^p(X) \to \Omega^{p-1}(X)$ given by

\[
  \label{Codifferential}
  \delta
  \;\coloneqq\;
  (-1)^p\, \star^{-1} d \star
  \;=\;
  (-1)^{D(p+1) + 1 + s}\, \star d \star
  \,,
\]

where the second expression follows from (eq:HodgeSquareOnRiemannian).

+-- {: .num_prop #CodifferentialIsAdjoint}
###### Proposition
**(co-differential is adjoint of de Rham differential)**

For $\alpha \in \Omega^{p-1}(X)$ and $\beta \in \Omega^p(X)$, at least one of them with [[compact support]], we have

$$
  \langle d \alpha, \beta \rangle
  \;=\;
  \langle \alpha, \delta \beta \rangle
  \,.
$$

=--

+-- {: .proof}
###### Proof

By the graded [[Leibniz rule]] and (eq:HodgeStarDefiningIdentity), we have

$$
  d(\alpha \wedge \star \beta)
  \;=\;
  d\alpha \wedge \star \beta
  +
  (-1)^{p-1} \alpha \wedge \star \star^{-1} d \star \beta
  \;=\;
  \big(
    (d \alpha \mid \beta)
    -
    (\alpha \mid \delta \beta)
  \big)
  vol_g
  \,,
$$

whose integral vanishes by [[Stokes' theorem]].

=--

In terms of the [[Levi-Civita connection]] $\nabla$, the components of the co-differential are

$$
  (\delta \beta)_{i_2 \cdots i_p}
  \;=\;
  - \nabla^{i} \beta_{i\, i_2 \cdots i_p}
  \,,
$$

so that on [[functions]] the _Laplace-de Rham operator_

\[
  \label{LaplaceDeRhamOperator}
  \Delta
  \;\coloneqq\;
  d \delta + \delta d
  \;\colon\;
  \Omega^p(X) \longrightarrow \Omega^p(X)
\]

is $\Delta f = - \nabla^i \nabla_i f$, hence is the [[Laplace-Beltrami operator]] up to the overall sign convention (here chosen such that $\Delta$ is non-negative in the Riemannian case). On $\mathbb{R}^D$ with a constant diagonal metric of signature $(s, D-s)$, in Cartesian coordinates, $\Delta$ acts on the components of any $p$-form as $-\partial^\mu \partial_\mu$, hence for Lorentzian signature as minus the [[wave operator]] (see Prop. \ref{WaveOperatorOnMinkowskiSpacetime} below). On a [[compact space|compact]] Riemannian manifold the kernel of $\Delta$ consists of the [[harmonic differential form|harmonic differential forms]], which by the [[Hodge theorem]] represent the [[de Rham cohomology]] (see at _[[Hodge theory]]_).


## Examples

### Hodge star operator on Euclidean space
 {#HodgeStarOnEuclideanSpace}

+-- {: .num_example #OnEuclideanSpace}
###### Example
**(Hodge star on Euclidean 3-space and vector calculus)**

On [[Euclidean space]] $\mathbb{R}^3$ with its canonical metric and orientation, $vol = d x \wedge d y \wedge d z$, formula (eq:HodgeStarOnOrthonormalFrame) gives

$$
  \begin{array}{lll}
    \star 1 \;=\; d x \wedge d y \wedge d z
    \,,
    &
    \star (d x \wedge d y \wedge d z) \;=\; 1
    \,,
    \\
    \star d x \;=\; d y \wedge d z
    \,,
    &
    \star d y \;=\; d z \wedge d x
    \,,
    &
    \star d z \;=\; d x \wedge d y
    \,,
    \\
    \star(d y \wedge d z) \;=\; d x
    \,,
    &
    \star(d z \wedge d x) \;=\; d y
    \,,
    &
    \star(d x \wedge d y) \;=\; d z
    \,.
  \end{array}
$$

Identifying [[vector fields]] with [[differential 1-forms]] via the metric, this means for 1-forms $a$, $b$ and $A$ and for functions $f$ that

$$
  \star(a \wedge b) \;=\; a \times b
  \,,
  \qquad
  d f \;=\; \mathrm{grad}\, f
  \,,
  \qquad
  \star d A \;=\; \mathrm{curl}\, A
  \,,
  \qquad
  \star d \star A \;=\; \mathrm{div}\, A
  \,,
$$

where $a \times b$ is the [[cross product]]. Accordingly, the co-differential (eq:Codifferential) on 1-forms is $\delta = - \star d \star = - \mathrm{div}$, and the Laplace operator (eq:LaplaceDeRhamOperator) on functions is $\Delta f = \delta d f = - \mathrm{div}\, \mathrm{grad}\, f = - \left(\partial_x^2 + \partial_y^2 + \partial_z^2\right) f$.

=--

### Hodge star operator on a K&#228;hler manifold
 {#OnAKahlerManifold}

On a [[Hermitian manifold]], hence in particular on a [[Kähler manifold]], $X$ of complex [[dimension]] $dim_{\mathbb{C}}(X) = n$, equipped with its canonical orientation, the complex-linear extension of the Hodge star operator to complex-valued forms acts on the [[Dolbeault complex]] as

$$
  \star \;\colon\; \Omega^{p,q}(X) \longrightarrow \Omega^{n-q,n-p}(X)
$$

(notice the exchange of the role of $p$ and $q$). Correspondingly, the complex-anti-linear operator $\overline{\star}\, \alpha \coloneqq \star\, \overline{\alpha}$ maps

$$
  \overline{\star} \;\colon\; \Omega^{p,q}(X) \longrightarrow \Omega^{n-p,n-q}(X)
  \,,
$$

which is the version that appears in _[[Serre duality]]_. See e.g. [Huybrechts 2005, §1.2](#Huybrechts05), [Biquard & Höring 2008, p. 79](#BiquerdHoering08).



[[!include Hodge star operator on Minkowski spacetime -- section]]



## Related concepts

* [[volume form]], [[pseudoform]]

* [[Hodge theory]], [[harmonic differential form]]

* [[Laplace operator]], [[Laplace-Beltrami operator]]

* [[constitutive equations]], [[pre-metric electromagnetism]]

* [[electric-magnetic duality]]

* [[self-dual higher gauge field]]

* [[Serre duality]]

## References

Original articles:

* {#Hodge41} W. V. D. Hodge: _The Theory and Applications of Harmonic Integrals_, Cambridge University Press (1941; 2nd ed. 1952; reissued 1989)

* {#deRham55} [[Georges de Rham]]: _Variétés différentiables -- formes, courants, formes harmoniques_, Hermann, Paris (1955); English translation: _Differentiable Manifolds -- Forms, Currents, Harmonic Forms_, Grundlehren **266**, Springer (1984) &lbrack;[doi:10.1007/978-3-642-61752-2](https://doi.org/10.1007/978-3-642-61752-2)&rbrack;

  (including the case of [[pseudoforms]], there called "odd forms")

Lecture notes:

* _Hodge theory on Riemannian manifolds_, lecture notes &lbrack;[pdf](http://math.uh.edu/~minru/Riemann08/hodgetheory.pdf)&rbrack;

Textbook accounts in [[differential geometry]] and [[global analysis]]:

* {#Warner83} Frank W. Warner: Ch. 6 of: _Foundations of Differentiable Manifolds and Lie Groups_, Graduate Texts in Mathematics **94**, Springer (1983) &lbrack;[doi:10.1007/978-1-4757-1799-0](https://doi.org/10.1007/978-1-4757-1799-0)&rbrack;

* {#Jost17} [[Jürgen Jost]]: _Riemannian Geometry and Geometric Analysis_, Universitext, Springer (1995, 2017) &lbrack;[doi:10.1007/978-3-319-61860-9](https://doi.org/10.1007/978-3-319-61860-9)&rbrack;

On [[pseudoforms]] (forms with values in the [[orientation]] bundle):

* {#BottTu82} [[Raoul Bott]], [[Loring Tu]]: §7 of: _[[Differential Forms in Algebraic Topology]]_, Graduate Texts in Mathematics **82**, Springer (1982) &lbrack;[doi:10.1007/978-1-4757-3951-0](https://doi.org/10.1007/978-1-4757-3951-0)&rbrack;

* {#Burke85} William L. Burke: _Applied Differential Geometry_, Cambridge University Press (1985) &lbrack;[doi:10.1017/CBO9781139171786](https://doi.org/10.1017/CBO9781139171786)&rbrack;

With an eye towards [[mathematical physics]]:

* {#Frankel97} [[Theodore Frankel]]: §14.1a in: *[[The Geometry of Physics - An Introduction]]*, Cambridge University Press (1997, 2004, 2012) &lbrack;[doi:10.1017/CBO9781139061377](https://doi.org/10.1017/CBO9781139061377)&rbrack;

* {#EguchiGilkeyHanson80} [[Tohru Eguchi]], [[Peter Gilkey]], [[Andrew Hanson]]: _Gravitation, gauge theories and differential geometry_, Physics Reports **66** (1980) 213-393 &lbrack;[doi:10.1016/0370-1573(80)90130-1](https://doi.org/10.1016/0370-1573%2880%2990130-1)&rbrack;

* {#Nakahara03} [[Mikio Nakahara]]: _Geometry, Topology and Physics_, IOP (1990, 2003), CRC Press (2018) &lbrack;[doi:10.1201/9781315275826](https://doi.org/10.1201/9781315275826)&rbrack;

* {#Padmanabhan10} [[Thanu Padmanabhan]], §11.5 in: _Thermodynamical Aspects of Gravity: New insights_, Rep. Prog. Phys. **73** (2010) 046901 &lbrack;[arXiv:0911.5004](http://arxiv.org/abs/0911.5004), [doi:10.1088/0034-4885/73/4/046901](https://doi.org/10.1088/0034-4885/73/4/046901)&rbrack;

On the Hodge star as the [[constitutive equations|constitutive law]] in [[pre-metric electromagnetism]]:

* {#HehlObukhov03} [[Friedrich Hehl]], [[Yuri Obukhov]]: _Foundations of Classical Electrodynamics -- Charge, Flux, and Metric_, Birkhäuser (2003) &lbrack;[doi:10.1007/978-1-4612-0051-2](https://doi.org/10.1007/978-1-4612-0051-2)&rbrack;

A unified perspective in terms of [[Berezin integration]]:

* [[Leonardo Castellani]], [[Roberto Catenacci]], [[Pietro Antonio Grassi]]: _The Hodge Operator Revisited_ &lbrack;[arXiv:1511.05105](https://arxiv.org/abs/1511.05105)&rbrack;

Discussion in [[complex geometry]]:

* {#Huybrechts05} [[Daniel Huybrechts]]: §1.2 of: _Complex Geometry -- An Introduction_, Universitext, Springer (2005) &lbrack;[doi:10.1007/b137952](https://doi.org/10.1007/b137952)&rbrack;

* {#BiquerdHoering08} O. Biquard, A. H&#246;ring, _K&#228;hler geometry and Hodge theory_ (2008) &lbrack;[pdf](http://math.unice.fr/~hoering/hodge/hodge.pdf)&rbrack;

* {#Voisin02} [[Claire Voisin]]: _Hodge Theory and Complex Algebraic Geometry I_, Cambridge University Press (2002) &lbrack;[doi:10.1017/CBO9780511615344](https://doi.org/10.1017/CBO9780511615344)&rbrack;

With an eye towards application in [[supergravity]] and [[string theory]]:

* {#BNS04} [[Igor Bandos]], [[Alexei Nurmagambetov]], [[Dmitri Sorokin]]: Appendix A of: _Various Faces of Type IIA Supergravity_, Nucl. Phys. B **676** (2004) 189-228 &lbrack;[arXiv:hep-th/0307153](https://arxiv.org/abs/hep-th/0307153), [doi:10.1016/j.nuclphysb.2003.10.036](https://doi.org/10.1016/j.nuclphysb.2003.10.036)&rbrack;

Discussion of the [[Hodge star operator]] on [[supermanifolds]] (in terms of [[picture changing operators]] and integral top-forms for [[integration over supermanifolds]]):

* [[Leonardo Castellani]], [[Roberto Catenacci]], [[Pietro Antonio Grassi]]: _Hodge Dualities on Supermanifolds_, Nuclear Physics B **899** (2015) 570-593 &lbrack;[arXiv:1507.01421](https://arxiv.org/abs/1507.01421), [doi:10.1016/j.nuclphysb.2015.08.002](https://doi.org/10.1016/j.nuclphysb.2015.08.002)&rbrack;



[[!redirects Hodge star operators]]

[[!redirects Hodge star-operator]]
[[!redirects Hodge star-operators]]

[[!redirects Hodge-star operator]]
[[!redirects Hodge-star operators]]


[[!redirects Hodge star]]
[[!redirects Hodge stars]]


[[!redirects Hodge inner product]]

[[!redirects Hodge dual]]
[[!redirects Hodge duals]]

[[!redirects Hodge duality]]
[[!redirects Hodge dualities]]

[[!redirects Hodge pairing]]
[[!redirects Hodge pairings]]

[[!redirects co-differential]]
[[!redirects co-differentials]]

