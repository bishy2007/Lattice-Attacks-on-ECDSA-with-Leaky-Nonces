Prerequisites
-----
Things that you may want to understand before reading further:
- Basic Group Theory
- Congruences
- Modular Inverses
- Euclidean Algorithm
- Extended Euclidean Algorithm
- Chinese Remainder Theorem
- Multiplicative Groups
- Finite Fields, particularly $F_p$.
- Fermat's Little Theorem

Elliptic Curves over Finite Fields
----------------------------------
What is an elliptic curve? An elliptic curve is a smooth cubic curve with an identity point; it is commonly written in the form $y^2 = x^3 + ax + b$, where we also have that the expression $4a^3 + 27b^2$ is not equal to 0. \
\
We are particularly interested in defining elliptic curves of form $E: y^2 = x^3 + ax + b$ over a finite field $F_p$, where $a$ and $b$ belong to $F_p$, and we are considering set of $(x,y)$ coordinate pairs which belong to $F_p$ x $F_p$, plus the identity point, which is the special "point at infinity".\
\
Instead of a smooth, continuous line, since out elliptic curve is defined on $F_p$, the curve is a finite collection of $(x,y)$ pairs such that the equation holds on both sides$\pmod{p}$.\
\
For any point $P = (x,y)$ on the curve, we have an additive inverse $-P = (x, -y\pmod{p})$. Now we know that point $-P$ is always on the curve, because $(-y)^2 = y^2\pmod{p}$. This is a result of vertical symmetry.\
\
The point at infinity, which we will label $\ell$, has no $(x,y)$ coordinate in $F_p^2$, infact it is appended to the set and acts as the identity element described by $P+\ell = P$, which serves as the resuslt when a vertical line connects $P$ and $-P$, so essentially $\ell$ is a single, actual point in the projective plane where all vertical liens meet. (we will describe point addition in a second).\
\
Having seen traces of inverses and an identity element, it's important to understand how the point addition opetaion works, and a look at how point doubling operates and how exactly it is a direct derivation from point addition. It is quite easy to see now how a finite elliptic curve over $F_p$ forms a group, particularly a finite abelian group.

Elliptic Curve Group Operations
-------------------------------
Geometrically speaking, point addition between points consists of starting at a point $P$ and just shooting a line through points $Q$. Due to the curve's equation containing a cubic term, any non-vertical line that hits the curve twice is guaranteed to intersect at one and only one other point, let's label this point $I'$. Then we drop from $I'$ to its mirror point across the x-axis, $I$, by vertical symmetry this mirrored image is guaranteed to be on the curve too. And thus the reflected point is defined as $I=P+Q$.\
\
There are 2 main ways to see why the addition is defined in such a way that makes the reflection necessary. When considering the elliptic curve as a group, we are able to look at properties of the identity element but also of associativity. For demonstrative purposes, we'll just consider why the identity fails without the flip: consider the case in addition where $Q = \ell$. Then $P + \ell = I'$, ignoring reflection, where $I' = -P$ by the definition of point addition, which is incorrect. \
\
Now, consider points $P$ and $Q$, we looked at cases where $Q = -P$ or where either is the identity element and we conduct $P+Q$. Now, for points $P=(x_1,y_1)$ and $Q=(x_2,y_2)$, let's look at the algorithmic approach for point addition ($x_1 \neq x_2$) and point doubling ($x_1=x_2$, $y_1 \neq 0$).\
\
Point addition:
- $(y_2 - y_1)(x_2 - x_1)^{-1}\pmod{p} = \lambda$ gives us the slope.
- It follows that $y_3 = \lambda(x_1-x_3)-y_1\pmod{p}$ and $x_3 = \lambda^2-x_1-x_2\pmod{p}$. 
- After substituting the straight line equation into the elliptic curve equation, rearranging and comparing to cubic $(x-x_1)(x-x_2)(x-x_3)$ as both cubics share the same roots, we are able to derive $x_3$. 
- Solving the straight line equation and reflecting the y (multiplying by -1) produces $y_3$.\

Point doubling:
- Firstly, if $y_1 = 0$, we have that $P = -P$, and so $P+Q = \ell$.
- Imagine Q and P being distinct, with a line passing through both points, intuitivey, as Q approaches P, we produce a tangent at P.
- Differentiate the elliptic curve and rearrange to obtain $\lambda = (3x_1^2 + a)(2y_1)^{-1}$.
- Once lambda is obtained, we find $(x_3,y_3)$ in the exact same way as above.\

Clearly we have closure, an identity and inverses for points on the elliptic curve. To form a group, we need to show associativity, and to conclude that the curve produces an abelian group, we will need to show commutativity. Geometrically speaking, commutativity of point addition is immediate, as a straight line passing through $Q$ and $P$ is the exact same as the straight line passting through $P$ and $Q$, hence they strike the same point $I'$ on the curve. Let us show associativity:\
\
$(P + Q) + S = P + (Q + S)$:
- We will follow a geometric proof.
- Construct $L_1$: line through points $P$, $Q$ and $P+Q$ and $M_1$: line through points $Q$, $S$ and $Q+S$.
- Construct $M_2$: vertical line through points $P+Q$, $-(P+Q)$ and $\ell$ and $L_2$: vertical line through points $Q+S$, $-(Q+S)$ and $\ell$.
- Construct $L_3$: line through $P+Q$, $S$ and $-((P+Q)+S)$ and $M_3$: line through $P$, $Q+S$ and $-(P + (Q+S))$.
- Now, we form cubics, $L_1L_2L_3=0$ and $M_1M_2M_3=0$, and we count intersections, which, by Bezout's lemma, two cubics must intersect at 9 points.
- Both cubics pass through $P$, $Q$, $S$, $P+Q$, $-(P+Q)$, $Q+S$, $-(Q+S)$ and $\ell$. Which is a count of 8 points on the elliptic curve.
- The Cayley-Bacharach theorem states that if 2 cubic curves pass through 8 points on an elliptic curve, they must also share the 9th intersection point on that elliptic curve.
- The 9th points being $-((P+Q)+S)$ and $-(P + (Q+S))$, allowing us to deduce that $(P+Q)+S = P + (Q+S)$, completing our proof.

This concludes that our elliptic curve is a group under point addition. Infact, by showing that the operation is commutative, we have also shown that it is a finite abelian group.\
\
Finally, we also may be concerned with the notion of scalar multiplication.\
\
A scalar multiplication $kP$ means adding a point $P$ to itself k times, where k is a positive integer and $P$ is a point on the elliptic curve. One note to make, is that naiive, repeated addition is computationally intractable for cryptographic-sized scalars (very large k), which could take up to $10^{77}$ operations for such numbers; instead, we use the Double-and-Add Algorithm.\
\
Double-and-Add Algorithm:
- Write k in binary, and iterating through its bits from left to right.
- Start with accumulator $R = \ell$.
- If bit = 1: double $R$ then add $P$ to $R$.
- If bit = 0: double $R$.

This gives us a $O(\log_2k)$ solution, which is a tractable solution to calculating scalar multiples.

We may also now denote the general elliptic curve group on $F_p$ as $E(F_p)$.

Point Order and Cyclic Subgroups
--------------------------------
$E(F_p)$ is finite, hence repeatedly adding point $P$ to itself must eventually loop around and hit the identity element $\ell$. Hence, we can bring in the notion of the order of a point $P$, but also the cyclic subgroup generated by $P$.\
\
The order of a point $P$ is the smallest positive intger n, such that $nP = \ell$.The existence of an order comes directly from the pigenhole principle: consider $iP$ for positive integer i, eventually there is $1 \leq i \lt j$, such that $jP=iP$. Hence, We have that $(j-i)P = \ell$, proving existence. As a direct result of this, we have that $kP = (k\pmod{n})P$.\
\
Therefore, $<P>\ =\set{\ell, P, 2P,... , (n-1)P}$ is the cyclic subgroup generated by point $P$. I will also introduce the cofactor of the cyclic subgroup and its significance in ECDSA shortly.

The Elliptic-Curve Discrete Logarithm Problem
---------------------------------------------
ECDSA Key Generation, Signing and Verification
----------------------------------------------
Nonce Reuse and Partial Nonce Leakage
-------------------------------------

