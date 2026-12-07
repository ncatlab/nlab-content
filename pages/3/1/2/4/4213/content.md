
+-- {: .rightHandSide}
+-- {: .toc .clickDown tabindex="0"}
###Context###
#### 2-Category theory
+--{: .hide}
[[!include 2-category theory - contents]]
=--
#### Higher algebra
+--{: .hide}
[[!include higher algebra - contents]]
=--
=--
=--

# Contents
* table of contents
{:toc}

## Idea

_Doctrinal Adjunction_ is the title of a 1974 paper ([Kelly](#Kelly)) that gives conditions under which [[adjunction|adjoint morphisms]] $f \dashv u$ in a [[2-category]] $K$, and additionally the [[unit of an adjunction|unit]] and [[counit of an adjunction|counit]], may be lifted to the category $T$-$Alg_l$ for some [[2-monad]] $T$ on $K$.  

Here $T$-$Alg_l$ is the 2-category of strict $T$-algebras, [[lax morphism|lax $T$-morphisms]], and $T$-transformations, but the result works as well for pseudo algebras.

The term 'doctrinal' refers to the concept [[doctrine]], in particular to its definition as a [2-monad](doctrine#as_2monads).


## Statement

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

+-- {: .num_theorem #DoctrinalAdjunction}
###### Theorem

([Kelly 1974, Theorem 1.2](#Kelly))
Let $f \dashv u$ be an [[adjunction]] in some [[2-category]] $K$ and let $T$ be a [[2-monad]] on $K$.

There is a [[bijection]] between [[2-morphism]]s $\bar u$ making $(u,\bar u)$ a lax $T$-morphism and 2-morphisms $\tilde f$ making $(f,\tilde f)$ a colax $T$-morphism; it is given by taking [[mates]] with respect to the adjunctions $T f \dashv T u$ and $f \dashv u$.

=--

\begin{proof}
It follows from Lemma \ref{MatesColaxLax} plus the fact that taking [[mates]] is a bijective operation.
\end{proof}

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
The statement is just ([Shulman 2011, Proposition 5.24](#Shulman11)) applied to the [double category of algebras](#doublecategory), see also ([Shulman 2011, Remark 5.25 and Examples 5.4 and 5.8](#Shulman11)). Alternatively, see ([Kelly 1974, Proposition 1.3](#Kelly)).
\end{proof}

The proof of ([Kelly 1974, Proposition 1.3](#Kelly)) hinges on the properties of mates:  we take the conditions for the unit and counit to be $T$-transformations and pass to mates wrt $T f \dashv T u$ and $1 \dashv 1$.  Noting that $\tilde f$ is the mate of $\bar u$, the conditions are seen to be equivalent to requiring that $\bar f$ and $\tilde f$ are mutually inverse.

+-- {: .num_cor #left_lax_adj_and_equiv_are_strong}
###### Corollary
Let $K$ be a 2-category and let $T$ be a 2-monad on $K$. The following holds:

1. Every left adjoint in $T$ $Alg_l$ is a strong morphism of $T$-algebras.

2. Every equivalence in $T$ $Alg_l$ lies in $T$ $Alg_p$ (i.e., both the equivalence and its quasi-inverse are strong morphisms of $T$-algebras). Precisely: if $(f,\bar{f})\colon (A,a)\rightleftarrows (B,b)\colon (u,\bar{u})$ are lax morphisms of $T$-algebras such that $(u,\bar{u})\circ (f,\bar{f})$ and $(f,\bar{f})\circ (u,\bar{u})$ are isomorphic respectively to the identities on $(A,a)$ and $(B,b)$, then $\bar{f}$, $\bar{u}$ are isomorphisms.

=--

\begin{proof}
The first point is a straight application of Lemma \ref{strength}. We prove the second point. Note that in a 2-category any equivalence may be promoted to an adjoint equivalence. Thus $\bar{f}$ is an isomorphism by the first point. Since the mate correspondence preserves isomorphisms with respect to adjoint equivalences, from Lemma \ref{strength} we deduce that $\bar{u}$ is also an isomorphism.
\end{proof}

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
This is the dual result to Proposition \ref{strength}. See [[opposite 2-category]] and ([Bourke 2013, Sect. 2.5](#Bourke13)).
\end{proof}

+-- {: .num_cor #right_colax_adj_and_equiv_are_strong}
###### Corollary
Let $K$ be a 2-category and let $T$ be a 2-monad on $K$. The following holds:

1. Every right adjoint in $T$ $Alg_c$ is a strong morphism of $T$-algebras.

2. Every equivalence in $T$ $Alg_c$ lies in $T$ $Alg_p$ (i.e., both the equivalence and its quasi-inverse are strong morphisms of $T$-algebras). Precisely: if $(f,\tilde{f})\colon (A,a)\rightleftarrows (B,b)\colon (u,\tilde{u})$ are colax morphisms of $T$-algebras such that $(u,\tilde{u})\circ (f,\tilde{f})$ and $(f,\tilde{f})\circ (u,\tilde{u})$ are isomorphic respectively to the identities on $(A,a)$ and $(B,b)$, then $\tilde{f}$, $\tilde{u}$ are isomorphisms.

=--

\begin{proof}
Dual to Corollary \ref{left_lax_adj_and_equiv_are_strong}.
\end{proof}


## In terms of double categories {#doublecategory}

Doctrinal adjunction can be stated cleanly in terms of [[double categories]]. Namely, for any 2-monad $T$ there is a double category  $T$-**Alg** whose objects are $T$-algebras, whose horizontal arrows are lax $T$-morphisms, whose vertical arrows are colax $T$-morphisms, and whose 2-cells are 2-cells in the base 2-category $K$ that make a certain cube commute; see [[double category of algebras]].  The horizontal 2-category of this double category is $T$-$Alg_l$, and its vertical 2-category is $T$-$Alg_c$.  There is an obvious forgetful double functor $T \mathbf{Alg} \to \mathbf{Sq}(K)$, where $\mathbf{Sq}(K)$ is the double category of squares or [[quintets]] in $K$.

It is straightforward to verify that a [[conjunction]] in the double category $T$-**Alg** is precisely an adjunction in $K$ between $T$-algebras whose left adjoint is colax, whose right adjoint is lax, and for which the lax and colax structure maps are mates under the adjunction -- i.e. a "doctrinal adjunction" in the above sense.  Furthermore, an arrow in $T$-**Alg** has a [[companion]] precisely when it is a *strong* (= pseudo) $T$-morphism.  The two central results of Kelly's paper (corresponding to Theorem \ref{DoctrinalAdjunction} and Proposition \ref{strength}) can then be stated as:

1. The forgetful double functor $U\colon T \mathbf{Alg} \to \mathbf{Sq}(K)$ creates conjunctions.  I.e. given a horizontal arrow $u$ in $T \mathbf{Alg}$ and a left conjoint $f$ of $U(u)$ (i.e. a left adjoint of $u$ in $K$), there is a unique left conjoint of $u$ in $T\mathbf{Alg}$ lying over $f$.

1. Let $f\colon A\to B$ be a vertical arrow in $T \mathbf{Alg}$ (i.e. a colax $T$-morphism) and let $f'\colon A\to B$ and $u\colon B\to A$ be horizontal arrows (i.e. lax $T$-morphisms).  Then from any two of the following three data we can uniquely construct the third.
   1. Data making $f'$ a horizontal companion of $f$;
   1. Data making $u$ a right conjoint of $f$;
   1. Data making $f'$ a left adjoint of $u$ in the horizontal 2-category.

Of these, the second is actually a general statement about companions and conjoints in any double category.  Of course, the first is a special property of the forgetful double functor from the double category of $T$-algebras.


## Examples

### Monoidal categories

Let $K = $ [[Cat]] and $T$ the 2-monad whose 2-algebras are [[monoidal categories]]. Then 

* a lax $T$-morphism  is a [[lax monoidal functor]];

* an oplax $T$-morphism is an [[oplax monoidal functor]].

Then Theorem \ref{DoctrinalAdjunction} particularizes to:

+-- {: .num_cor}
###### Corollary

For two [[adjoint functors]] $(L \dashv R)$ between monoidal categories, $L$ is oplax monoidal precisely if $R$ is lax monoidal.

=--

And Proposition \ref{strength} particularizes to:

+-- {: .num_cor}
###### Corollary
For two [[lax monoidal functors]] $L \dashv R$ between monoidal categories to be [[monoidal adjunction|monoidally adjoint]] it is necessary and sufficient that:

1. $L \dashv R$ as functors
2. $L$ is strong monoidal, and the inverse of the lax monoidal structure on $L$ is the [[mate]] of the lax monoidal structure of $R$.

=--

See at _[[oplax monoidal functor]]_ and at _[[monoidal adjunction]]_ for more details.

## Doctrinal adjunction for free algebras

The following is Theorem 3.4 of [Paré 2021](#Pare21).

+-- {: .num_theorem}
###### Theorem

Let $f : A \to B$ be a 1-cell in a [[2-category]] $K$ and let $T$ be a [[2-monad]]. Then the following are equivalent.

* $T f$ admits a right adjoint in $K$.
* $T f$ admits a right adjoint in the [[category of algebras|2-category of algebras]] $T$-$Alg_s$.
* $T f \circ \eta_B$ admits a right adjoint in the [[Kleisli 2-category]].

=--

From doctrinal adjunction, we know that if $T f$ admits a right adjoint in $K$, the adjunction lives in the 2-category $T$-$Alg_l$. [[Paré]]'s result states that the lax morphism structure is moreover invertible.

## Related concepts

* [[monoidal adjunction]]

## References

* {#Kelly} [[Max Kelly]], _Doctrinal Adjunction_ Lecture Notes in Mathematics, (1974), Volume 420/1974, doi:[10.1007/BFb0063105](https://dx.doi.org/10.1007/BFb0063105)

* {#Pare21} [[Robert Paré]], _Three Easy Pieces: Imaginary seminar talks in honour of Bob Rosebrugh_, Theory and Applications of Categories, Vol. 36, No. 6, 2021, pp. 171-200. &lbrack;[TAC](http://www.tac.mta.ca/tac/volumes/36/6/36-06abs.html)&rbrack;

* {#Bourke13} John Bourke, _Two dimensional monadicity_, 2013, [arxiv/1212.5123](http://arxiv.org/abs/1212.5123)

The following article explains the double category perspective:

* {#Shulman11} [[Mike Shulman]], _Comparing composites of left and right derived functors_, New York Journal of Mathematics, Volume 17 (2011) pp 75-125, ([arXiv:0706.2868](https://arxiv.org/abs/0706.2868), [journal abstract page](http://nyjm.albany.edu/j/2011/17-5.html))

Doctrinal adjunction is related to monadicity in:

* [[Stephen Lack]], _Morita contexts as lax functors_, Applied Categorical Structures 22.2 (2014): 311-330.

[[!redirects doctrinal adjunctions]]
