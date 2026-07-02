

# Shallow knowledge graph embedding

Knowledge graphs are mult-relational graph data (HIN).
Its a structured representation of semantic entities 

They are foundational to knowledge driven AI systems for Downstream applications

## knowledge graph embedding

to encode entities as low-dimensional vector relations.

KG embedding algo in layman terms:
- define a score function for (e1 , rel , e2).
- define a loss functionl to guide the training.

TransE

score function is Eucledean distance of e1+r , e2  -> f(this) is a loss function with SGD optimizer, 2 many limitations

DistMult for symmetric relations

RotE for different , symmetric but still 1-1 relations

