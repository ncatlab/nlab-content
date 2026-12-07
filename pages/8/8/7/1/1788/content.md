

> This [[HomePage|nLab]] page is for developing preliminary notes or making typographical experiments, etc. It may be edited by anybody, anytime. But you don't necessarily need to delete other people's ongoing notes here in order to add your own. In any case, overwritten edits may always be recovered from the [page history](/nlab/history/Sandbox).

> If this edit page here is seemingly locked by "Anonymous", there is no harm in breaking the lock, as it is just caused by bot traffic. When the page is locked by an actual user, there is also the alternative *[[Sandbox2]]*.


***

+-- {: .num_cor #left_lax_adj_is_strong}
###### Corollary

Let $K$ be a 2-category and let $T$ be a 2-monad on $K$. Every left adjoint in $T$ $Alg_l$ is a strong morphism of $T$-algebras.

=--

+-- {: .num_cor #lax_equiv_is_strong}
###### Corollary

Let $K$ be a 2-category and let $T$ be a 2-monad on $K$. Let $(f,\bar{f})\colon (A,a)\to (B,b)$ be a lax morphism of $T$-algebras. The following are equivalent:

1. $(f,\bar{f})$ is an equivalence in $T Alg_p$.

2. $(f,\bar{f})$ is an equivalence in $T Alg_l$.

3. $f$ is an equivalence in $K$ and $\bar{f}$ is an isomorphism.

=--

\begin{proof}
1 $\Rightarrow$ 2. Trivial.

2 $\Rightarrow$ 3. In a 2-category any equivalence promotes to an adjoint equivalence. Now use Corollary \ref{left_lax_adj_is_strong}.

3 $\Rightarrow$ 1. Let $u\colon B\to A$ be a quasi-inverse to $f$ in $K$. We may assume $f\dashv u$ in $K$ with unit $\eta:id_A\overset{\cong}{\Rightarrow} u f$ and counit $\varepsilon\colon f u\overset{\cong}{\Rightarrow} id_B$ (in a 2-category any equivalence promotes to an adjoint equivalence). Then the mate $\bar{u}$ of $\bar{f}^{-1}$ as in Lemma \ref{MatesColaxLax} is an isomorphism, for the mate correspondence preserves isomorphisms with respect to adjoint equivalences. By Proposition \ref{strength}, $\eta\colon id_{(A,a)}\overset{\cong}{\Rightarrow}(u,\bar{u})\circ (f,\bar{f})$ and $\varepsilon\colon (f,\bar{f})\circ (u,\bar{u})\overset{\cong}{\Rightarrow}id_{(B,b)}$ are isomorphisms in $T Alg_l$, and hence in $T Alg_p$.
\end{proof}

+-- {: .num_cor #right_colax_adj_is_strong}
###### Corollary

Let $K$ be a 2-category and let $T$ be a 2-monad on $K$. Every right adjoint in $T$ $Alg_c$ is a strong morphism of $T$-algebras.

=--

+-- {: .num_cor #colax_equiv_is_strong}
###### Corollary


Let $K$ be a 2-category and let $T$ be a 2-monad on $K$. Let $(f,\tilde{f})\colon (A,a)\to (B,b)$ be a colax morphism of $T$-algebras. The following are equivalent:

1. $(f,\tilde{f})$ is an equivalence in $T Alg_p$.

2. $(f,\tilde{f})$ is an equivalence in $T Alg_c$.

3. $f$ is an equivalence in $K$ and $\tilde{f}$ is an isomorphism.

=--

\begin{proof}
Dual to Corollary \ref{lax_equiv_is_strong}.
\end{proof}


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