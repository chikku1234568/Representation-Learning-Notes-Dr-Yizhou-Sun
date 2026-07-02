The aim of this overall presentation is to go from a shallow knowledge graph to a graph neural network and why they are useful for representation learning.

## Personal Summary

The progression from Part I to Part III reflects a shift in how node representations are learned.

* **Part I (TransE, RotatE, DistMult):** Learn embeddings by optimizing individual triples. The graph provides training data, but embeddings are stored as static parameters.
* **Part II (Logic & Ontology):** Improve shallow embeddings by incorporating symbolic knowledge such as logic rules and ontology alignment through modified objective functions.
* **Part III (GNNs):** Stop treating embeddings as fixed lookup vectors. Instead, compute them dynamically through message passing over the graph, allowing the model to leverage graph topology, neighborhood context, and heterogeneous semantics.

This progression—from static embeddings to learned graph computations—is the foundation of modern graph representation learning and underpins many contemporary systems for graph reasoning, retrieval, and AI memory.