
+-- {: .rightHandSide}
+-- {: .toc .clickDown tabindex="0"}
### Context
#### Topology
+-- {: .hide}
[[!include topology - contents]]
=--
=--
=--

# Contents
* table of contents
{: toc}

## Definition

Let $(A,\leq)$ be a [[poset|partial ordering on a set]] $A$. There are canonical [[topological structure|topologies]] on $A$:

- The **ordering topology on $A$** is the topological structure on $A$ generated from the [[base of a topology|basis]] of unbound and bound open intervals of $A$, $]a,b[\coloneqq\{c\in A|a\lt c\lt b\}$, for all points $a$, $b$ of $A$.

- The **closed ordering topology on $A$** is the topological structure on $A$ generated from the [[base of a topology|basis]] of unbound and bound closed intervals of $A$, $[a,b]\coloneqq\{c\in A|a\leq c\leq b\}$, for all points $a$, $b$ of $A$.

- The **right half-open ordering topology on $A$** is the topological structure on $A$ generated from the basis of right half-open intervals, $[a,b[\coloneqq\{c\in A|a\leq c\lt b\}$, for all points $a$ of $A$.

- The **left half-open ordering topology on $A$** is the topological structure on $A$ generated from the basis of left half-open intervals, $]a,b]\coloneqq\{c\in A|a\lt c\leq b\}$, for all points $a$ of $A$.

- The **right half-closed ordering topology on $A$** is the topological structure on $A$ generated from the basis of right half-closed intervals, $]a,b]\coloneqq\{c\in A|a\lt c\leq b\}$, for all points $a$ of $A$.

- The **left half-closed ordering topology on $A$** is the topological structure on $A$ generated from the basis of left half-closed intervals, $[a,b[\coloneqq\{c\in A|a\leq c\lt b\}$, for all points $a$ of $A$.

- The **right ordering topology on $A$** is the topological structure on $A$ generated from the basis of principal right-unbound closed intervals, $[a,\to[\coloneqq\{b\in A|a\leq b\}$, for all points $a$ of $A$.  
Define a partial-ordering relation $\leq$ on an Alexandroff Kolmogoroff space $A$ such that for all points $a, b$ of $A$,
\[a\leq b\Leftrightarrow a\in\overline{\{b\}}.\] 
Then, B and the right-ordering topology on $(B,\leq)$ coincide. This constitutes a [[full and faithful functor|full-and-faithful functor]] from [[Pos|$\mathbf{Pos}$]]---the category of partial-orders and monotonic mappings---to [[Top|$\mathbf{ATop}_0$]]---the category of Alexandroff Kolmogoroff spaces and continuous mappings.

- The **left ordering topology on $A$** is the topological structure on $A$ generated from the basis of principal left-unbound closed intervals, $[\leftarrow,a[\coloneqq\{b\in A|b\leq a\}$, for all points $a$ of $A$.  

- The **upper topology on $A$** is the topological structure on $A$ generated from the [[base of a topology|basis]] of principal right-unbound open intervals of $A$, $]a,\to[\coloneqq\{b\in A|a\lt b\}$, for all points $a$ of $A$.

- The **lower topology on $A$** is the topological structure on $A$ generated from the [[base of a topology|basis]] of principal left-unbound open intervals of $A$, $]\leftarrow,a[\coloneqq\{b\in A|b\lt a\}$, for all points $a$ of $A$.

## Examples

* The usual [[Euclidean space]] [[metric topology]] on the [[real numbers]] is equal to the order topology with respect to the canonical ordering of the real numbers. The analogous statement then holds for the [[rational numbers]] $\mathbb{Q} \subset \mathbb{R}$ equipped with their [[subspace topology]].

* The space $\mathbb{R}_l$ of the [[set]] of [[real numbers]] equipped with the left half-closed topological structure is called the **Sorgenfrey line** or the **lower limit space on $\mathbb{R}$**.

## Related concepts

* [[specialization topology]],

* [[Scott topology]]


## References

* Wikipedia, _[Order topology](https://en.wikipedia.org/wiki/Order_topology)_

* {#Engelking1989} [[Ryszard Engelking]], _General Topology_, Revised and completed edition, Sigma Series in Pure Mathematics **6**, Heldermann Verlag (1989) &lbrack;ISBN:388538-006-4&rbrack;


* {#Bourbaki1971} [[Nicolas Bourbaki]], _General Topology_, Elements of Mathematics III, Springer (1971, 1990, 1995) &lbrack;doi:10.1007/978-3-642-61701-0&rbrack;


* {#SteenSeebach1978} [[Lynn Arthur Steen]], [[J. Arthur Seebach]], _Counterexamples in Topology_, Springer (1970, 1978) &lbrack;doi:10.1007/978-1-4612-6290-9&rbrack;


[[!redirects order topology]]
[[!redirects order topologies]]
