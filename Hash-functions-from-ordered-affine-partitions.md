Here, we highlight a procedure to build an [[equivocal hash function | hash function#equivocal hash function]] using affine partitions. At the moment, this construction is not explicitly reported in the literature available.

## Rough idea

In a nutshell, the idea is the following: A vector in the $n$-dimensional vector space on the field $\mathbb{Z}_2$ - that is, as an element of the vector space $\mathbb{Z}_2^n$ - can be identified by the bitstring:
$$x_1 \dots x_n$$

There are $2^n$ vectors in this space. Write $n$ as $(n-s) + s$. Clearly there are many $s \geq 0$ for which $n = (n-s) + s$, just pick one.  
An *ordered affine partition* of $\mathbb{Z}_2^n$ is a collection of $2^{s}$ [[affine subspaces]] of dimension $(n-s)$. Since there are $2^s$ such affine subspaces, we can identify each subspace with a bitstring 

$$y_1 \dots y_s.$$

Looking at cardinalities, we see that this checks out: Each $\mathbb{Z}_2^{n-s}$ has $2^(n-s)$ vectors. There are $2^s$ subspaces in our partition, and if they do not overlap (this is why we need them to be [[affine subspaces]] and not just vector subspaces!), then the total number of vectors across all affine subspaces is:

$$2^{n-s} \cdot 2^s = 2^{n-s + s} = 2^n$$

Which is as many vectors as there are in $\mathbb{Z}_2^n$, as we wanted. 

Given an ordered affine partition, we can build two functions:

```math
\begin{align*}
\mathbb{Z}_2^n &\xrightarrow{h} \mathbb{Z}_2^s\\
\mathbb{Z}_2^n \times \mathbb{Z}_2^s &\xrightarrow{h^\perp} \mathbb{Z}_2
\end{align*}
```

With the following properties:
- $h(x_1 \dots x_n) = y_1 \dots y_s$ if and only if the vector with coordinates $(x_1, \dots, x_n)$ is in the affine subspace corresponding to the bitstring $y_1 \dots y_s$.
- $h^{\perp}(x_1 \dots x_n, y_1 \dots y_s) = 1$ if and only if the vector $(x_1, \dots, x_n)$ is in the orthogonal complement of the affine subspace corresponding to the bitstring $y_1 \dots y_s$.

From this properties, we see that $h$ is the 'hashing function' which returns the subspace number a vector is mapped in. $h^{\perp}$ is what allows us to equivocate: It takes a vector $x$ and a subspace number $y$, and tells us if $x$ is in a subspace orthogonal to the one with number $y$. This orthogonality test is what we need to turn our construction into an honest [[equivocal hash function | hash function#equivocal hash function]]. Indeed:

- $\mathcal{Gen}(\mathtt{crs}) : (h, sk, p)$ 
Will be defined by just uniformly entangling all inputs, applying the unitary corresponding to $h$, and then measuring on the output register obtaining:
$$\frac{1}{\sqrt{|Y|}} \sum_{x | h(x) = y}|x\rangle |y \rangle$$
  here, the state above will be the secret key $sk$, whereas $p$ can be any predicate on the domain of $h$.
- $\mathcal{Eval}(\mathtt{crs}, x) : h$ is $h$ itself.
- $\mathcal{Equiv}(sk, b) : x$ will amount to perform [[Grover search algorithm]] on our secret key sk, and then measuring to find a preimage $x$ that satisfies the predicate $p$. $h^{\perp}(-,y)$ is the main ingredient to build the quantum oracle that makes this search possible. See [[quantum 1‐shot signatures]] for further details.

There is a very simple case of hash function that we can consider: We can set $h$ to be the function that returns the last $s$ bits of our input.
This would generate a valid ordered affine partition and we could easily define $h^\perp$ too, but it wouldn't be a 'real' hash function. As always, we want to 'scramble' the vector first, so that:
- Mapping a vector $x$ to the subspace number $x$ is in should be easy;
- Given a subspace number $y$, computing which vectors $x$ are in it should be hard (collision resistance).

The following construction achieves this by means of permutations. This has the advantage that permutations are already invertible, and so it should be easier to implement in a quantum circuit.

The idea to build $\mathbb{Z}_2^n \xrightarrow{h} \mathbb{Z}_2^s$ is as follows, inductively:
- Start with an input $x_0 = x^0_1 \dots x^0_n$. 
- 'Scramble' $x_0$ by applying an invertible matrix $M_{\epsilon}$ to the vector $(x^0_1, \dots, x^0_n)$.
- The result will be a vector  $x_1 = (x^1_1, \dots, x^1_n)$. $x^1_n$ is the first bit of the hash.
- Set $x^1_n = 0$.
- Inductive step: We have $x_j = (x^j_1, \dots, x^j_{n-j}, \underbrace{0, \dots, 0}_{j})$. 
  - If $x^j_{n-j} = 0$, 'scramble' $x_j$ by applying an invertible matrix $M_{j,0}$ to it that leaves the last $j$ bits untouched.
  - If $x^j_{n-j} = 1$, 'scramble' $x_j$ by applying another invertible matrix $M_{j,1}$ to it that leaves the last $j$ bits untouched.
- In any case, the result will be a vector 
$$x_{j+1} = (x^{j+1}\_1, \dots, x^{j+1}\_{n-j}, \underbrace{0 \dots, 0}\_{j})$$  
  $x^{j+1}_{n-j}$ is the $j$-th bit of the hash.
- Set $x^{j+1}_{n-j} = 0$.
- After $s-1$ steps, we will have a bitstring:
$$x^1_n \dots x^s_{n-s}$$
This is our hash, $h(x_0)$.

Basically, this is the same of taking the last $s$ bits of our input, but at each step we scramble the input before reading the relevant bit, as we see in the following depiction:

![Graphical depiction of the hash function](./OrderedAffinePartition.png)

As the way we scramble depends on the input itself, it should be difficult to compute preimages.


## Construction in detail

Now, we cover the construction in detail.


### Hash function $h$

First of all, to build $\mathbb{Z}_2^n \xrightarrow{h} \mathbb{Z}_2^s$ we will need the necessary matrices. From the outline above it is clear that we need one matrix for the first step and then two matrices for each length between $1$ and $s-1$.


#### Matrices

Write $`\mathbb{Z}^{< s}\_2 := \{\epsilon \} \sqcup \mathbb{Z}_2 \sqcup \dots \sqcup \mathbb{Z}_2^{s-1}`$ to denote the set of all bitstrings $y$ of length $0 \leq \ell(y)< s$ inclusive of the empty bitstring $\varepsilon$.

Build a function:

$$\mathbb{Z}_2^{< s} \to GL(n, \mathbb{Z}_2)$$ 

as follows:

- First of all, fix any random matrix $M_\epsilon$ and map $\epsilon \mapsto M_\epsilon$. There are no restrictions here, $M_\epsilon$ can be any matrix in $GL(n, \mathbb{Z}_2)$. 
- For each $1 \leq j < s$, fix two random invertible matrices $`m_{j,0}, m_{j,1} \in GL(n, \mathbb{Z}_2)`$ such that $m_{j,b}$ acts trivially on the last $j$ bits:

```math
m_{j,b} = \left(\begin{array}{c|c} \hat{m}_{j,b} & 0\\ \hline 0 & \mathbb{1}_{j} 
\end{array}\right)
```

Given a bitstring $y_1 \dots y_j$ with $j < s$, map it to $m_{j, y_j}$.

So, for example, $0101 \mapsto m_{4,1}$ whereas $110 \mapsto m_{3,0}$.

By construction, this defines a family of invertible matrices $`M_y \in GL(n, \mathbb{Z}_2)`$ indexed by $`y \in \mathbb{Z}_2^{< s}`$ such that $M_y$ acts trivially on the last $\ell(y)$ bits of its input.


#### The hash function proper

Now we are ready to build $`\mathbb{Z}_2^n \xrightarrow{h} \mathbb{Z}_2^s`$.

Write $`\pi_{j}: \mathbb{Z}_2^n \rightarrow \mathbb{Z}_2`$ for the projection onto the $j$-th bit. Write $`\zeta_{j}:\mathbb{Z}_2^n \rightarrow \mathbb{Z}_2^n`$ for the function which sets the $j$-th bit of its input to 0:

```math
\zeta_{j}(x) := \begin{cases}
x & \text{ if } \pi_j (x) = 0 \\
x \text{ XOR }\delta_{j} & \text{ if } \pi_j (x) = 1
\end{cases}
```

Where $\delta_{j}$ is the $n$-dimensional vector which is $1$ at entry $j$ and zero everywhere else.

Define the hash function $`\mathbb{Z}_2^n \xrightarrow{h} \mathbb{Z}_2^s`$ by computing the bits $`y_1\dots y_{s} = h(x_1 \dots x_n)`$ as follows, where $j=0,...,s-1$ for the inductive steps (we set $y_1...y_j \equiv \varepsilon$ for $j = 0$):

```math
\begin{align*}
u^{(0)} &:= (x_1, \dots, x_n) \\
u^{(j+1)} &:= \zeta_{n-j}\left(M_{y_1\dots y_j} u^{(j)}\right) \\
y_{j+1} &:= \pi_{n-j} \left(M_{y_1\dots y\_j} u^{(j)}\right) \\
\end{align*}
```

So, for instance, given $x_1x_2x_3$ and $s = 2$, we have:

```math
\begin{align*}
u^{(0)} &:= (x_1,x_2,x_3) \\
u^{(1)} &:= \zeta_{3}\left(M_{\epsilon} u^{(0)}\right) & y_{1} &:= \pi_{3} \left(M_{\epsilon} u^{(0)}\right) \\
u^{(2)} &:= \zeta_{2}\left(M_{y_1} u^{(0)}\right) & y_{2} &:= \pi_{2} \left(M_{y_1} u^{(j)}\right) \\
\end{align*}
```

Where $M_\epsilon, M_{y_1} \in GL(3, \mathbb{Z}\_2)$ and $M_{y_1}$ leaves the third bit untouched.

### Complement hash function $h^\perp$

Now, we focus on the complement hash function $\mathbb{Z}_2^n \times \mathbb{Z}_2^s \xrightarrow{h^\perp} \mathbb{Z}_2$. To build it, first we need to recover an affine partition from the matrices defined [above](#matrices).

An *ordered affine partition* is a partition of a vector space - in our case $\mathbb{Z}_2^n$ - made of $2^{s}$ affine subspaces. It is strongly advised to get acquainted with [[affine subspaces]] before digging further.


#### Ordered affine partitions

A $m$-dimensional affine subspace $\mathfrak{A}$ of $\mathbb{Z}_2^n$ can be defined by a pair $\mathfrak{A} = (A, \mathbf{a})$ of a full-rank $m \times n$ matrix $A$, whose rows span the underlying linear subspace, and an origin $\mathbf{a}$ that is a vector of $\mathbb{Z}_2^n$.
In particular, we can consider the standard $m$-dimensional linear subspace of $\mathbb{Z}_2^n$:

```math
\mathfrak{S}_{m} = \left(
\left(\begin{array}{cccccc}
1 & \dots & 0 & 0 & \dots & 0\\
\vdots & \ddots & \vdots & \vdots & \ddots & \vdots\\
0 & \dots & 1 & 0 & \dots & 0
\end{array}\right),
\left(\begin{array}{c}0 \\ \vdots \\ 0\end{array}\right)
\right)
```

This is nothing more than the usual vector subspace spanned by the first $m$ basis vectors of $\mathbb{Z}_2^n$, seen as an affine space where the origin trivially coincides with the zero vector.

Again,f or $j=1,...,n$, write $\delta_{j}$ for the $n$-dimensional vector which is $1$ at entry $j$ and zero everywhere else.

Given a family $`\left(M_y\right)_{y \in \mathbb{Z}_2^{< s}}`$, the corresponding ordered affine partition 
$`\left( \mathfrak{A}_{y} \right)_{y \in \mathbb{Z}_2^{s}}`$ 
is defined by a function mapping each $`y_1 \dots y_s \mapsto \mathfrak{A}_{y_1 \dots y_s}`$; this function is defined inductively, where $j=s,...,1$ for the inductive cases (we set $y_1...y_j \equiv \varepsilon$ for $j = 0$):

```math
\begin{align*}
\mathfrak{A}_{y_1 \dots y_s}^{(s)} &:= \mathfrak{S}_{n-s}\\
\mathfrak{A}_{y_1 \dots y_s}^{(j-1)} &:=
M_{y_1...y_{j-1}}^{-1} \left(
\mathfrak{A}_{y_1 \dots y_s}^{(j)} + y_{j}\delta_{n - j +1}
\right)\\
\mathfrak{A}_{y_1 \dots y_s} &:= \mathfrak{A}_{y_1 \dots y_s}^{(0)}
\end{align*}
```

It remains to check that $`\left( \mathfrak{A}_{y} \right)_{y \in \mathbb{Z}_2^{s}}`$ is indeed an ordered affine partition. See [[here | proofs around affine space partitions#proof that our procedure defines a valid partition]] for details.

#### The complement hash function proper

Define the complement hash function $`\mathbb{Z}_2^n \times \mathbb{Z}_2^{s} \xrightarrow{h^\perp} \mathbb{Z}_2`$ on $x_1 \dots x_n$ and $y_1 \dots y_s$ by computing $`\mathfrak{A}_{y_1 \dots y_s} = (A_{y_1 \dots y_s}, \textbf{a})`$ as above and then testing orthogonality between $x = (x_1, \dots, x_n)$ and the generators of the underlying linear space: 

```math
h^\perp(x_1 \dots x_n, y_1 \dots y_s) := \begin{cases}
1 & \text{ if } A_{ y_1 \dots y_s} x = 0 \\
0 & \text{ otherwise}
\end{cases}
```

Above, $A_{ y_1 \dots y_s} x$ is matrix-vector multiplication, and we are checking that the result is the zero vector. This is equivalent to the inner product of the vector $(x_1, \dots, x_n)$ with each row of $A_{ y_1 \dots y_s}$ being the 0 vector, which is the statement of orthogonality of $(x_1, \dots, x_n)$ to the linear subspace spanned by the rows of $A_{ y_1 \dots y_s}$:

```math
\left(\begin{array}{c}0\\ \vdots \\ 0 \end{array}\right)
= \left(\begin{array}{c}
r_1 \\ \vdots \\ r_m
\end{array}\right) x
= \left(\begin{array}{cccccc}
r_1^1 & & \dots & & r_1^n \\
\vdots & & \ddots & & \vdots \\
r_m^1 & & \dots & & r_m^n
\end{array}\right)
\left(\begin{array}{c}
x_1 \\ \vdots \\ x_n
\end{array}\right)
= \left(\begin{array}{c}
\sum_{j} r^j_1 x_j \\ \vdots \\ \sum_j r^j_m  x_j
\end{array}\right)
```

## Properties

Here we investigate the properties of the equivocating hash functions we just defined.

### Consistency properties

Recall that we require the functions:

```math
\begin{align*}
\mathbb{Z}_2^n &\xrightarrow{h} \mathbb{Z}_2^s\\
\mathbb{Z}_2^n \times \mathbb{Z}_2^s &\xrightarrow{h^\perp} \mathbb{Z}_2
\end{align*}
```

To satisfy the following properties:
1. $h(x_1 \dots x_n) = y_1 \dots y_s$ if and only if the vector with coordinates $(x_1, \dots, x_n)$ is in the affine subspace corresponding to the bitstring $y_1 \dots y_s$.
2. $h^{\perp}(x_1 \dots x_n, y_1 \dots y_s) = 1$ if and only if the vector $(x_1, \dots, x_n)$ is in the orthogonal complement of the affine subspace corresponding to the bitstring $y_1 \dots y_s$.

Property 2 holds naturally by the definition of $h^{\perp}$, which is spelled out in the [dedicated section](#the-complement-hash-function-proper). As for the proof of property 1, see [[here | Proofs around affine space partitions#proof of property 1 of the hash function]].


### Cryptographic properties

These need to be verified, but it is not difficult to see that if an attacker knows the matrices $`\left(M_y\right)_{y \in \mathbb{Z}_2^{< s}}`$, then he can compute the corresponding ordered partition $`\left( \mathfrak{A}_{y} \right)_{y \in \mathbb{Z}_2^{s}}`$ and hence $h^{\perp}$, from which it is possible to find arbitrary preimages.

To ensure collusion-resistance then, it is important to implement $h$ and $h^{\perp}$ in an obfuscated way. This is the subject of current research.