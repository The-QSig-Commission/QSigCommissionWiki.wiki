In its most general form, a *hash function* is a function mapping data of arbitrary size to a fixed size<sup>[[WHF]](#WHF)</sup>. Expressing data as bits, this means that any hash function can be written as:

$$\bigsqcup_{i} \mathbb{Z}_2^i \xrightarrow{h} \mathbb{Z}_2^d$$

for some fixed $d$.


### Cryptographic properties

For cryptographic purposes, this is not particularly interesting. Indeed, if the data we care about is bound to be smaller than $\mathbb{Z}_2^d$, we could simply use the identity as our hash function. To be cryptographically interesting, a hash function needs to satisfy one or more of the properties below<sup>[[WPA]](#WPA)</sup>:

- **Preimage resistance:** Given a hash function $h: X \to Y$ and a $y \in Y$, it is difficult to find an $x \in X$ such that h(x) = y.
- **Second-preimage resistance:** Given a hash function $h: X \to Y$ and a $x \in X$, it is difficult to find a second input $x′ \in X, x' \neq x$ such that $h(x) = h(x′)$.
- **Collision resistance:** Given a hash function $h: X \to Y$, it is difficult to find inputs $x′ \neq x \in X$ such that $h(x) = h(x′)$.

It is easy to see that the third condition implies the second: If it's difficult to find *any* $x \neq x'$ such that $h(x) = h(x')$, it is also difficult to find them when we fix a particular $x$ beforehand. Second-preimage resistance implies preimage resistance, but only in some circumstances<sup>[[WPA]](#WPA)</sup>. In general, we are interested in collision resistance, which is the stronger property of the three. A collision resistant hash function is often called a *cryptographic hash function*

Another interesting property, which will be very useful later on, is the following<sup>[[AGKZ]](#AGKZ)</sup>:

- **Non-equivocation:** given a hash function $h: X \to Y$, $y \in Y$ and some predicate $p: Y \to \mathbb{Z}_2$, it is difficult, given a bit $b$, to find a $x \in X$ such that $h(x) = y$ and $p(x) = b$.

Notice that, classically, collision resistance implies non-equivocation. Given an equivocating hash function, by selecting $b = 0$ and then $b = 1$, any party can efficiently compute $x, x'$ such that $h(x) = h(x') = y$. Since $p(x) = 0$ and $p(x') = 1$, $x \neq x'$ and so one finds a collision.


### Building hash functions

Building hash function is probably more of an art than a science. Indeed, the majority of hash functions in use today are not proved to satisfy the properties above: It is simply universally deemed difficult to crack them, and the usual design process involves a mix of heuristics plus breaking competitions/bounties to stress test the design.


## Equivocal hash functions

By definition, the deal about hash functions is that they are difficult to invert. An equivocal hash function is a weird object that allows whoever has a secret key to be able to find a preimage *after* having computed a hash. An equivocal hash function is composed of the following functions<sup>[[AGKZ]](#AGKZ)</sup>:

- $\mathcal{Gen}(\mathtt{crs}) : (h, sk, p)$ Takes as input a common reference string $\mathtt{crs}$ and outputs a hash value $h$ together with a secret key $sk$ and a predicate $p: \mathbb{Z}_2^i \xrightarrow{h} \mathbb{Z}_2$;
- $\mathcal{Eval}(\mathtt{crs}, x) : h$ Takes as input a common reference string $\mathtt{crs}$ and an input $x$, and outputs a hash $h$;
- $\mathcal{Equiv}(sk, b) : x$ Takes as input a secret key $sk$ and a bit $b$ and outputs preimage $x$.

We want these functions to satisfy the following correctness postulate: 

- **Correctness:** If $(h, sk, p) \leftarrow \mathcal{Gen}(\mathtt{crs})$, then for any bit $b$ we have $\mathcal{Eval}(\mathtt{crs}, \mathcal{Equiv}(sk, b)) = h$ and $p(\mathcal{Equiv}(sk, b)) = b$.

The idea is this: $\mathcal{Eval}$ is just a standard hash function: having set a common reference string, it hashes any input $x$. $\mathcal{Gen}$ and $\mathcal{Equiv}$ instead allow to equivocate. In particular, $\mathcal{Gen}$ allows to compute a predicate, a hash (which at the moment 'hashes to nothing' since we still do not have a preimage for it) and a secret key.

With the secret key, we are able to compute a posteriori a preimage of $h$ that satisfies the predicate $p$ by using $\mathcal{Equiv}$ (which stands for 'equivocate').

We build one of such equivocal hash functions using [[ordered affine partitions|hash functions from ordered affine partitions]].

### Equivocation vs collision resistance

Albeit counterintuitive, an equivocal hash function *can* be collision-resistant. We already proved in [Cryptographic properties](cryptographic-properties) that this is impossible classically, as equivocation implies finding collisions by using the same secret key on different bits.

In the quantum world, this is not true anymore: Indeed, if the secret key gets *destroyed* after being used - for example by means of a destructive measurement - then the same key can be used *only* on one bit. This idea lies at the core of the Quantum 1-Shot Signature technology.


## Chameleon hash functions

A variation upon the topic of equivocating hash functions are Chameleon hash functions. They are defined as follows<sup>[[AGKZ]](#AGKZ)</sup>:

- $\mathcal{Gen}(\mathtt{crs}) : (h, sk)$ Takes as input a common reference string $\mathtt{crs}$ and outputs a hash value $h$ together with a secret key $sk$;
- $\mathcal{Eval}(\mathtt{crs}, x, r) : h$ Takes as input a common reference string $\mathtt{crs}$, an input $x$ and randomness $r$ and
outputs a hash $h$;
- $\mathcal{Inv}(sk , x) : r$ Takes as input a secret key $sk$ and an $x$ and outputs randomness $r$.

Again, we want these functions to satisfy the following correctness postulate: 

- **Correctness:** If $(h, sk ) \leftarrow \mathcal{Gen}(\mathtt{crs})$ then for any input $x$ we have $\mathcal{Eval}(\mathtt{crs}, x, \mathcal{Inv}(sk , x)) = h$.

The idea is this: Once again, $\mathcal{Eval}$ is just a standard hash function: once initialized with a common reference string, it takes an input plus some randomness and it produces a hash. In general, we want it to be computationally very hard for a party without the secret key to be able to 'fine-tune' $r$ so that computing $\mathcal{Eval}(\mathtt{crs}, x, r)$ is equal to a predetermined value.

As for equivocal hash functions, there is a loophole. Using $\mathcal{Gen}$, a party can efficiently generate a hash and a secret key. Again, the hash is not really the 'hash of something', as no preimage to the hash is known at this stage.
If a party holds the secret key $sk$, they can use it in $\mathcal{Inv}(sk , x)$ to efficiently compute the needed randomness $r$ so that $\mathcal{Eval}(\mathtt{crs}, x, r)$ returns the hash previously computed by $\mathcal{Gen}(\mathtt{crs})$. Essentially, having the secret key allows to fine-tune the randomness $r$ to hash any message to a target value *a-posteriori*.

As for equivocal hash functions, chameleon hash functions can be collision-resistant only in the quantum case. In the classical case, one can simply use $\mathcal{Inv}$ with the same secret key on different inputs to compute many different preimages to the same hash. Once again, if the secret key is non-reusable, then the two properties are not in contradiction.


### Conenctions between chameleon and equivocal hashing

Essentially, it has been proven in [2] that collision-resistant chameleon hash functions exist if and only if collision-resistant equivocal hash functions do. It is a simple exercise to show this, and it involves building a chameleon hash function given a equivocal hash function, and vice-versa.


## External resources

<b id="WHF">[WHF]:</b> [Wikipedia: Hash function](https://en.wikipedia.org/wiki/Hash_function)

<b id="WPA">[WPA]:</b> [Wikipedia: Preimage attack](https://en.wikipedia.org/wiki/Preimage_attack)

<b id="AGKZ">[AGKZ]:</b> [Amos, Georgiou, Kiayias, Zhandry - One-shot Signatures and Applications to Hybrid
Quantum/Classical Authentication](https://eprint.iacr.org/2020/107)