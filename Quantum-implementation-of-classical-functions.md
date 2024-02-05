The purpose of this page is to give a cursory understanding of how any classical function can be implemented in a quantum computer.


## Setting the stage

Denote with $\mathbb{Z}_2$ the states a bit can be in - 0 or 1. A classical function $f$ from bitstrings of length $m$ to bitstrings of length $n$ has type:

$$f: \mathbb{Z}_2^m \to \mathbb{Z}_2^n$$

How do we implement this function in a quantum circuit? There are two problems at hand here:

1. Any classical function can be classically implemented by using only NAND gates<sup>[[WNL]](#WNL)</sup>. So if we have a way to implement NAND in a quantum computer, we're done.
2. Quantum computing is reversible, so every classical function $f$ must be implemented as a unitary matrix $U_f$.


### Addressing point 2

Looking at the sizes of domain and codomain of a classical function, we see that we already have a problem: If $f:\mathbb{Z}_2^m \to \mathbb{Z}_2^n$ and $m \neq n$, we have to be clever about how to write this so that the result is a unitary matrix. The main idea is considering $U_f$ to have type:
$$U_f: \mathbb{C}^{n+m} \to \mathbb{C}^{n+m}$$

Moreover, since we're moving from the discreteness of $\mathbb{Z}_2$ to the continuum of $\mathbb{C}^2$, we need to define the behavior of $U_f$ not just on base vectors, but also on their superpositions. We do so by requiring that:

$$\sum_{b_i \in \mathbb{Z}\_2}| b_0, \dots, b_{m-1}, \underbrace{0, \dots, 0}\_{n} \rangle \mapsto \sum_{b_i \in \mathbb{Z}\_2} | b_0, \dots, b_{m-1}, f(b_0, \dots, b_{m-1}) \rangle$$

That is, we split the input into a registry of $m$ bits concatenated with a registry of $n$ bits. We require that if we set the bits of the second registry to $0$, and the first registry to a superposition of all possible inputs, then this gets mapped to a superposition where the second registry has been filled with the output related to the corresponding input.


### Addressing point 1

Now that we have the general shape of the unitary $U_f$ corresponding to $f$, we need to find an implementation. To do this, we need to find the unitary $U_{\text{NAND}}$ corresponding to a NAND gate. NAND can be obtained by composing AND and NOT gates, so if we can represent these gates as quantum gates, we are done.

NOT is an invertible classical function, and can be easily implemented in the quantum world. The quantum gate we need is called 'Pauli X matrix'<sup>[[WQLG]](#WQLG)</sup> and is a unitary $X: \mathbb{C}^2 \to \mathbb{C}^2$ which applies a $\pi$ phase shift around the $Z$ axis. It is trivial to see that $X$ is a unitary matrix by looking at how it acts on basis vectors:
$$| 0 \rangle \mapsto | 1 \rangle \qquad | 1 \rangle \mapsto | 0 \rangle$$

As for the AND gate, the quantum equivalent is called *Toffoli gate*<sup>[[WQLG]](#WQLG)</sup>. According to what we said above, since AND has 2-bit inputs and 1-bit outputs, the Toffoli gate will have type $T: \mathbb{C}^3 \to \mathbb{C}^3$. It is defined to act on the basis states as follows:

$$| a, b, c \rangle \mapsto |a, b, c \text{ XOR } (a \text{ AND } b) \rangle$$

Fiddling a bit, one can see that this indeed defines a unitary process. Moreover, it is easy to see that:

$$| a, b, 0 \rangle \mapsto |a, b, a \text{ AND } b \rangle$$

So Toffoli implements an AND gate between $a$ and $b$ when the third output is set to $|0\rangle$, as we wanted.

We can compose these two gates by first applying Toffoli and then a X Pauli matrix on its third register. The result is a composition of unitaries and hence a unitary, which effectively implements a NAND gate. 

From this, implementing any classical $f$ is just a tedious matter of writing it in terms of parallel and sequential compositions of NAND gates, and then applying the definitions.


## Complexity considerations

Whereas the X gate is cheap, the Toffoli gate is expensive to run. Hence, even if what has been written above provides a universal solution to implement any classical function in a quantum circuit, it is by far not the computationally cheapest one. A bespoke implementation tailored around a particular $f$ will almost certainly lead to better results in terms of computational resources used.


## External resources

<span id="WNL">[WNL]:</span> [Wikipedia: NAND Logic](https://en.wikipedia.org/wiki/NAND_logic)

<span id="WQLG">[WQLG]:</span>: [Wikipedia: Quantum logic gates](https://en.wikipedia.org/wiki/Quantum_logic_gate)