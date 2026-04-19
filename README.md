# Visualizing Drug-Target Networks: Notebook-Style Analysis

## Why network view
Many compounds interact with overlapping target families. Network plots make polypharmacology patterns visible faster than flat tables.

## Build a tiny graph
```python
import networkx as nx
import matplotlib.pyplot as plt

edges = [
    ("Drug_A", "Target_1"),
    ("Drug_A", "Target_2"),
    ("Drug_B", "Target_2"),
    ("Drug_C", "Target_3"),
    ("Drug_D", "Target_1"),
]

G = nx.Graph()
G.add_edges_from(edges)

centrality = nx.degree_centrality(G)
print(centrality)

plt.figure(figsize=(7, 5))
pos = nx.spring_layout(G, seed=7)
nx.draw(G, pos, with_labels=True, node_size=900)
plt.title("Toy drug-target network")
plt.show()
```

## What to look for
- High-degree targets may indicate shared mechanism space.
- Bridge nodes can expose repositioning candidates.
- Sparse components can indicate under-characterized areas.

## Caveats
- Edge confidence and assay quality should be encoded.
- Directionality and potency are lost in simple undirected graphs.

## Next step
Add edge weights from activity values and compare community detection methods.

## Where to Learn Next
If you want to apply these methods in structured pharma projects, compare self-paced paths in [Capsule Courses](https://www.pharmaleap.in/courses) and cohort-based mentoring in [Live Courses](https://www.pharmaleap.in/live-classes).
