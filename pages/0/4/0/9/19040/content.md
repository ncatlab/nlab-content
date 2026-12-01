* table of contents
{: toc}

## Idea

For a [[2-monad]] $T$, there are several naturally defined [[2-categories]] of $T$-[[algebra over a monad|algebras]], depending on whether we take the [[morphisms]] to be [[lax morphism|lax]], colax (oplax), strong/pseudo, or strict.  Of these, the lax and colax cases $T Alg_l$ and $T Alg_c$ are the most general, since a strict morphism is also strong, and a strong morphism can be regarded as either lax or colax (using the structure morphisms or their inverses).

There is no natural 2-category that contains *both* lax and colax morphisms, since a lax morphism cannot be composed with a colax morphism and obtain any sort of $T$-morphism.  However, lax and colax $T$-morphisms can be combined as the horizontal and vertical morphisms in a [[double category]].  This double category allows a characterization of strong morphisms as [[companion pairs]], of [[doctrinal adjunctions]] as [[conjoint pairs]], and its 2-cells are relevant for defining [[oplax/lax comma objects]].

## Definition

Let $T$ be a [[2-monad]] on a [[2-category]] $\mathcal{K}$.  The objects of the double category $T \mathbf{Alg}$ are the $T$-algebras, the horizontal morphisms are the [[lax morphism|lax]] $T$-morphisms, and the vertical morphisms are the colax $T$-morphisms.  The 2-cells are 2-cells in $\mathcal{K}$ between composites of underlying morphisms, such that a certain cube of structure 2-cells commutes. Namely, a 2-cell in the double category $T \mathbf{Alg}$

\begin{tikzcd}[cramped,sep=large]
	A & B \\
	C & D
	\arrow["{(f,\varphi)}", from=1-1, to=1-2]
	\arrow["{(r,\rho)}"', from=1-1, to=2-1]
	\arrow["{(s,\sigma)}", from=1-2, to=2-2]
	\arrow["{(g,\gamma)}"', from=2-1, to=2-2]
\end{tikzcd}

(where the horizontal and vertical morphisms are respectively lax and colax $T$-morphisms) is a 2-cell in $\mathcal{K}$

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
	TA && A && D & {=} & TA && TA && D \\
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

That is, we have:

$$
\multiscripts{_s}{\varphi}{}
\circ\pi_a
\circ\multiscripts{_g}{\rho}{}
=\sigma_{T f}
\circ\multiscripts{_d}{T\pi}{}
\circ\multiscripts{}{\gamma}{_{T r}}
$$
where presubscript and postsubscript means [[whiskering|prewhiskering and postwhiskering]]. There is also a double category of pseudo $T$-algebras, the definition is the same ([Paré, Grandis 2017, Sect. 5.4](#PareGrandis17)), and $T \mathbf{Alg}$ is a doubly full subcategory of it.
 
For a concrete example in the case of monoidal categories, take [[lax monoidal functors]] $F:A\to B$ and $K:C\to D$ and colax monoidal functors $G:B\to D$ and $H:A\to C$, this cube becomes two commutative hexagons for the composition and unit constraints:

$$\array{
G(F x \otimes F y) & \to & G F (x\otimes y) & \to & K H (x\otimes y) \\
\downarrow &&&& \downarrow \\
G F x \otimes G F y & \to & K H x \otimes K H y & \to & K (H x \otimes H y).
}$$

$$\array{
G(I_B) &\to & G F(I_A) & \to & K H(I_A)\\
\downarrow &&&& \downarrow \\
I_D & = & I_D & \to & K(I_C)
}$$

If $\mathcal{K}$ is a [[strict 2-category]], then $T \mathbf{Alg}$ is a strict double category; otherwise it is "pseudo in both directions" in some sense (such double categories can be defined, but are tricky; see [[double category]]).  As the objects we can use either strict $T$-algebras (if $T$ is a strict 2-monad) or pseudo algebras (if $T$ is either a strict or a pseudo 2-monad).

## Properties

* The horizontal 2-category of $T \mathbf{Alg}$ is the 2-category $T Alg_l$ of lax $T$-morphisms, and its vertical 2-category is $T Alg_c$.

* There is a forgetful double functor from $T \mathbf{Alg}$ to the double category $\mathbf{Q}(\mathcal{K})$ of [[quintets]] in $\mathcal{K}$.  In fact, $T \mathbf{Alg}$ can be enhanced to a [[triple category]] whose "transversal morphisms" are *strict* $T$-morphisms (or pseudo ones, if $T$ is only pseudo, in which case we have to deal with "triply pseudo triple categories"), and the induced forgetful functor from this triple category to the triple category of "quintets and commutative cubes" in $\mathcal{K}$ is [[monadic functor|monadic]] in an appropriate sense.

* A [[companion pair]] in $T \mathbf{Alg}$ consists of two isomorphic morphisms in $\mathcal{K}$ between a pair of $T$-algebras along with a pseudo $T$-morphism structure on one (hence both).  The category of companion pairs between two $T$-algebras is thus equivalent (though not isomorphic) to the category of pseudo $T$-morphisms.

* A [[conjoint pair]] in $T \mathbf{Alg}$ is precisely a "colax/lax" or [[doctrinal adjunction]], and the theorems about [[doctrinal adjunction]] can naturally be expressed as lifting properties of the forgetful functor from $T \mathbf{Alg}$ to $\mathbf{Q}(\mathcal{K})$.

* The universal 2-cell of an [[oplax/lax comma object]] has the structure of a square in $T \mathbf{Alg}$.  Its universal property ought to be related to $T \mathbf{Alg}$ as well, but this is still unclear.

## References

* {#PareGrandis17} [[Robert Paré]] and [[Marco Grandis]], _Multiple categories of generalised quintets_, Pubbl. Mat. Univ. Genova, Preprint 607 (2017), arXiv:[2511.15264](https://arxiv.org/abs/2511.15264)

[[!redirects double category of algebras]]
[[!redirects double category of T-algebras]]
[[!redirects double category of algebras over a 2-monad]]
[[!redirects double category of algebras for a 2-monad]]

[[!redirects double categories of algebras]]
[[!redirects double categories of T-algebras]]
[[!redirects double categories of algebras over a 2-monad]]
[[!redirects double categories of algebras for a 2-monad]]
