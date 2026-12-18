
### Hodge star operator on Minkowski spacetime
 {#HodgeStarOperatorOnMinkowskiSpacetime}

We spell out component expressions for the [[Hodge star operator]] on $D = d+1$-dimensional [[Minkowski spacetime]].


#### Conventions

We use [[Einstein summation convention]] throughout. With this convention, a generic [[differential p-form]] reads

$$
  \alpha
  \;=\;
  \tfrac{1}{p!}
  \alpha_{ \color{green} \mu_1 \cdots \mu_p }
  d x^{ \color{green} \mu_1}
  \wedge
  \cdots
  \wedge
  d x^{\color{green} \mu_p}
  \,,
$$

with components $\alpha_{\mu_1 \cdots \mu_p}$ skew-symmetric in their indices.
Here $p! \coloneqq 1 \cdot 2 \cdot 3 \cdots p \,\in \mathbb{N} \subset \mathbb{R}$ denotes the [[factorial]] of $p \in \mathbb{N}$.

We take the [[Minkowski metric]] to be the $D \times D$ [[diagonal matrix]] of the form

$$
  \eta
  \;=\;
  (\eta_{\mu \nu})
  \;=\;
  (\eta^{\mu \nu})
  \;\coloneqq\;
  diag(-1,+1, +1 , \cdots , +1)
$$

and use it to raise and lower indices, e.g. $\alpha^{\mu_1 \cdots \mu_p} \coloneqq \eta^{\mu_1 \nu_1} \cdots \eta^{\mu_p \nu_p} \alpha_{\nu_1 \cdots \nu_p}$.

We normalize the [[Levi-Civita symbol]] as

\[
  \label{LCSymbolDown}
  \epsilon_{0 1 2 \cdots d}
  \;\coloneqq\;
  + 1
\]

which, with indices raised by $\eta$, means that

\[
  \label{LCSymbolUp}
  \epsilon^{0 1 2 \cdots d}
  \;=\;
  - 1
  \,.
\]

We normalize the sign of the [[volume form]] as

\[
  \label{VolumeForm}
  \begin{aligned}
  dvol
  & \coloneqq\;
  d x^0 \wedge d x^1 \wedge \cdots \wedge d x^d
  \\
  & =
  \tfrac{1}{D!}
  \epsilon_{
    \color{green}
    \mu_1 \cdots \mu_D
  }
  d x^{\color{green}\mu_1}
   \wedge
   \cdots
   \wedge
  d x^{\color{green}\mu_D}
  \,,
  \end{aligned}
\]

hence such that the coordinate chart $(x^\mu)$ is positively oriented. Equivalently:

\[
  \label{TopWedgeViaLeviCivita}
  d x^{\mu_1} \wedge \cdots \wedge d x^{\mu_D}
  \;=\;
  \epsilon_{\mu_1 \cdots \mu_D}
  \, dvol
  \;=\;
  {\color{magenta} -}
  \epsilon^{\mu_1 \cdots \mu_D}
  \, dvol
  \,,
\]

where the minus sign in the second step comes from (eq:LCSymbolUp).

We write

\[
  \label{GeneralizedKroneckerDelta}
  \delta^{ \mu_1 \cdots \mu_p }_{ \nu_1 \cdots \nu_p }
  \;\coloneqq\;
  \left\{
  \array{
    sgn(\sigma)
     &\vert&
    \text{the}\; \mu_i \;\text{are pairwise distinct and}\;
    \underset{ \sigma \in Sym(p) }{\exists}
    \left(
      \underset{1 \leq i \leq p}{\forall}
      \left(
        \nu_{\sigma(i)} = \mu_i
      \right)
    \right)
    \\
    0 &\vert& \text{otherwise}
  }
  \right.
\]

for the generalized [[Kronecker delta]], whose value is the [[signature of a permutation|signature]] of the [[permutation]] that takes the upper indices to the lower indices, if these are pairwise distinct and such a permutation exists, and [[zero]] otherwise. Contracting it with skew-symmetric components produces a factorial:

\[
  \label{ContractionWithGeneralizedKroneckerDelta}
  \delta^{ \mu_1 \cdots \mu_p }_{ \nu_1 \cdots \nu_p }
  \,
  \alpha_{\mu_1 \cdots \mu_p}
  \;=\;
  p!
  \,
  \alpha_{\nu_1 \cdots \nu_p}
  \,.
\]

The generalized Kronecker delta appears whenever the [[Levi-Civita symbol]] is contracted with itself:

\[
  \label{ContractionofLeviCivitaSymbols}
  \epsilon_{
     { \color{green} \mu_1 \cdots \mu_p }
     {\color{blue} \mu_{p+1} \cdots \mu_{D} }
  }
  \epsilon^{
    { \color{orange} \nu_1 \cdots \nu_p }
    { \color{blue} \mu_{p+1} \cdots \mu_D }
  }
  \;=\;
  { \color{magenta} - }
  (D-p)!
  \;
  \delta_{
    \color{green} \mu_1 \cdots \mu_p
  }^{
    \color{orange} \nu_1 \cdots \nu_p
  }
\]

To note the minus sign in (eq:ContractionofLeviCivitaSymbols), which comes, via (eq:LCSymbolUp), from the [[Minkowski spacetime|Minkowski]] [[signature of a quadratic form|signature]]. (For a metric with $s$ negative eigenvalues the sign is $(-1)^s$.) Notice also that (eq:ContractionofLeviCivitaSymbols) requires the contracted indices to sit in the same (here: the last) positions on both symbols; moving them there costs the corresponding permutation signs.



#### Definition

We write $\iota_\mu$ for the operator of [[tensor contraction|contraction]] of [[differential forms]] with the [[vector field]] $\partial_\mu \coloneqq \partial/\partial x^\mu$, hence the [[linear operator]] on [[differential forms]] (a graded derivation of degree $-1$) with [[anticommutator]]

$$
  \big\{
    \iota_\mu, d x^\nu \wedge
  \big\}
  \;=\;
  \delta_\mu^\nu
  \,.
$$


With the [[volume form]] as in (eq:VolumeForm) it follows that
(to note the reversion of the index ordering in the contraction operators $\iota$, and the factorial normalization):

\[
  \label{ContractionIntoVolumeForm}
  \alpha^{
    \color{green}
    \mu_1 \cdots \mu_p
  }
  \,
  \iota_{\color{green} \mu_p}
     \cdots
   \iota_{ \color{green} \mu_1}
  dvol
  \;=\;
  \tfrac{1}{ \color{orange} (D-p)! }
  \,
  \alpha^{
    \color{green}
    \mu_1 \cdots \mu_p
  }
  \,
  \epsilon_{
    { \color{green} \mu_1 \cdots \mu_p }
    { \color{orange} \nu_1 \cdots \nu_{(D-p)}  }
  }
  d x^{\color{orange} \nu_1}
    \wedge
    \cdots
    \wedge
  d x^{\color{orange} \nu_{(D-p)}}
  \,.
\]

(For instance, for $D = 3$ and $p = 1$: $\iota_0\, dvol = d x^1 \wedge d x^2 = \tfrac{1}{2} \epsilon_{0 \nu_1 \nu_2}\, d x^{\nu_1} \wedge d x^{\nu_2}$.)



+-- {: .num_defn}
###### Definition

For a [[differential p-form]]

$$
  \alpha
  \;\coloneqq\;
  \tfrac{1}{ \color{green} p! }
  \alpha_{ \color{green} \mu_1 \cdots \mu_p}
  d x^{ \color{green} \mu_1 }
    \wedge \cdots \wedge
  d x^{ \color{green} \mu_p }
$$

its [[Hodge dual]] is:

\[
  \label{HodgeStar}
  \begin{aligned}
  \star
  \alpha
  & \coloneqq
  \tfrac{1}{
    { \color{green} p! }
  }
  \,
  \alpha^{ \color{green} \mu_1 \cdots \mu_p }
  \iota_{ \color{green} \mu_p }
  \cdots
  \iota_{ \color{green} \mu_1 }
  \,
  dvol
  \\
  & =
  \tfrac{1}{
    { \color{green} p! }
    { \color{orange} (D-p)! }
  }
  \,
  \alpha^{ \color{green} \mu_1 \cdots \mu_p }
  \epsilon_{
     { \color{green} \mu_1 \cdots \mu_p }
     { \color{orange} \mu_{p+1} \cdots \mu_D }
  }
  \,
  d x^{ \color{orange} \mu_{p+1} }
  \wedge
  \cdots
  \wedge
  d x^{ \color{orange} \mu_D }
  \,,
  \end{aligned}
\]

where in the second line we used (eq:ContractionIntoVolumeForm).

=--

This is the special case of the general component formula for the Hodge star (see [[Hodge star operator#ComponentExpression]]) in the positively oriented chart $(x^\mu)$, where $\vert det(\eta_{\mu \nu}) \vert = 1$. In particular, it satisfies the defining identity of the Hodge star, $\alpha \wedge \star \beta = (\alpha \mid \beta)\, dvol$ (see Prop. \ref{HodgePairing} below).

For example:

$$
  \star d x^0
  \;=\;
  - d x^1 \wedge \cdots \wedge d x^d
  \,,
  \qquad
  \star d x^1
  \;=\;
  - d x^0 \wedge d x^2 \wedge \cdots \wedge d x^d
  \,.
$$

#### Properties

+-- {: .num_prop #HodgePairing}
###### Proposition
**(Hodge pairing)**

For a [[differential p-form]]
$
  \alpha
  \;\coloneqq\;
  \tfrac{1}{p!}
  \alpha_{\mu_1 \cdots \mu_p}
  d x^{\mu_1}
    \wedge \cdots \wedge
  d x^{\mu_p}
$
on $D$-dimensional [[Minkowski spacetime]]
its [[wedge product]] with its [[Hodge dual]] (eq:HodgeStar) is


\[
  \label{AlphaWedgeStarAlpha}
  \alpha \wedge \star \alpha
  \;=\;
    \tfrac{ 1 }{
      { p! }
    }
  \alpha_{ \mu_1 \cdots \mu_p }
  \alpha^{ \mu_1 \cdots \mu_p }
  \,
  dvol
  \,,
\]

and more generally, by polarization, $\alpha \wedge \star \beta = \tfrac{1}{p!} \alpha_{\mu_1 \cdots \mu_p} \beta^{\mu_1 \cdots \mu_p} \, dvol$ for any pair of $p$-forms.

=--

+-- {: .proof}
###### Proof

We compute as follows:

$$
  \begin{aligned}
    \alpha \wedge \star \alpha
    & =
    \tfrac{1}{
      { \color{green}  p! }
      { \color{orange} p! }
      { \color{blue} (D-p)! }
    }
    \alpha_{ \color{green} \mu_1 \cdots \mu_p }
    d x^{ \color{green} \mu_1 }
    \wedge \cdots \wedge
    d x^{ \color{green} \mu_p }
    \wedge
    \alpha^{ \color{orange} \nu_1 \cdots \nu_p }
    \epsilon_{
      { \color{orange} \nu_1 \cdots \nu_p }
      { \color{blue} \nu_{p+1} \cdots \nu_D  }
    }
    d x^{ \color{blue} \nu_{p+1} }
    \wedge
    \cdots
    \wedge
    d x^{ \color{blue} \nu_{D} }
    \\
    & =
    \tfrac{1}{
      { \color{green}  p! }
      { \color{orange} p! }
      { \color{blue} (D-p)! }
    }
    \alpha_{ \color{green} \mu_1 \cdots \mu_p }
    \alpha^{ \color{orange} \nu_1 \cdots \nu_p }
    \epsilon_{
      { \color{orange} \nu_1 \cdots \nu_p }
      { \color{blue} \nu_{p+1} \cdots \nu_D  }
    }
    d x^{ \color{green} \mu_1 }
    \wedge \cdots \wedge
    d x^{ \color{green} \mu_p }
    \wedge
    d x^{ \color{blue} \nu_{p+1} }
    \wedge
    \cdots
    \wedge
    d x^{ \color{blue} \nu_{D} }
    \\
    & =
    \tfrac{ \color{magenta} -1 }{
      { \color{green}  p! }
      { \color{orange} p! }
      { \color{blue} (D-p)! }
    }
    \alpha_{ \color{green} \mu_1 \cdots \mu_p }
    \alpha^{ \color{orange} \nu_1 \cdots \nu_p }
    \epsilon_{
      { \color{orange} \nu_1 \cdots \nu_p }
      { \color{blue} \nu_{p+1} \cdots \nu_D  }
    }
    \epsilon^{
      { \color{green} \mu_1 \cdots \mu_p }
      { \color{blue} \nu_{p+1} \cdots \nu_{D} }
    }
    \,
    dvol
    \\
    & =
    \tfrac{ 1 }{
      { \color{green}  p! }
      { \color{orange} p! }
    }
    \alpha_{ \color{green} \mu_1 \cdots \mu_p }
    \alpha^{ \color{orange} \nu_1 \cdots \nu_p }
    \delta^{ \color{green} \mu_1 \cdots \mu_p }_{ \color{orange} \nu_1 \cdots \nu_p }
    \,
    dvol
    \\
    & =
    \tfrac{ 1 }{
      { \color{green}  p! }
    }
    \alpha_{ \color{green} \mu_1 \cdots \mu_p }
    \alpha^{ \color{green} \mu_1 \cdots \mu_p }
    \,
    dvol
    \,.
  \end{aligned}
$$

Here the third step uses (eq:TopWedgeViaLeviCivita), the fourth step uses (eq:ContractionofLeviCivitaSymbols) and the last step uses (eq:ContractionWithGeneralizedKroneckerDelta). The two minus signs from the [[Minkowski spacetime|Minkowski]] [[signature of a quadratic form|signature]], in (eq:TopWedgeViaLeviCivita) and in (eq:ContractionofLeviCivitaSymbols), cancel each other, as they must for consistency with the general definition of the Hodge star (see [[Hodge star operator#HodgeStarOperator]]): The Minkowski signature enters (eq:AlphaWedgeStarAlpha) only through the raising of indices in $\alpha^{\mu_1 \cdots \mu_p}$.

=--

+-- {: .num_example #MaxwellLagrangian}
###### Example
**(Maxwell Lagrangian)**

For $\alpha = d x^0$ we have $\alpha_\mu \alpha^\mu = \eta^{0 0} = -1$, and indeed $d x^0 \wedge \star d x^0 = - dvol$, while $d x^i \wedge \star d x^i = + dvol$ for $i \in \{1, \cdots, d\}$ (no summation).

For the [[field strength]] [[differential 2-form|2-form]] $F = \tfrac{1}{2} F_{\mu \nu} d x^\mu \wedge d x^\nu$ of the [[electromagnetic field]], Prop. \ref{HodgePairing} gives $F \wedge \star F = \tfrac{1}{2} F_{\mu \nu} F^{\mu \nu}\, dvol$, so that the [[Lagrangian density]] of [[Maxwell theory]] in the present conventions is (with the last expression for $D = 4$)

$$
  - \tfrac{1}{2} F \wedge \star F
  \;=\;
  - \tfrac{1}{4} F_{\mu \nu} F^{\mu \nu}\, dvol
  \;=\;
  \tfrac{1}{2}\big( \vert \vec E \vert^2 - \vert \vec B \vert^2 \big)\, dvol
  \,.
$$

=--

+-- {: .num_prop #HodgeStarFollowedByHodgeStar}
###### Proposition
**(double Hodge dual)**

For a [[differential p-form]]
$
  \alpha
  \;=\;
  \tfrac{1}{p!}
  \alpha_{\mu_1 \cdots \mu_p}
  d x^{\mu_1} \wedge \cdots \wedge d x^{\mu_p}
$
on $D$-dimensional [[Minkowski spacetime]], its double [[Hodge dual]] (eq:HodgeStar) is

\[
  \label{DoubleHodgeDual}
  \star \star \alpha
  \;=\;
  {\color{magenta} -}
  (-1)^{ p (D - p) }
  \,
  \alpha
  \,.
\]

=--

+-- {: .proof}
###### Proof

We compute as follows:

$$
  \begin{aligned}
    &
    \star \star
    \tfrac{1}{ \color{green} p! }
    \alpha_{ \color{green} \mu_1 \cdots \mu_p}
    d x^{ \color{green} \mu_1 }
      \wedge
      \cdots
      \wedge
    d x^{ \color{green} \mu_p }
    \\
    & =
    \star
    \tfrac{1}{
      { \color{green} p! }
    }
    \alpha^{ \color{green} \mu_1 \cdots \mu_p}
    \iota_{ \color{green} \mu_p} \cdots \iota_{ \color{green} \mu_1}
    dvol
    \\
    & =
    \star
    \tfrac{1}{
      { \color{green} p! }
      { \color{orange} (D-p)! }
    }
    \alpha^{ \color{green} \mu_1 \cdots \mu_p }
    \epsilon_{
       { \color{green} \mu_1 \cdots \mu_p }
       { \color{orange} \mu_{p+1} \cdots \mu_D }
    }
    d x^{\color{orange} \mu_{p+1}} \wedge \cdots \wedge d x^{ \color{orange} \mu_D}
    \\
    & =
    \tfrac{1}{
      { \color{green} p! }
      { \color{orange} (D-p)! }
      { \color{blue} p! }
    }
    \alpha_{ \color{green} \mu_1 \cdots \mu_p }
    \epsilon^{
       { \color{green} \mu_1 \cdots \mu_p }
       { \color{orange} \mu_{p+1} \cdots \mu_D }
    }
    \epsilon_{
      { \color{orange} \mu_{p+1} \cdots \mu_D }
      { \color{blue} \nu_1 \cdots \nu_p  }
    }
    \,
    d x^{ \color{blue} \nu_1}
      \wedge
        \cdots
      \wedge
    d x^{ \color{blue} \nu_p }
    \\
    & =
    \tfrac{
     (-1)^{ {\color{green} p} { \color{orange}  (D-p) } }
    }{
      { \color{green} p! }
      { \color{orange} (D-p)! }
      { \color{blue} p! }
    }
    \alpha_{ \color{green} \mu_1 \cdots \mu_p }
    \epsilon^{
       { \color{green} \mu_1 \cdots \mu_p }
       { \color{orange} \mu_{p+1} \cdots \mu_D }
    }
    \epsilon_{
      { \color{blue} \nu_1 \cdots \nu_p  }
      { \color{orange} \mu_{p+1} \cdots \mu_D }
    }
    \,
    d x^{ \color{blue} \nu_1}
      \wedge
        \cdots
      \wedge
    d x^{ \color{blue} \nu_p }
    \\
    & =
    {\color{magenta} -}
    \tfrac{
      (-1)^{ {\color{green}p} {\color{orange} (D-p) } }
    }{
      { \color{green} p! }
      { \color{blue} p! }
    }
    \alpha_{ \color{green} \mu_1 \cdots \mu_p }
    \delta^{
       { \color{green} \mu_1 \cdots \mu_p }
    }_{
      { \color{blue} \nu_1 \cdots \nu_p  }
    }
    \,
    d x^{ \color{blue} \nu_1}
      \wedge
        \cdots
      \wedge
    d x^{ \color{blue} \nu_p }
    \\
    & =
    {\color{magenta} -}
    (-1)^{ {\color{green}p} {\color{orange} (D-p) } }
    \,
    \alpha
    \,.
  \end{aligned}
$$

Here the first two steps are (eq:HodgeStar), the third step applies (eq:HodgeStar) to the $(D-p)$-form with components $\tfrac{1}{p!} \alpha^{\mu_1 \cdots \mu_p} \epsilon_{\mu_1 \cdots \mu_p \mu_{p+1} \cdots \mu_D}$, the fourth step moves the $D-p$ contracted indices past the $p$ others, and the sign in the last lines arises from the [[Minkowski spacetime|Minkowski]] [[signature of a quadratic form|signature]] via (eq:ContractionofLeviCivitaSymbols).

=--

+-- {: .num_prop #WaveOperatorOnMinkowskiSpacetime}
###### Proposition
**([[Laplace operator]]/[[wave operator]])**

Let
$
  \alpha
  =
  \tfrac{1}{p!}
  \alpha_{\mu_1 \cdots \mu_p}
  d x^{\mu_1}
    \wedge
    \cdots
    \wedge
  d x^{\mu_p}
$
be a [[differential p-form]], for $p \lt D$,
on $D$-dimensional [[Minkowski spacetime]]
such that

$$
  \partial^\nu \alpha_{\nu \mu_1 \cdots \mu_{p-1}}
  \;=\;
  0
$$

(i.e. [[Lorenz gauge]], equivalently: $\alpha$ is co-closed).

Then

\[
  \label{StarDStarDInLorenzGauge}
  \star d \star d \alpha
  \;=\;
  { \color{magenta} - }
  (-1)^{p D}
  \,
  \partial^\nu \partial_\nu \alpha
  \,,
\]

where on the right $\partial^\nu \partial_\nu = - \partial_0^2 + \partial_1^2 + \cdots + \partial_d^2$ is the [[wave operator]] acting on the components of $\alpha$.

In particular, in even dimension $D$ this is $\star d \star d \alpha = - \partial^\nu \partial_\nu \alpha$ for all $p$, while in odd dimension $D$ the sign is opposite for odd $p$ (e.g. for the [[vector potential]] in $D = 3$, or for the [[supergravity C-field|C-field]] in $D = 11$).

Equivalently, in terms of the co-differential, which on $(p+1)$-forms on Minkowski spacetime is $\delta = (-1)^{p D} \star d \star$ (by [[Hodge star operator#CodifferentialAndLaplaceOperator|this formula]] with $s = 1$), the statement is that

$$
  \delta d \alpha
  \;=\;
  - \partial^\nu \partial_\nu \alpha
$$

in all dimensions, hence that the Laplace-de Rham operator $\Delta = d \delta + \delta d$ acts on co-closed forms as minus the [[wave operator]] on their components.

=--

+-- {: .proof}
###### Proof

We compute as follows:

$$
  \begin{aligned}
    &
    \star d \star d
    \tfrac{1}{ \color{green} p! }
    \alpha_{ \color{green} \mu_1 \cdots \mu_p }
    d x^{ \color{green} \mu_1 }
      \wedge
      \cdots
      \wedge
    d x^{ \color{green} \mu_p }
    \\
    & =
    \star d \star
    \tfrac{1}{ \color{green} p! }
    \partial_{ \color{magenta} \nu }
    \alpha_{ \color{green} \mu_1 \cdots \mu_p }
    d x^{ \color{magenta} \nu }
    \wedge
    d x^{ \color{green} \mu_1 }
      \wedge
      \cdots
      \wedge
    d x^{ \color{green} \mu_p }
    \\
    & =
    \star d
    \tfrac{1}{
      { \color{green} p! }
      { \color{orange} (D-(p+1))! }
    }
    \partial^{ \color{magenta} \nu }
    \alpha^{ \color{green} \mu_1 \cdots \mu_p }
    \epsilon_{
      { \color{magenta} \nu }
      { \color{green} \mu_1 \cdots \mu_{p} }
      { \color{orange} \mu_{p+2} \cdots \mu_D }
    }
    \,
    d x^{ \color{orange} \mu_{p+2} }
      \wedge
      \cdots
      \wedge
    d x^{ \color{orange} \mu_D }
    \\
    & =
    \star
    \tfrac{1}{
      { \color{green} p! }
      { \color{orange} (D-(p+1))! }
    }
    \partial_{ \color{red} \nu' }
    \partial^{ \color{magenta} \nu }
    \alpha^{ \color{green} \mu_1 \cdots \mu_p }
    \epsilon_{
      { \color{magenta} \nu }
      { \color{green} \mu_1 \cdots \mu_p }
      { \color{orange} \mu_{p+2} \cdots \mu_D }
    }
    \,
    d x^{ \color{red} \nu' }
    \wedge
    d x^{ \color{orange} \mu_{p+2} }
      \wedge
      \cdots
      \wedge
    d x^{ \color{orange} \mu_D }
    \\
    & =
    \tfrac{1}{
      { \color{green} p! }
      { \color{orange} (D-(p+1))! }
      { \color{blue} p! }
    }
    \partial^{ \color{red} \nu' }
    \partial_{ \color{magenta} \nu }
    \alpha_{ \color{green} \mu_1 \cdots \mu_p }
    \epsilon^{
      { \color{magenta} \nu }
      { \color{green} \mu_1 \cdots \mu_p }
      { \color{orange} \mu_{p+2} \cdots \mu_D }
    }
    \epsilon_{
      { \color{red} \nu' }
      { \color{orange} \mu_{p+2} \cdots \mu_D }
      { \color{blue} \kappa_1 \cdots \kappa_p }
    }
    \,
    d x^{\color{blue} \kappa_1} \wedge \cdots \wedge d x^{\color{blue}\kappa_p}
    \\
    & =
    \tfrac{
      (-1)^{ {\color{blue} p} { \color{orange} (D - p - 1) } }
    }{
      { \color{green} p! }
      { \color{orange} (D-(p+1))! }
      { \color{blue} p! }
    }
    \partial^{ \color{red} \nu' }
    \partial_{ \color{magenta} \nu }
    \alpha_{ \color{green} \mu_1 \cdots \mu_p }
    \epsilon^{
      { \color{magenta} \nu }
      { \color{green} \mu_1 \cdots \mu_p }
      { \color{orange} \mu_{p+2} \cdots \mu_D }
    }
    \epsilon_{
      { \color{red} \nu' }
      { \color{blue} \kappa_1 \cdots \kappa_p }
      { \color{orange} \mu_{p+2} \cdots \mu_D }
    }
    \,
    d x^{\color{blue} \kappa_1} \wedge \cdots \wedge d x^{\color{blue}\kappa_p}
    \\
    & =
    { \color{magenta} - }
    \tfrac{
      (-1)^{ p D }
    }{
      { \color{green} p! }
      { \color{blue} p! }
    }
    \partial^{ \color{red} \nu' }
    \partial_{ \color{magenta} \nu }
    \alpha_{ \color{green} \mu_1 \cdots \mu_p }
    \delta^{
      { \color{magenta} \nu }
      { \color{green} \mu_1 \cdots \mu_p }
    }
    _{
      { \color{red} \nu' }
      { \color{blue} \kappa_1 \cdots \kappa_p }
    }
    \,
    d x^{\color{blue} \kappa_1} \wedge \cdots \wedge d x^{\color{blue}\kappa_p}
    \\
    & =
    { \color{magenta} - }
    \tfrac{
      (-1)^{ p D }
    }{
      { \color{green} p! }
      { \color{blue} p! }
    }
    \partial^{ \color{magenta} \nu }
    \partial_{ \color{magenta} \nu }
    \alpha_{ \color{green} \mu_1 \cdots \mu_p }
    \delta^{
      { \color{green} \mu_1 \cdots \mu_p }
    }
    _{
      { \color{blue} \kappa_1 \cdots \kappa_p }
    }
    \,
    d x^{\color{blue} \kappa_1} \wedge \cdots \wedge d x^{\color{blue}\kappa_p}
    \\
    & =
    { \color{magenta} - }
    (-1)^{ p D }
    \,
    \partial^{ \color{magenta} \nu }
    \partial_{ \color{magenta} \nu }
    \alpha
    \,.
  \end{aligned}
$$

Here:

* the second step uses that $d \alpha$ has components $(p+1) \partial_{[\nu} \alpha_{\mu_1 \cdots \mu_p]}$, whose skew-symmetrization is absorbed by the Levi-Civita symbol;

* the fifth step moves the $D-p-1$ contracted indices on the second Levi-Civita symbol past the $p$ indices $\kappa_i$, so that (eq:ContractionofLeviCivitaSymbols) applies, at the cost of the sign $(-1)^{p(D-p-1)} = (-1)^{p D}$ (since $p(p+1)$ is even);

* the sixth step applies (eq:ContractionofLeviCivitaSymbols), with $p+1$ in place of $p$, which contributes the sign from the [[Minkowski spacetime|Minkowski]] [[signature of a quadratic form|signature]];

* the seventh step expands the generalized Kronecker delta along its lower index $\nu'$: the term $\delta^\nu_{\nu'}\, \delta^{\mu_1 \cdots \mu_p}_{\kappa_1 \cdots \kappa_p}$ survives, while all other terms contain a factor $\delta^{\mu_i}_{\nu'}$ and hence vanish upon contraction with $\partial^{\nu'} \alpha_{\mu_1 \cdots \mu_p}$, by the Lorenz gauge condition;

* the last step uses (eq:ContractionWithGeneralizedKroneckerDelta).

=--

