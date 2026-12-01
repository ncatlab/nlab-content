

> This [[HomePage|nLab]] page is for developing preliminary notes or making typographical experiments, etc. It may be edited by anybody, anytime. But you don't necessarily need to delete other people's ongoing notes here in order to add your own. In any case, overwritten edits may always be recovered from the [page history](/nlab/history/Sandbox).

> If this edit page here is seemingly locked by "Anonymous", there is no harm in breaking the lock, as it is just caused by bot traffic. When the page is locked by an actual user, there is also the alternative *[[Sandbox2]]*.


***

$$
\multiscripts{_s}{\varphi}{}
\circ\pi_a
\circ\multiscripts{_g}{\rho}{}
=\sigma_{T f}
\circ\multiscripts{_d}{T\pi}{}
\circ\multiscripts{}{\gamma}{_{T r}}
$$

Let $T$ be a [[2-monad]] on a [[2-category]] $\mathcal{K}$.  The objects of the double category $T \mathbf{Alg}$ are the $T$-algebras, the horizontal morphisms are the [[lax morphism|lax]] $T$-morphisms, and the vertical morphisms are the colax $T$-morphisms.  The 2-cells are 2-cells in $\mathcal{K}$ between composites of underlying morphisms, such that a certain cube of structure 2-cells commutes. Namely, a 2-cell in the double category $T \mathbf{Alg}$

\begin{tikzcd}[cramped,sep=large]
	A & B \\
	C & D
	\arrow["{(f,\varphi)}", from=1-1, to=1-2]
	\arrow["{(r,\rho)}"', from=1-1, to=2-1]
	\arrow["{(s,\sigma)}", from=1-2, to=2-2]
	\arrow["{(g,\gamma)}"', from=2-1, to=2-2]
\end{tikzcd}

is a 2-cell in $\mathcal{K}$

\begin{tikzcd}[cramped,sep=large]
	A & B \\
	C & D
	\arrow["f", from=1-1, to=1-2]
	\arrow["r"', from=1-1, to=2-1]
	\arrow["\pi"', Rightarrow, shorten <=3mm, shorten >=3mm, from=1-2, to=2-1]
	\arrow["s", from=1-2, to=2-2]
	\arrow["g"', from=2-1, to=2-2]
\end{tikzcd}

such that the following equality of pasting diagrams holds:

\begin{tikzcd}[cramped,column sep=scriptsize,row sep=2.25em]
	& TB && B &&&& TB && B & \\
	TA && A && D & {=} & TA && A && D \\
	& TC && C &&&& TC && C
	\arrow["b", from=1-2, to=1-4]
	\arrow["\varphi", Rightarrow, shorten <=3mm, shorten >=3mm, from=1-2, to=2-3]
	\arrow["s", from=1-4, to=2-5]
	\arrow["\pi", Rightarrow, shorten <=8mm, shorten >=8mm, from=1-4, to=3-4]
	\arrow["b", from=1-8, to=1-10]
	\arrow["Ts", from=1-8, to=2-9]
	\arrow["{T\pi}", Rightarrow, shorten <=8mm, shorten >=8mm, from=1-8, to=3-8]
	\arrow["\sigma"', Rightarrow, shorten <=3mm, shorten >=3mm, from=1-10, to=2-9]
	\arrow["s", from=1-10, to=2-11]
	\arrow["Tf", from=2-1, to=1-2]
	\arrow["a"{description}, from=2-1, to=2-3]
	\arrow["Tr"', from=2-1, to=3-2]
	\arrow["f", from=2-3, to=1-4]
	\arrow["\rho"', Rightarrow, shorten <=3mm, shorten >=3mm, from=2-3, to=3-2]
	\arrow["r"', from=2-3, to=3-4]
	\arrow["Tf", from=2-7, to=1-8]
	\arrow["Tr"', from=2-7, to=3-8]
	\arrow["d"{description}, from=2-9, to=2-11]
	\arrow["\gamma", Rightarrow, shorten <=3mm, shorten >=3mm, from=2-9, to=3-10]
	\arrow["c"', from=3-2, to=3-4]
	\arrow["g"', from=3-4, to=2-5]
	\arrow["Tg"', from=3-8, to=2-9]
	\arrow["c"', from=3-8, to=3-10]
	\arrow["g"', from=3-10, to=2-11]
\end{tikzcd} 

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