In a nutshell, Quantum 1-Shot Signatures - abbreviated Q1Ss - are signature schemes that can be used only once, that is, given Alice and Bob, Alice wants Bob to:

- Sign a message;
- Make sure that Bob cannot sign any other message using the same private key.


## Preliminary considerations

Classically, this is is not possible unless Alice and Bob share some sort of state, for the simple fact that information can be copied: If Bob has a private key to sign some message, he can use the same key to sign any message he wants. 

If Alice and Bob share some state, then something akin to Q1Ss is possible. For instance, we could devise a scheme where Bob needs to trigger some function in a smart contract to sign, which then 'locks' and is not usable twice.

Clearly, this just hides the real problem under the rug: Now Alice and Bob have to rely on some infrastructure (in the previous example a blockchain) that they trust. The same limitations will kick in once we focus on how to build such infrastructure.


### Quantum world, naive approach

In the quantum world, things can improve: Bob could use a 'quantum key' to sign the message, with the key self-destroying after use.

The problem of this is that, in general, it will be very difficult for Alice to tell if Bob is really using a 'self-destroying quantum key' or he's just pretending to do so. 

This is especially problemating in a setup where we want Alice to have access only to classical resources.


### Quantum world, smart approach

Again, we can do better by following this protocol:

1. Bob computes some [[hash value | Hash function]] $y$ before receiving a message to sign.
2. In doing so, Bob stores a quantum state that is the superposition of all the possible preimages hashing to the value $y$.
3. The value $y$ is classical, and can be copied around. Bob broadcasts it to any interested parties, which observe it.
4. At this point, Bob receives a message $m$ to sign. 
5. Bob searches for a preimage of $y$ in the form $m || r$, where $||$ represents string concatenation and $r$ represents some random bits. Effectively, Bob is searching for the 'right' random bits to append to $m$ to produce the hash $y$.
6. In the quantum world, this search is implemented by using [[Grover search Algorithm]].
7. Bob then measures the result and reads the string $m || r$. In doing so, he destroys the state stored at point 2, and cannot use it again to sign another message.
8. Bob broadcasts the triple $(m,r,y)$ which is the signature of the message $m$. This signature can now be classically verified.

As we will clarify later, point 1 is itself the outcome of a quantum measurement, which is a random process. This is crucial, as it ensures that Bob cannot simply prepare the state at point 2. multiple times. This would defeat the entire purpose of the construction as it would allow Bob to sign different messages by applyign the steps above to different stored states. Indeed, by just having observed $y$ before requiring Bob to sign a message is enough to be sure that the signature cannot be repeated at will.

Most notably, all parties involved in this setup with the exception of Bob only have access to classical computation.


### Quantum world, smarter approach

What we did in the last section amounts to implementing a quantum version of a [[chameleon hash function | Hash Function#Chameleon Hash Functions]]. Since [[chameleon hash functions can be built from collision-resistant equivocal hash functions | Hash Function#Conenctions between chameleon and equivocal hashing]], we can give a different version of the same scheme, which is easier to build. We can use this version as primitive to then build the scheme showcased above.

1. Bob fixes a hash function and a predicate $Q$ on its domain. A valid predicate can be, for instance, 'the first byte of the string to be hashed is 0'.
2. Bob computes some [[hash value | Hash function]] $y$ before receiving a message to sign.
3. In doing so, Bob stores a quantum state that is the superposition of all the possible preimages hashing to the value $y$.
4. The value $y$ is classical, and can be copied around. Bob broadcasts it to any interested parties, which observe it.
5. At this point, Bob receives a truth value (true or false).
6. If Bob receives true, he searches for a preimage of $y$ that satisfies the predicate P.Otherwise, he searches for a preimage that does not satisfy the predicate P. In our example, he may search for a preimage of $y$ which either has or has not its first bit equal to 0.
7. In the quantum world, this search is again implemented by using [[Grover search algorithm]].
8.  Bob then measures the result and obtains one of such preimage strings, $x$. In doing so, he destroys the state stored in point 3, and cannot use it again to sign another message.
9.  Bob broadcasts the couple $(x,y)$.

The rough idea of how to use this scheme to get to the one in the [previous section](#quantum-world-smart-approach) is that our predicate can be arbitrarily complicated. It could be something such as 'the first bit of the string 0, the second is 1, ...'. In general, one sees that we can encode the 'message' to sign as a predicate, for instance by asking that the first part of the input string corresponds to our message.


## In-depth explanation

Now we give a more detailed explanation of how the scheme works. We will be implementing the scheme detailed in [the previous section](#quantum-world-smarter-approach).

Fist of all, for practical reasons, it is easier to work with functions that do not accept hashes of arbitrary lenght, but are capped. So we need a hash function:

$$\bigsqcup_{i \leq n} \mathbb{Z}_2^i \xrightarrow{h} \mathbb{Z}_2^d$$

Where $d$ is the target length of our hashes. Since we can represent a string of length $i \leq n$ as a string of length $n$ with padded $0$s on the left, we can further simplify and just set:

$$\mathbb{Z}_2^n \xrightarrow{h} \mathbb{Z}_2^d$$

We require this function to be entirely classical. As we detailed in [], it is possible to get a unitary $U_h$ that implements $h$ in the quantum world. Notably, whereas $h$ only acts on classical values, $U_h$ is defined also on superpositions.

Now we prepare the state:

$$\frac{1}{\sqrt{|\mathbb{Z}^n_2|}} \sum_{x \in \mathbb{Z}^n_2}|x,\underbrace{0, \dots, 0}_{d} \rangle = \frac{1}{\sqrt{|\mathbb{Z}^n_2|}} \sum_{x \in \mathbb{Z}^n_2}|x \rangle |\underbrace{0, \dots, 0}_{d} \rangle$$

That is a uniform superposition of all the elements in $\mathbb{Z}^n_2$ plus some $d$ extra zeroes. Applying $U_f$, we get:

$$\frac{1}{\sqrt{|\mathbb{Z}^n_2|}} \sum_{x \in \mathbb{Z}^n_2}|x\rangle |h(x) \rangle$$

Measuring on the second registry, this state becomes:

$$\frac{1}{\sqrt{P}} \sum_{x \in P}|x\rangle |y \rangle$$

Where $P$ is the set of the preimages of $P$. This is where the choice of $h$ becomes important.