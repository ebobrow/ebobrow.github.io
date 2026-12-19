---
title: "Homotopy Type Theory"
date: 2026-12-18T09:07:51-08:00
slug: 2026-12-18-hott
type: posts
draft: false
tags:
  - Type Theory
  - Category Theory
summary: An introduction to Homotopy Type Theory, adapted from my topology final
         project.
---

# Type Theory

Type theory was developed as an alternative to set theory to form a foundation
for mathematics. Set theory is vulnerable to paradoxes such as Russel's paradox,
which constructs the set of all sets which do not contain themselves. The
paradox is whether the set contains itself -- either answer is impossible.
Informally speaking, it can be avoided if the set of sets is a different
"type" of thing than the sets it contains.

In type theory, every object has a type, much like types in programming
languages. The judgment $a : A$ states that the object $a$ has type $A$. When
treated as a foundation for mathematics, we interpret types $A$ as
_propositions_ and terms $a$ as _proofs_. We say a type is
_inhabited_ if there exists a term of that type, and this is equivalent
to the statement that the corresponding proposition is true.

What is surprisingly central (and difficult) in type theory is the notion of
equality. We may introduce a judgment $x =_A y$ stating that $x$ and $y$ are
equal elements of type $A$. This allows us to axiomatize rules such as
reflexivity to make this an equivalence relation. However, this judgment is not
available at the term level. In other words, our proofs may not access
information about the equality of terms.

Alternatively, we may introduce a new type to represent equality. For every two
terms $x$ and $y$ of type $A$, there is a type $x=_Ay$ which is inhabited if and
only if $x$ and $y$ are equal. We also introduce for each term $x$ of type $A$ a
term $\texttt{refl}_A(x)$ such that $\texttt{refl}_A(x) : x =_A x$. This gives
us the expected fact that every term equals itself.

Note that there's something strange here. We've assigned a tangible form to a
proof of equality. There is nothing stopping us from now constructing some type
$p =_{(x =_A y)} q$ asking whether two equality proofs are equal. This can
continue upwards indefinitely. Homotopy type theory gives meaning to such
questions by treating equality topologically.

# Interlude: Groupoids

Equality types are an example of a more general algebraic structure called a
_groupoid_. Simply put, a groupoid is a category in which all morphisms
are isomorphisms.

__Example.__ A groupoid with only one object is a group. The morphisms are group
elements. The isomorphism requirement guarantees that all elements are
invertible, and the other group axioms are satisfied by the axioms of a
category.

__Example.__ Consider the category whose objects are terms of a type $A$. There
is a morphism between any two objects $x$ and $y$ if and only if they are equal;
that is, the type $x =_A y$ is inhabited. Identity morphisms come from
reflexivity, composition comes from transitivity, and the isomorphism
requirement is satisfied by symmetry. This forms a groupoid.

We see that groupoids form a natural model for equality because their axioms
encode an equivalence relation. However, this model does not account for the
strange recursive structure that we observed with equality types. This will
require some more machinery.

__Definition.__ An $n$-_category_ is a generalization of a category adding
_higher morphisms_. Morphisms in the typical sense are known as 1-morphisms, and
for all integers $1 < k \leq n$ we define $k$-morphisms between
$(k-1)$-morphisms. These higher morphisms should obey the same composition and
identity laws that we see in ordinary categories. It is surprisingly difficult
to state these laws rigorously due to---once again---the complicated notion of
equality \cite{highercat}.

A category with no upper bound on the dimension of its morphisms is called an
$\infty$-_category_.

__Example.__ We can think of $\textsf{Cat}$ as a 2-category. Its objects
(0-morphisms) are categories, 1-morphisms are functors, and 2-morphisms are
natural transformations.

__Definition.__ An $\infty$-_groupoid_ is an $\infty$-category whose
$k$-morphisms are isomorphisms for all $k$.

![Groupoid](groupoid.png "Depiction of a 3-groupoid")

This definition is a jargon-heavy way to express a simple concept. The reader is
referred instead to the image (which I can't manage to resize, sorry). The
depiction stops at 3-morphisms due to technical limitations, but an
$\infty$-groupoid would continue indefinitely.

With this definition, we have finally managed to express an object that will
serve as a good model for our equality types. Each type has the structure of an
$\infty$-groupoid by letting terms be objects and all equality proofs be higher
morphisms.

We have seemingly only defined more complicated words for the structure that we
already observed. What is helpful about this is that $\infty$-groupoids can be
understood through the lens of algebraic topology.

# Interlude: Homotopy

Recall that a _path_ from $x$ to $y$ in a topological space $X$ is
defined as a continuous function $p : [0,1] \rightarrow X$ such that $p(0) = x$
and $p(1) = y$. A _homotopy_ between paths $p$ and $q$ is a continuous
map $H : [0,1] \times [0,1] \rightarrow X$ such that $H(s, 0) = p(s)$ and
$H(s, 1) = q(s)$.

Note that it still makes sense to define a continuous mapping between
homotopies. Given two homotopies $H_1$ and $H_2$ between the same paths, we
might define some continuous function $G : [0,1] \times [0,1] \times [0,1]
\rightarrow X$ such that $G(s,t,0) = H_1(s,t)$ and $G(s,t,1) = H_1(s,t)$. It is
difficult to find a geometric intuition for $G$, but its existence proves the
same thing: $H_1$ and $H_2$ are in some sense equivalent.

In general, we define a $k$-dimensional path as a map
\[
    H : [0,1]^k \rightarrow X
\]
whose endpoints equal some $(k-1)$-dimensional paths.

In this way, a 0-dimensional path is a single point, a 1-dimensional path is a
path in the sense we have seen in this course, and a 2-dimensional path is a
homotopy.

This should look familiar. Topological spaces can be thought of as
$\infty$-groupoids whose $k$-morphisms are exactly the $k$-paths.

We can also generalize the fundamental group this same way. If $\pi_1(X,x_0)$ is
the group of equivalence classes of 1-loops at $x_0$, then $\pi_2(X,x_0)$ should
be the group of equivalence classes of 2-loops at $x_0$. In this case, to be
based at $x_0$ means that for each loop $\alpha : [0,1]^2 \rightarrow X$, we
have $\alpha(0,0)=\alpha(1,1)=x_0$. In general, we say $\pi_n(X,x_0)$ is the
group of equivalence classes of $n$-loops at $x_0$. These are called
_homotopy groups_.

# Putting it together

Now, with homotopy, we have a concrete model for our types. In homotopy type
theory, we interpret types as spaces. The judgment $a : A$ conveys that $a$ is a
_point_ in the _space_ $A$. Equality types are inhabited by
_paths_ of various dimensions in our space. Just as in standard type
theory, the type $x =_A x$ is always inhabited by the constant path at $x$.
Inverting paths gives us symmetry and composing paths gives transitivity.

Note that we are not actually defining a topology on our types. We are only
using ideas from homotopy theory to model their behavior. The idea is that we
want our types to behave like an $\infty$-groupoid, which they do if we treat
equalities as paths.

There is a close connection between homotopy groups and identity types. For a
type $A$ and term $a$, we say that $\pi_1(A,a)$ is the type $a =_A a$.
Similarly, $\pi_2(A,a)$ is $\texttt{refl}_A(a) =_{(a =_A a)}
\texttt{refl}_A(a)$, and so on.[^1]

We can recover some familiar notions from homotopy. First, given any two types,
we can consider functions $f : A \rightarrow B$. Note that we only ever consider
continuous functions, even when it is not stated.[^2]

__Definition.__ Two functions $f,g : A \rightarrow B$ are _homotopic_ if, "for
every point $x : A$ there is a path $f(x) =_B g(x)$, which varies continuously
with $x$" (definition directly from \cite{pp}). We write $f \sim g$.

This definition is morally the same as the standard construction of a map $F : A
\times [0,1] \rightarrow B$ but avoids the confusion of topologically
understanding the space $A \times [0,1]$ without a topology on $A$. The
requirement that the path vary continuously with $x$ replaces the inclusion of
the unit interval.

We can also translate the notion of homotopy equivalence:

__Definition.__ A function $f : A \rightarrow B$ is an _equivalence_ if there
exists $g : B \rightarrow A$ such that
\[
    f \circ g \sim \mathsf{id}_B \qquad\text{and}\qquad g \circ f \sim
    \mathsf{id}_A.
\]
We say that $f : A \simeq B$.[^3]

# Univalence

At this point, the cynical reader may take issue with our construction. Because
we are not actually defining a topology on our types, the only way to construct
paths is through the constant path. No identity type $x =_A y$ can have multiple
elements, making our homotopic lens relatively useless.

The solution to this is known as the Univalence Axiom. For a digestible,
non-topological treatment of univalence, the reader is referred to \cite{uni}.

First, for any two types $A$ and $B$, we can define a _universe_ type~
$\mathcal{U}$ which contains them. This allows us to consider the type $A
=_\mathcal{U} B$.[^4]

As it stands, this type is only inhabited if it is the constant path. However,
we often have types that "should" be the same. For example, for any three
types $A,B,C$, we may wish that
\[
    (A \times B) \times C =_\mathcal{U} A \times (B \times C),
\]
and in fact it would not be hard to define an equivalence between the two types.
In our current theory, equality does not hold because they are not literally the
same type: elements of the first look like $((a,b),c)$ while elements of the
second look like $(a,(b,c))$. However, it would be convenient if we could treat
these types as the same.

It is not hard to believe that there is a function
\[
    \mathsf{idtoeqv} : (A =_\mathcal{U} B) \rightarrow (A \simeq B).
\]
That is, if two types are equal then there is an equivalence between them. What
we want is a function in the other direction. This is what the Univalence Axiom
provides.

__Axiom.__ For any $A,B : \mathcal{U}$, the function $\mathsf{idtoeqv}$ is an
equivalence. Therefore,
\[
    (A =_\mathcal{U} B) \simeq (A \simeq B).
\]

This allows us to construct equalities out of equivalences. It is consistent
with our homotopic lens; it essentially states that homotopy equivalences are
paths in higher spaces.

We now have a richer homotopic structure where identity types may have multiple
unequal elements.

__Lemma.__ Assuming univalence, there exist nontrivial identity types.

_Proof._
As a simple example, consider the type $\mathsf{Bool} :=
\{\mathsf{true},\mathsf{false}\}$ as an element of $\mathcal{U}$ (sweeping some
details under the rug). We show that there are two unique inhabitants of
$\mathsf{Bool} =_\mathcal{U} \mathsf{Bool}$. One, of course, is the constant
path $\mathsf{id}_\mathsf{Bool}$.

The other is negation. The function $\mathsf{not} : \mathsf{Bool} \rightarrow
\mathsf{Bool}$ is an equivalence because it inverts itself. For every $x :
\mathsf{Bool}$, the constant path inhabits $\mathsf{not}(\mathsf{not}(x))
=_\mathsf{Bool} \mathsf{id}_\mathsf{Bool}(x)$. Therefore, $\mathsf{not} :
\mathsf{Bool} \simeq \mathsf{Bool}$. Using univalence, we can obtain an equality
$p : \mathsf{Bool} =_\mathcal{U} \mathsf{Bool}$.

Now, we wish to show that $p$ does not equal $\mathsf{id}_\mathsf{Bool}$; that
is,  $p =_{(\mathsf{Bool} =_\mathcal{U} \mathsf{Bool})}
\mathsf{id}_\mathsf{Bool}$ is uninhabited. The details of the proof involve some
additional machinery (for the full proof see \cite{pp}, Section 9.4.7), but
intuitively this should be clear. If there were such a path, then there would
have to be a path $p(\mathsf{true}) =_\mathsf{Bool}
\mathsf{id}_\mathsf{Bool}(\mathsf{true})$ which is a contradiction! Any good
definition of $\mathsf{Bool}$ would not include a path $\mathsf{true}
=_\mathsf{Bool} \mathsf{false}$.

# $\pi_1(\mathbb{S}^1)$

One natural thing to do with homotopy type theory is homotopy theory. We proved
in class that $\pi_1(\mathbb{S}^1) \cong \mathbb{Z}$. We will show a new proof
here. This one is not necessarily more straightforward, but the techniques we
use can be easily generalized to more complicated spaces and higher homotopy
groups.

Here, we give only a proof outline. For a full discussion of this proof, see
\cite{funs}.

First, we need to define $\mathbb{S}^1$ in our type theory.[^5] We define
$\mathbb{S}^1 : \mathcal{U}$ as the type freely generated by a point
$\mathsf{base} : \mathbb{S}^1$ and a path $\mathsf{loop} : \mathsf{base}
=_\mathcal{U} \mathsf{base}$. It is up to the reader to decide whether this
matches the familiar $\mathbb{S}^1$.

![Circle](s1.png "Depiction of $\mathbb{S}^1$ (from Mimram)")

Now, we wish to construct an equivalence between loops $\mathsf{base}
=_\mathcal{U} \mathsf{base}$ and $\mathbb{Z}$. It turns out, this equivalence
can't be proven directly. We need to generalize over one of the endpoints of our
loop. Then, the other side of our equivalence will be the type theoretical
analog of $\mathbb{R}$, the target of our winding map $\omega$.

![Winding map](wind.png "We can think of the winding map as loops above
$\mathbb{S}^1$ (image from HoTT book)")

We will define this target as a function $\mathsf{code} : \mathbb{S}^1
\rightarrow \mathcal{U}$. We can fully define $\mathsf{code}$ by specifying its
behavior on $\mathsf{base}$ and $\mathsf{loop}$. When it acts on
$\mathsf{loop}$, this is like the induced homomorphism
$\mathsf{code}_*$.[^6]

We want $\mathsf{code}(\mathsf{base}) := \mathbb{Z}$ (imagine driving a line
through $\mathsf{base}$ in the image). To define a target for the map on
$\mathsf{loop}$, we need a nontrivial loop on $\mathbb{Z}$. We can use the
successor function $(\cdot + 1) : \mathbb{Z} \rightarrow \mathbb{Z}$, which is
not difficult to prove an equivalence. This is where we need to use univalence
to obtain an induced path, which we will call $\mathsf{succ} : \mathbb{Z}
=_\mathcal{U} \mathbb{Z}$. This path does exactly what we want when increasing
the number of loops around the circle. We say that
$\mathsf{code}_*(\mathsf{loop}) := \mathsf{succ}$.

The rest of the proof involves defining functions $\mathsf{base} =_\mathcal{U} x
\rightarrow \mathsf{code}(x)$ and $\mathsf{code}(x) \rightarrow \mathsf{base}
=_\mathcal{U} x$, continuous with $x$. This is not trivial but does not use any
interesting machinery, so it is omitted here. The end result is an equivalence
$\mathsf{base} =_\mathcal{U} x \simeq \mathsf{code}(x)$, so in particular when
$x=\mathsf{base}$, we have $\pi_1(\mathbb{S}, \mathsf{base}) \simeq \mathbb{Z}$.
This is the result we want.

# References

- Daniel Grayson. “An introduction to univalent foundations for mathematicians”.
  In: Bulletin of the American Mathematical Society 55.4 (Mar. 2018), pp.
  427–450. URL: http://dx.doi.org/10.1090/bull/1616.

- Rune Haugseng. _Higher categories_. 2024. arXiv: 2401.14311 [math.CT]. URL:
  https: //arxiv.org/abs/2401.14311.

- Daniel R. Licata and Michael Shulman. “Calculating the Fundamental Group of
  the Circle in Homotopy Type Theory”. In: 2013 28th Annual ACM/IEEE Symposium
  on Logic in Computer Science. 2013, pp. 223–232. DOI: 10.1109/LICS.2013.28.

- Samuel Mimram. _Program = Proof_. 2020.

- The Univalent Foundations Program. _Homotopy Type Theory: Univalent
  Foundations of Mathematics_. Institute for Advanced Study:
  https://homotopytypetheory.org/book, 2013.

[^1]: This is a slight oversimplification. Each of these types has higher paths
    that we want to ignore. We do this by forcing them all to be equivalent,
    which is known as _truncation_.

[^2]: For the sake of transparency, I am not sure how to define a continuous
    function in the absence of open sets.

[^3]: This is also a slight oversimplification. This definition allows there to
    be multiple unequal inhabitants of the type $A \simeq B$. In practice, type
    theorists use any one of a number of alternative definitions ensuring a
    unique (up to homotopy) equivalence.

[^4]: We say _a_ universe and not _the_ universe to avoid Russel's
    paradox, discussed above. It would be inconsistent to allow $\mathcal{U} :
    \mathcal{U}$, but we can always define a higher universe, so that for
    example $\mathcal{U}_n : \mathcal{U}_{n+1}$. We will later see that the
    Univalence Axiom is technically a statement about a specific universe, but
    it is standard to require it of all universes.

[^5]: We also need to define $\mathbb{Z}$ but its construction is unsurprising
    and irrelevant.

[^6]: Not quite. In the literature, this is often written
    $\mathsf{ap}_\mathsf{code}$ for "action on paths." This "induced" map is
    only defined in the case of the constant path, in which case it is trivial.
    Without univalence, this is the only possible path so the map is fully
    defined.  When adding univalence as an axiom, we must verify that assuming
    the existence of such a map does not cause any inconsistencies.
