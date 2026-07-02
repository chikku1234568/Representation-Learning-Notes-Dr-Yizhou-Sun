# additional symbolic knowledge into knowledge graph embedding

In PART-I , we explored deterministic KGs, now Uncertain KGs to represent reality better in a more probabilistic way.

Currently,

- we assume , triple in KG is true , triple not in KG is false , and all use the same score function in KG embedding algo.

- errors in KG are false positve , false negitive.

By introducing uncertainity scores, we can alleviate F.P errors , 

We introduce soft logic to avoid false negitives, so in the embedding obj function , apart from the embedding-confidence function , Distance to ground rule satisfaction is added.


- ontological view and instance view of a knowledge graph , they both determine important aspects of a concept and entity.

- Cross-view Grping (CG) , Cross-view transformation (CT).
- intra-view models (heirarchy aware)

We combine Intra + Cross view models

HA CT transE significantly improved entity typing.

