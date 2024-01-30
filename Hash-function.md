In its most general form, a *hash function* is a function mapping data of arbitrary size to a fixed size. Expressing data as bits, this means that any hash function can be written as:

$$\bigsqcup_{i} \mathbb{Z}^i \xrightarrow{h} \mathbb{Z}^d$$

for some fixed $d$. For cryptographic purposes, this is not particularly interesting. Indeed, if the data we care about is bound to be smaller than $\mathbb{Z}^d$, we could simply use the identity as our hash function. To be cryptographically interesting, a hash function needs to satisfy one or more of the properties below:

**Collision-resistance:** Given a hash function $h$ and a $x$ in its domain, it is computationally hard to find another $x'$ such that $h(x) = h(x')$.


- **Preimage resistance:** Given a hash function $h$ and a $y$ in its codomain, it is difficult to find an x in the domain of $h$ such that h(x) = y.
- **Second-preimage resistance:** Given a hash function $h$ and a $x$ in its domain, it is difficult to find a second input $x′ \neq x$ such that $h(x) = h(x′)$.
- **Collision resistance:** Given a hash function $h$, it is difficult to find inputs $x′ \neq x$ such that $h(x) = h(x′)$.

It is easy to see that the third condition implies the second: If it's difficult to find *any* $x \neq x'$ such that $h(x) = h(x')$, it is also difficult to find them when we fix a particular $x$ beforehand. Second-preimage resistance implies preimage resistance, but only in some circumstances (see [here](https://en.wikipedia.org/wiki/Preimage_attack) for details). In general, we are interested in collision resistance, which is the stronger property of the three. A collision resistant hash function is often called a *cryptographic hash function*

### Building hash functions

Building hash function is probably more of an art than a science. Indeed, the majority of hash functions in use today are not proved to satisfy the properties above: It is simply universally deemed difficult to crack them, and the usual design process involves a mix of heuristics plus breaking competitions/bounties to stress test the design.

## Chameleon hash functions

By definition, the deal about hash functions is that they are difficult to invert. A Chameleon hash function is a weird object that allows whoever has a secret key to be able to find preimages. A Chameleon hash function is composed of the following functions:

- $\mathcal{Gen}(\mathtt{crs}) : (h, sk)$ Takes as input a common reference string $\mathtt{crs}$ and outputs a hash value $h$ together with a secret key $sk$;
- $\mathcal{Eval}(\mathtt{crs}, x, r) : h$ Takes as input a common reference string $\mathtt{crs}$, an input $x$ and randomness $r$ and
outputs a hash $h$;
- $\mathcal{Inv}(sk , x) : r$ Takes as input a secret key $sk$ and an $x$ and outputs randomness $r$.

We want these functions to satisfy the following correctness postulate: 

**Correctness:** If $(h, sk ) \leftarrow \mathcal{Gen}(\mathtt{crs})$ then for any input $x$ we have $\mathcal{Eval}(\mathtt{crs}, x, \mathcal{Inv}(sk , x)) = h$.

The idea is this: With $\mathcal{Gen}$, a party can generate a hash and a secret key. At the moment, the hash is not really the 'hash of something', as no input data to hash has been provided. 

If some other party provides the common reference string, an input $x$ and some random data $r$, they can use $\mathcal{Eval}$ to compute a hash. In general, we want it to be very hard for a party without the secret key to be able to 'fine-tune' $r$ so that the computed hash $\mathcal{Eval}(\mathtt{crs}, x, r)$ is equal to the one computed using $\mathcal{Gen}(\mathtt{crs})$ in the previous step.

On the other hand, we want that if a party holds the secret key $sk$, they can use it in $\mathcal{Inv}(sk , x)$ to compute the needed randomness $r$ so that $\mathcal{Eval}(\mathtt{crs}, x, r)$  returns the hash previously computed by $\mathcal{Gen}(\mathtt{crs})$. Essentially, having the secret key allows to fine-tune the randomness $r$.



## External resources
https://en.wikipedia.org/wiki/Hash_function
https://en.wikipedia.org/wiki/Preimage_attack