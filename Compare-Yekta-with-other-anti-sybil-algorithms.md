In all of the algorithms tested on the current sparse graph, Sybils created by attackers can achieve higher scores than the high percentage of honest nodes. The root of the problem is the sparsity of the graph and the fact that most of the honest nodes in the current graph do not have enough degree to achieve more score than the attacker created Sybils.

So an ideal algorithm is the one that
- Prevents Sybils getting more score than active high degree nodes in the current sparse graph
- Prevent Sybils getting more score than non of honest nodes when the graph becomes dense and all honest nodes have enough connections

Based on this approach, Yekta is the best algorithm compared to other candidates studied and tested here. You can see comparison results of the Yekta with other algorithms in the both of [current sparse graph](#current-sparse-graph) and a [dense graph](#dense-graph) that 10 dummy connections added to every node to make the graph dense.

# Current Sparse Graph

## SybilRank
![sybil rank](https://explorer.brightid.org/charts/sybil_rank.png)

## GroupSybilRank
![group sybil rank](https://explorer.brightid.org/charts/group_sybil_rank.png)

## WeightedSybilRank
![weighted sybil rank](https://explorer.brightid.org/charts/weighted_sybil_rank.png)

## LandingProbability
![landing probability](https://explorer.brightid.org/charts/landing_probability.png)

## NormalizedSybilRank
![normalized sybil rank](https://explorer.brightid.org/charts/normalized_sybil_rank.png)

## ClusterRank
![cluster rank](https://explorer.brightid.org/charts/cluster_rank.png)

## SeednessScore
![seedness score](https://explorer.brightid.org/charts/seedness_score.png)


# Dense Graph


## SybilRank
![sybil rank](https://explorer.brightid.org/charts/d_sybil_rank.png)

## GroupSybilRank
![group sybil rank](https://explorer.brightid.org/charts/d_group_sybil_rank.png)

## WeightedSybilRank
![weighted sybil rank](https://explorer.brightid.org/charts/d_weighted_sybil_rank.png)

## LandingProbability
![landing probability](https://explorer.brightid.org/charts/d_landing_probability.png)

## NormalizedSybilRank
![normalized sybil rank](https://explorer.brightid.org/charts/d_normalized_sybil_rank.png)

## ClusterRank
![cluster rank](https://explorer.brightid.org/charts/d_cluster_rank.png)

## SeednessScore
![seedness score](https://explorer.brightid.org/charts/d_seedness_score.png)
