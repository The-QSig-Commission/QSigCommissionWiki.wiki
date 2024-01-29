> Notice: All the images used in this page are from the sources listed at the end of the page, under [External Resources](#external-resources).

Grover's Algorithm is of fundamental importance in constructing Quantum 1-Shot Signatures. In this page we provide a simple explanation.

## Idea

Suppose we have a set of $N$ entries, and that we want to fine an entry that satisfies some property (search query). Classically, we should look at the entries one by one. In particular, if only one entry satisfies our query, we need $\frac{N}{2}$ steps, on average, to find it. In the worst case, that's $N-1$. So a classical algorithm has a complexity of $O(N)$ for this problem.

With Grover's algorithm we can obtain a better result. We proceed as follows:
- We consider each entry as a quantum state, and create a uniform superposition of these $N$ states.
- Should we measure now this superposition now, we would get any entry with equal probability. This means in particular that if $M$ out of $N$ entries satisfy our query, the probability of getting an entry that satisfies our query is $\frac{M}{N}$. In the following example, only one entry (marked W) out of $N = 12$ statisfies the query, so we have probability $\frac{1}{12}$ of getting it.

   ![Aplitude representation](https://miro.medium.com/v2/resize:fit:4800/format:webp/1*bOkw9YI_J-0lxf9_FW4VMQ.png)

- The Grover's search algorithm manipulates this superposition so that the probability of finding an entry satisfying our query is boosted.

  ![Boosted amplitude representation](https://miro.medium.com/v2/resize:fit:4800/format:webp/1*Su18Q2QI9hQ_mQvI_BtsFA.png)

In general, we can search much faster than classically using Grover's search.

## More in detail

The way this boosting is performed is as follows. First, notice that we can categorize the set of our entries as:

- Entries that satisfy the query, which form a set $G$ of size $M$;
- Entries that do not satisfy the query, which form a set $B$ of size $N - M$.

These sets are disjoint, as no entry can both satisfy and not satisfy the query. We can create two states:

$$ | good \rangle := \frac{1}{\sqrt{M}}\sum_{x \in G} | x \rangle
\qquad
| bad \rangle := \frac{1}{\sqrt{N-M}} \sum_{x \in B} | x \rangle
$$

Which are orthogonal, since $B$ and $G$ are disjoint sets. Our initial superposition of $N$ entries can then be written as:

$$ | all \rangle := \sqrt{\frac{M}{N}} | good \rangle + \sqrt{\frac{N-M}{N}} | bad \rangle$$

Clearly, at this stage we do not know how to explicitly write $| good \rangle$ and $| bad \rangle$, otherwise our problem would be already solved. But we can represent this superposition in pictures:

![Starting state](https://learn.microsoft.com/en-us/azure/quantum/media/starting-state.png)

Here, the $| all \rangle$ state can be anywhere between $|good \rangle$ and $| bad \rangle$, and it will be closer to one or the other depending on how big is the set $G$ with respect to $B$.

Suppose now that we have a classical function $f: G \sqcup B \to \\{ 0, 1 \\}$ that tells us if a given entry satisfies our query or not. This function would return '1' on all the entries in $G$ and '0' on all the entries in B. 

With this information, we can build a *quantum oracle*, which is a quantum operation that takes the state $| all \rangle$ and reflects it around the $| bad \rangle$ state. The magic of Grover's search algorithm is that even if we do not know how to write $| bad \rangle$ explicitly, we *can* explicitly write down this oracle just from the function $f$.

Having applied this reflection, we now get the $| register \rangle$ state in the picture on the left below. We now reflect again around the original $| all \rangle$ state, and end up being closer to $| good \rangle$ that we were before. This is represented on the picture on the right. Notice that this last reflection around $| all\rangle$ can be done by just combining phase shifts around the $| 0 \rangle$ state and Hadamard gates, so we always know how to write it. This is ultimately due to the fact that our $| all \rangle$ state was created as a uniform superposition on all entries.

![A run of the algorithm](https://learn.microsoft.com/en-us/azure/quantum/media/grovers-iteration.png)

## Grover can overshoot

Notice that if you apply these steps many times, you could 'overshoot', that is, you get closer and closer to $| good \rangle$ until ultimately you pass it. At this stage, the more you apply the steps the farther you get. The process is cyclical, as you are effectively 'walking around the circle':

![Probability of hitting the result using Grover's search](https://learn.microsoft.com/en-us/azure/quantum/media/success-probability-grovers.png)

So, estimating the number of optimal steps is fundamental to run Grover effectively. We redirect you [here](https://learn.microsoft.com/en-us/azure/quantum/concepts-grovers) for a more in-depth description about how these estimates are drawn.


## Relevance to Quantum 1-Shot Signatures

Performing Grover's search is a fundamental step in computing Quantum 1-Shot Signatures. Effectively, given a message to sign and a pre-computed hash, we use Grover to search for a preimage of the hash that satisfied a given predicate, which effectively means 'this preimage is a signature for this message'.

The problem here is that we cannot use Grover as-is to do all this, and need to slightly modify it first. We redirect you to the page about Quantum 1-Shot signatures for details.



## External Resources

[Wiki Article about Grover's algorithm](https://en.wikipedia.org/wiki/Grover%27s_algorithm)

[An explanation from Microsoft Learn](https://learn.microsoft.com/en-us/azure/quantum/concepts-grovers)

[An explanation by Alexander Yevchenko](https://medium.com/visionary-hub/what-exactly-is-grovers-algorithm-a8f5dce1e1b3)