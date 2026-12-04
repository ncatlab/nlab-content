

> This [[HomePage|nLab]] page is for developing preliminary notes or making typographical experiments, etc. It may be edited by anybody, anytime. But you don't necessarily need to delete other people's ongoing notes here in order to add your own. In any case, overwritten edits may always be recovered from the [page history](/nlab/history/Sandbox).

> If this edit page here is seemingly locked by "Anonymous", there is no harm in breaking the lock, as it is just caused by bot traffic. When the page is locked by an actual user, there is also the alternative *[[Sandbox2]]*.


***

+-- {: .num_lemma #MatesColaxLax}
###### Lemma

([Kelly 1974, Lemma 1.1](#Kelly))
Let $K$ be a [[2-category]] and let $T$ be a [[2-monad]] on $K$. Let $(A,a)$, $(B,b)$ be [[algebra over a monad|$T$-algebras]]. Suppose 

$$\array{
T A & \overset{T f}{\longrightarrow} & T B
&\quad\quad\quad&
T B & \overset{T u}{\longrightarrow} & T A\\
^{a} \downarrow & ^{\tilde{f}}\neArrow & \downarrow^{b}
&\quad\quad\quad&
^{b} \downarrow & ^{\bar{u}}\swArrow & \downarrow^{a}\\
A & \underset{f}{\longrightarrow} & B
&\quad\quad\quad&
B & \underset{u}{\longrightarrow} & A}
$$

are [[mates]] under the [[adjunction|adjunctions]] $T f\dashv T u$ and $f\dashv u$. Then $(f,\tilde{f})$ is a [[lax morphism#for_algebras_of_2monads|colax morphism of $T$-algebras]] if and only if $(u,\bar{u})$ is a [[lax morphism#for_algebras_of_2monads|lax morphism of $T$-algebras]].

=--

We immediately deduce:

+-- {: .num_theorem #DoctrinalAdjunction}
###### Theorem

([Kelly 1974, Theorem 1.2](#Kelly))
Let $f \dashv u$ be an [[adjunction]] in some [[2-category]] $K$ and let $T$ be a [[2-monad]] on $K$.

There is a [[bijection]] between [[2-morphism]]s $\bar u$ making $(u,\bar u)$ a lax $T$-morphism and 2-morphisms $\tilde f$ making $(f,\tilde f)$ a colax $T$-morphism; it is given by taking [[mates]] with respect to the adjunctions $T f \dashv T u$ and $f \dashv u$.

=--

Even though ([Kelly 1974](#Kelly)) does not explicitly says so, later authors refer a “doctrinal adjunction” to a pair $((f,\tilde f),(u,\bar u))$ corresponding to each other under the bijection of Theorem \ref{DoctrinalAdjunction}.

We are led to the question: for a given doctrinal adjunction, when is $\tilde f$ an isomorphism? This is answered in ([Kelly 1974, Proposition 1.3](#Kelly)), here Proposition \ref{strength} below. Note that $\tilde f$ being an isomorphism does not imply $\bar u$ is an isomorphism (or vice versa), for the mate correspondence does not preserve isomorphisms in general. Thus, the dual (but not equivalent) problem is to characterize when $\bar u$ an isomorphism. This is Proposition \ref{strengthdual}.

+-- {: .num_prop #strength}
###### Proposition

Let $K$ be a 2-category and let $T$ be a 2-monad on $K$. Let $(A,a)$, $(B,b)$ be $T$-algebras. Let $(f\colon A\rightleftarrows B\colon u,\eta,\epsilon)$ be an adjunction in $K$. Consider 2-cells in $K$:

$$\array{
T A & \overset{T f}{\longrightarrow} & T B
&\quad\quad\quad&
T A & \overset{T f}{\longrightarrow} & T B
&\quad\quad\quad&
T B & \overset{T u}{\longrightarrow} & T A\\
^{a} \downarrow & ^{\tilde{f}}\neArrow & \downarrow^{b}
&\quad\quad\quad&
^{a} \downarrow & ^{\bar{f}}\swArrow & \downarrow^{b}
&\quad\quad\quad&
^{b} \downarrow & ^{\bar{u}}\swArrow & \downarrow^{a}\\
A & \underset{f}{\longrightarrow} & B
&\quad\quad\quad&
A & \underset{f}{\longrightarrow} & B
&\quad\quad\quad&
B & \underset{u}{\longrightarrow} & A}$$

Then any two of the following statements implies the third:

1. $\tilde{f}$ and $\bar{f}$ are inverse to each other, and $(f,\tilde{f})$ is a colax morphism of $T$-algebras (equivalently, $(f,\bar{f})$ is a lax morphism of $T$-algebras).
2. $\tilde{f}$, $\bar{u}$ are mates under the adjunctions $T f\dashv T u$ and $f\dashv u$, and $(f,\tilde{f})$ is a colax morphism of $T$-algebras (equivalently, $(u,\bar{u})$ is a lax morphism of $T$-algebras, by Lemma \ref{MatesColaxLax}).
3. $((f,\bar{f}),(u,\bar{u}),\eta,\varepsilon)$ is an adjunction $(A,a)\rightleftarrows(B,b)$ in $T$ $Alg_l$.

More precisely, if $\bar{u}$ satisfies $(u,\bar{u})\in T Alg_l$ and that its mate $\tilde{f}$ is invertible, then $(f,\tilde{f}^{-1})\dashv (u,\bar{u})$ in $T Alg_l$, and similarly for the other cases.

=--

\begin{proof}
The statement is just ([Shulman 2011, Proposition 5.24](#Shulman11)) applied to the [double category of algebras](#doublecategory), see also ([Shulman 2011, Remark 5.25 and Examples 5.4 and 5.8](#Shulman11)). Alternatively, see ([Kelly 1974, Proposition 1.3](#Kelly)) and its proof.
\end{proof}

+-- {: .num_cor}
###### Corollary

Every left adjoint in $T$ $Alg_l$ is a strong morphism of $T$-algebras.

=--

Again, the proof hinges on the properties of mates:  we take the conditions for the unit and counit to be $T$-transformations and pass to mates wrt $T f \dashv T u$ and $1 \dashv 1$.  Noting that $\tilde f$ is the mate of $\bar u$, the conditions are seen to be equivalent to requiring that $\bar f$ and $\tilde f$ are mutually inverse.

+-- {: .num_prop #strengthdual}
###### Proposition

Let $K$ be a 2-category and let $T$ be a 2-monad on $K$. Let $(A,a)$, $(B,b)$ be $T$-algebras. Let $(f\colon A\rightleftarrows B\colon u,\eta,\epsilon)$ be an adjunction in $K$. Consider 2-cells in $K$:

$$\array{
T A & \overset{T f}{\longrightarrow} & T B
&\quad\quad\quad&
T B & \overset{T u}{\longrightarrow} & T A
&\quad\quad\quad&
T B & \overset{T u}{\longrightarrow} & T A\\
^{a} \downarrow & ^{\tilde{f}}\neArrow & \downarrow^{b}
&\quad\quad\quad&
^{b} \downarrow & ^{\tilde{u}}\neArrow & \downarrow^{a}
&\quad\quad\quad&
^{b} \downarrow & ^{\bar{u}}\swArrow & \downarrow^{a}\\
A & \underset{f}{\longrightarrow} & B
&\quad\quad\quad&
B & \underset{u}{\longrightarrow} & A
&\quad\quad\quad&
B & \underset{u}{\longrightarrow} & A}$$

Then any two of the following statements implies the third:

1. $\bar{u}$ and $\tilde{u}$ are inverse to each other, and $(u,\bar{u})$ is a lax morphism of $T$-algebras (equivalently, $(u,\tilde{u})$ is a colax morphism of $T$-algebras).

2. $\bar{u}$ and $\tilde{f}$ are mates under the adjunctions $T f\dashv T u$ and $f\dashv u$, and $(u,\bar{u})$ is a lax morphism of $T$-algebras (equivalently, $(f,\tilde{f})$ is a colax morphism of $T$-algebras, by Lemma \ref{MatesColaxLax}).

3. $((f,\tilde{f}),(u,\tilde{u}),\eta,\varepsilon)$ is an adjunction $(A,a)\rightleftarrows(B,b)$ in $T$ $Alg_c$.

More precisely, if $\tilde{f}$ satisfies $(f,\tilde{f})\in T Alg_c$ and its mate $\bar{u}$ is invertible, then $(f,\tilde{f})\dashv (u,\bar{u}^{-1})$ in $T Alg_c$, and similarly for the other cases.

=--

\begin{proof}
This is the dual result to Proposition \ref{strength}.
\end{proof}

+-- {: .num_cor}
###### Corollary

Every right adjoint in $T$ $Alg_c$ is a strong morphism of $T$-algebras.

=--


* {#Kelly} [[Max Kelly]], _Doctrinal Adjunction_ Lecture Notes in Mathematics, (1974), Volume 420/1974, doi:[10.1007/BFb0063105](https://dx.doi.org/10.1007/BFb0063105)

* {#Shulman11} [[Mike Shulman]], _Comparing composites of left and right derived functors_, New York Journal of Mathematics, Volume 17 (2011) pp 75-125, ([arXiv:0706.2868](https://arxiv.org/abs/0706.2868), [journal abstract page](http://nyjm.albany.edu/j/2011/17-5.html))


## In terms of double categories {#doublecategory}

The higher-curvature corrections of eleven-dimensional supergravity, the $R^4$ and $C \wedge I_8$ terms expected from string theory and M-theory, have been anticipated for decades. But no one has constructed them as a consistent deformation of the theory. The $I_8$ Project sets out to decide whether they exist, order by order in the deformation parameter $\beta$. Earlier stages of the project showed that the corrected theory exists through order $\beta^2$, already well beyond what was known before. At order $\beta^3$ there was a surprise: no local action that solves the classical BV master equation can carry the corrections. But our computation also showed that the failure has exactly the form that a two-loop quantum anomaly could repair. We found a brute-force method to measure the required anomaly term, but forecast that it would take about $10^{15}$ CPU-seconds, about a million times more than a realistic computing budget. A possible way out is semi-topologically twisted eleven-dimensional supergravity. This twisted theory was proposed and mainly motivated as a way to compute protected parts of the physical theory, but it had never been tested on the higher-derivative quantum corrections of the physical theory. Here, in a finite test case, we compute the twisted two-loop term exactly. It meets all 31 conditions this test can check, each of which could have failed, with a single rational coefficient. Its value, $9/512$, agrees with the normalization that the physical reading requires. That normalization was worked out only after the first of four separate exact runs (one per prime; a target of 72 registered before any result was revised), and the other three runs matched predictions made in advance. Under stated assumptions, this is consistent with semi-topologically twisted eleven-dimensional supergravity computing these physical terms, and it shows a twisted anomaly of exactly the form needed to cancel the obstruction on this test. It is a necessary condition, not a proof of cancellation (which the twisted theory alone cannot give), but it brings within reach of a large computing cluster a full test that could rule out cancellation at order $\beta^3$, or pass a necessary condition for it. We plan to run it and report in a follow-up. All results were obtained by AI agents under human direction and have not been reviewed by human experts.

This notation is used in ([Kelly, Street 1974, p. 82](#KellyStreet06)).


* {#KellyStreet74} [[Max Kelly]], [[Ross Street]], §2.2 (esp. p. 87) of: *Review of the elements of 2-categories*, in: G.M. Kelly (ed.), Category Seminar, Lecture Notes in Mathematics **420** (1974) &lbrack;[doi:10.1007/BFb0063101](https://doi.org/10.1007/BFb0063101)&rbrack;

$\beta^3$

\begin{tikzcd}
  X^{11}
  \ar[d]
  \ar[r]
  \ar[dr, phantom, "{ \lrcorner }"{pos=.1}]
  &
  L S^4
  \ar[d]
  \ar[r]
  \ar[dr, phantom, "{ \lrcorner }"{pos=.1}]
  &
  \ast
  \ar[d]
  \\
  X^{10}
  \ar[r]
  &
  \mathrm{Cyc} S^4
  \ar[r]
  & 
  B S^1
\end{tikzcd}


\begin{tikzcd}
  X'
  \ar[r]
  \ar[d, hook]
  \ar[dr, phantom, "{ \lrcorner }"{pos=.1}]
  & 
  (\ast \times \mathbb{R}^3)_+
  \ar[d, hook]
  \\
  X^{11}
  \ar[d]
  \ar[r]
  \ar[dr, phantom, "{ \lrcorner }"{pos=.1}]
  &
  (S^1 \times \mathbb{R}^3)_+
  \ar[r, hook]
  \ar[d]
  \ar[dr, phantom, "{ \lrcorner }"{pos=.1}]
  &
  L S^4
  \ar[d]
  \ar[r]
  \ar[dr, phantom, "{ \lrcorner }"{pos=.1}]
  &
  \ast
  \ar[d]
  \\
  X^{10}
  \ar[r]
  &
  B S^1
    \vee 
  S^3 
  \ar[r]
  &
  \mathrm{Cyc} S^4
  \ar[r]
  & 
  B S^1
\end{tikzcd}


\begin{tikzcd}
  S^2 
   \ar[r, "{ n }"]
   \ar[d, hook]
  &
  B S^1
  \ar[d]
  \\
  D^3
  \ar[r, hook]
  &
  \mathrm{MinCyc}_n S^4
\end{tikzcd}
...