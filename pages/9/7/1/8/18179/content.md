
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

- The **right ordering topology on $A$** is the topological structure on $A$ generated from the basis of principal right-unbound closed intervals, $[a,\to[\coloneqq\{b\in A|a\leq b\}$, for all points $a$ of $A$.  
Define a partial-ordering relation $\leq$ on an Alexandroff Kolmogoroff space $A$ such that for all points $a, b$ of $A$,
\[a\leq b\Leftrightarrow a\in\overline{\{b\}}.\] 
Then, B and the right-ordering topology on $(B,\leq)$ coincide. This constitutes a [[full and faithful functor|full-and-faithful functor]] from [[Pos|$\mathbf{Pos}$]]---the category of partial-orders and monotonic mappings---to [[Top|$\mathbf{ATop}_0$]]---the category of Alexandroff Kolmogoroff spaces and continuous mappings.

- The **left ordering topology on $A$** is the topological structure on $A$ generated from the basis of principal left-unbound closed intervals, $[\leftarrow,a[\coloneqq\{b\in A|b\leq a\}$, for all points $a$ of $A$.  

- The **upper topology on $A$** is the topological structure on $A$ generated from the [[base of a topology|basis]] of principal right-unbound open intervals of $A$, $]a,\to[\coloneqq\{b\in A|a\lt b\}$, for all points $a$ of $A$.

- The **lower topology on $A$** is the topological structure on $A$ generated from the [[base of a topology|basis]] of principal left-unbound open intervals of $A$, $]\leftarrow,a[\coloneqq\{b\in A|b\lt a\}$, for all points $a$ of $A$.

## Examples

* The usual [[Euclidean space]] [[metric topology]] on the [[real numbers]] is equal to the order topology with respect to the canonical ordering of the real numbers. The analogous statement then holds for the [[rational numbers]] $\mathbb{Q} \subset \mathbb{R}$ equipped with their [[subspace topology]].


## Related concepts

* [[specialization topology]],

* [[Scott topology]]


## References

* Wikipedia, _[Order topology](https://en.wikipedia.org/wiki/Order_topology)_


[[!redirects order topology]]
[[!redirects order topologies]]
