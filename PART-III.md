# Graph Neural Networks

G = (V,E)

TransE → Logic/Ontology Integration → GCN → GraphSAGE → GAT → HGT


## Why do we need Graph Neural Networks?

Until now, all knowledge graph embedding methods (TransE, DistMult, ComplEx, RotatE, etc.) treat **entity embeddings as trainable parameters**.

For every entity in the knowledge graph:

```text
Entity
    ↓
Embedding Lookup
    ↓
Vector
```

Training simply adjusts these vectors so that observed triples receive high scores and invalid triples receive low scores.

This approach works well for **link prediction**, but it has several limitations.

### Limitations of Shallow Embedding Models

* Entity embeddings are **fixed lookup vectors** after training.
* They do not explicitly use the local graph structure during inference.
* Adding new entities generally requires retraining or fine-tuning.
* Information from neighboring nodes is not propagated through the graph.
* They struggle to exploit rich heterogeneous graph structure.

This motivates Graph Neural Networks.

---

# Core Idea of Graph Neural Networks

Instead of storing an embedding for every node,

**compute the embedding from its neighborhood.**

Rather than

```text
Embedding(Node)
        =
Stored Parameter
```

we compute

```text
Embedding(Node)
        =
Function(
    Node Features,
    Neighbor Features,
    Edge Information
)
```

Thus, node representations become **dynamic** rather than static.

---

# Message Passing

Message Passing is the fundamental operation of Graph Neural Networks.

Every neighboring node sends information ("messages") to the target node.

Example:

```
        B
       /
A ---- C
       \
        D
```

To compute the embedding of **A**:

1. Collect information from B, C, D
2. Aggregate the messages
3. Apply a learnable transformation
4. Produce A's updated embedding

This process is repeated layer by layer.

The intuition is:

> "A node should be represented by both itself and its local neighborhood."

---

# Graph Convolutional Network (GCN)

GCN is the simplest message passing architecture.

Each layer performs:

```
Neighbor Aggregation
        ↓
Linear Transformation
        ↓
Activation Function
        ↓
Updated Node Embedding
```

Mathematically, every node averages information from its neighbors before applying a shared weight matrix.

Important observations:

* Every node shares the same transformation matrix.
* Neighbors contribute approximately equally.
* Information propagates one hop per layer.

Therefore,

* 1 layer → 1-hop neighborhood
* 2 layers → 2-hop neighborhood
* k layers → k-hop neighborhood

---

# Receptive Field

The receptive field determines how much of the graph a node can "see."

Example:

```
A —— B —— C —— D
```

One GCN layer:

```
A sees B
```

Two layers:

```
A sees B and C
```

Three layers:

```
A sees B, C and D
```

Increasing the number of layers increases the receptive field.

---

# GraphSAGE

GCN assumes every neighboring node is available.

In real-world graphs this is often impossible.

Imagine:

```
Facebook User

↓

20 million neighbors
```

GCN would need to aggregate every neighbor.

GraphSAGE solves this problem.

Instead of using every neighbor,

```
Sample Neighbors
        ↓
Aggregate Sample
        ↓
Update Embedding
```

Advantages:

* Scalable to massive graphs
* Faster training
* Supports inductive learning

---

# Inductive Learning

This is GraphSAGE's biggest contribution.

Shallow embedding models cannot naturally embed unseen nodes.

Example:

A new researcher joins Semantic Scholar.

TransE:

```
Unknown node
↓

No embedding
```

GraphSAGE:

```
Unknown node
↓

Look at neighbors

↓

Compute embedding
```

No retraining is required.

This is called **inductive representation learning**.

---

# Graph Attention Networks (GAT)

GCN treats neighbors almost equally.

But not every neighbor is equally important.

Example:

```
Obama

↓

USA

↓

Michelle Obama

↓

Random Twitter User
```

Clearly,

Michelle Obama provides more useful information than a random user.

Graph Attention Networks learn

**which neighbors deserve more attention.**

Instead of

```
Average All Neighbors
```

they compute

```
Attention Weight
↓

Weighted Sum
↓

Updated Embedding
```

This makes the aggregation process adaptive.

---

# Heterogeneous Information Networks (HIN)

Most real-world graphs are **heterogeneous**.

They contain multiple node types and multiple relation types.

Example:

```
Author
    │
 writes
    │
Paper
    │
published_in
    │
Conference
```

Node types:

* Author
* Paper
* Conference

Relation types:

* writes
* cites
* published_in

Unlike homogeneous graphs,

different node and edge types have different semantics.

---

# Why Traditional GNNs are Insufficient

GCN assumes

```
Every node type
↓

Same transformation
```

Similarly,

every edge contributes similarly.

This assumption breaks for heterogeneous graphs.

The relationship

```
Author → Paper
```

is fundamentally different from

```
Paper → Conference
```

A single transformation cannot capture all semantics.

---

# Heterogeneous Graph Transformer (HGT)

Professor Yizhou Sun's HGT extends Graph Attention Networks to heterogeneous graphs.

Instead of learning one shared attention mechanism,

HGT learns:

* Node-type specific transformations
* Relation-type specific transformations
* Relation-aware attention

For example:

```
Author → Paper

Paper → Conference

Paper → Institution
```

each uses different learned parameters.

This allows HGT to capture the semantics of heterogeneous information networks much more effectively than homogeneous GNNs.

---

# Evolution of Graph Representation Learning

```
Knowledge Graph
        │
        ▼
TransE
(Simple Translation Embeddings)

        │
        ▼
DistMult / ComplEx / RotatE
(Better Scoring Functions)

        │
        ▼
Ontology + Logic
(CG, CT, PSL)

        │
        ▼
Graph Convolutional Networks
(Message Passing)

        │
        ▼
GraphSAGE
(Neighbor Sampling + Inductive Learning)

        │
        ▼
Graph Attention Networks
(Learn Which Neighbors Matter)

        │
        ▼
Heterogeneous Graph Transformer
(Relation-aware Attention for HINs)
```

---

# Key Takeaways

* Shallow embedding models learn **fixed lookup embeddings** for entities and relations.
* They are effective for homogeneous knowledge graphs but do not explicitly utilize neighborhood information.
* Graph Neural Networks compute node embeddings through **message passing** over local graph structure.
* GCN introduces neighborhood aggregation.
* GraphSAGE improves scalability through neighbor sampling and enables inductive learning.
* GAT learns attention weights over neighbors instead of treating all neighbors equally.
* HGT generalizes graph attention to heterogeneous information networks by learning node-type and relation-type specific transformations.

---


