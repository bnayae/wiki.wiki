# Algorithm

![Graph Algoritm Categories more details](https://user-images.githubusercontent.com/3382669/206476239-5c8fec02-7737-45b2-85d3-a42a3bca57b5.jpg)

## Degree Centrality
The [Degree Centrality algorithm](https://neo4j.com/docs/graph-data-science/current/algorithms/degree-centrality/) measures the relationships connected to a node, either incoming, outgoing, or both, to find the most connected nodes in a graph. It can be used to determine popularity, for example in the Northwind dataset, it would be possible to find the most-ordered products, or which customers place the most orders.

## Betweenness Centrality
The [Betweenness Centrality algorithm](https://neo4j.com/docs/graph-data-science/current/algorithms/betweenness-centrality/) finds influential nodes, that is, nodes that are thoroughfares for the most shortest-paths in the scene. Nodes with a high degree of betweenness centrality are nodes that connect different sub-parts of a graph. In the Northwind example, it can be used to find suppliers that supply the most products to the most customers, and thus foresee possible bottlenecks should something happen to these suppliers.

## Louvain
The [Louvain algorithm](https://neo4j.com/docs/graph-data-science/current/algorithms/louvain/) aims to find clusters of highly connected nodes within a larger network, also known as community detection. It can be useful for product recommendations. In the Northwind example, if you know a customer has bought something from a group of products found through the Louvain algorithm, they may be likely to also want to purchase other products from that group.

## Weakly Connected Components

The [Weakly Connected Components algorithm](https://neo4j.com/docs/graph-data-science/current/algorithms/wcc/) finds subgraphs that are unreachable from other parts of the graph. It can be used to determine whether your network is fully connected or not. In the Northwind example, the WCC algorithm can be useful in terms of supply chain disruptions, where the algorithm helps you see which other elements are affected and which ones are not.

# Getting started

- [Catalog](Neo4j-GDS-Catalog)
  - Projection Deep Dive
    - [Native Projections](Native-Projections)
    - [Cypher Projections](Neo4j-GDS%3A-Cypher-Projection)
- Algorithm
  - [Community Detection](Neo4j-GDS-Community-Detection)
  - [Centrality and Importance](Neo4j-GDS-Centrality-and-Importance)
  - [Path Finding](Neo4j-GDS-Path-Finding)
  - [Similarity](Neo4j-GDS-Similarity)
  - [Node Embedding](Neo4j-GDS-Node-Embedding)
  - [Machine Learning](Neo4j-GDS-Machine-Learning)

# Execution Mode

- `stream`: Returns the result of the algorithm as a stream of records.
- `stats`: Returns a single record of summary statistics but does not write to the Neo4j database or modify any data.
- `mutate`: Writes the results of the algorithm to the in-memory graph projection and returns a single record of summary statistics.
- `write`: Writes the results of the algorithm back the Neo4j database and returns a single record of summary statistics.

# Memory Estimation

`.estimate` should be append at the end

# Template
```cypher
CALL gds[.<tier>].<algorithm>.<execution-mode>[.<estimate>](
	graphName: STRING,
	configuration: MAP
)
```
