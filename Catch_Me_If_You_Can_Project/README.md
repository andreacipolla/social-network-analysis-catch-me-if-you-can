# Catch Me If You Can — Social Network Analysis

A computational Social Network Analysis of the character interaction network in Steven Spielberg's *Catch Me If You Can* (2002), exploring how structural properties of a movie's cast network reflect the narrative's central dynamics.

---

## Problem Statement

How is the social structure of *Catch Me If You Can* shaped by its protagonist? We treat every character as a node and every shared-scene appearance as a weighted edge, then apply a full SNA pipeline to uncover the network's topology, identify the most influential characters, detect community structure, and model how information would spread through the cast.

---

## Dataset

| Property | Value |
|---|---|
| Source | [Moviegalaxies — Harvard Dataverse, V3 (2018)](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/T4HBA3) |
| Citation | J. Kaminski et al., *Moviegalaxies - Social Networks in Movies* |
| Nodes | Characters appearing in the movie |
| Edges | Co-scene appearances between two characters |
| Edge weight | Number of shared scenes |
| Network type | Undirected, weighted |

> **Note:** The dataset is used strictly for educational and research purposes. All rights to the original movie content belong to their respective owners.

---

## What We Built and Analyzed

A complete SNA pipeline covering eight analytical stages, each building on the previous:

1. **Graph Construction & Visualization** — network built from raw CSV data, visualized with a force-directed (spring) layout scaled by weighted degree
2. **Clustering Coefficients** — custom implementation of local clustering, validated against NetworkX; average clustering computed for the largest connected component
3. **Clustering Distributions** — empirical CDFs of node clustering and average neighbor clustering, compared to reveal how cohesion varies across neighborhoods
4. **Centrality Measures** — betweenness centrality and a manually implemented weighted PageRank, validated against `nx.pagerank`
5. **Community Detection** — Girvan–Newman (bridge removal) vs. greedy modularity optimization; best partition exported to Gephi for visualization
6. **Link Prediction** — Common Neighbors and Adamic-Adar scores computed for all 3,159 missing links; combined ranking via rescaled average
7. **Random Graph Modeling** — Preferential Attachment with Triad Closure (PA+TC) model, parameter-calibrated via sweep over triad closure probability *p*
8. **Contagion Dynamics** — SIR epidemic model with three scenario families: varying origin node, varying β/μ parameters, varying initial outbreak size

---

## Key Findings

### Network Structure

| Metric | Value |
|---|---|
| Nodes | 82 |
| Edges | 162 |
| Average degree | 3.95 |
| Density | 0.049 (sparse) |
| Average clustering | **0.599** |
| Transitivity | 0.115 |

The network is sparse globally but highly cohesive locally — average clustering of 0.599 is far higher than random graph baselines, indicating strong tendency for characters to form tight clusters.

### Centrality — Frank Abagnale Jr. Dominates

| Character | Betweenness | PageRank |
|---|---|---|
| **FRANK** | **0.878** | **0.223** |
| JOE SHAYE | 0.317 | 0.092 |
| FRANK SR | 0.081 | 0.049 |

Frank's betweenness of 0.878 means almost every shortest path between any two other characters passes through him — confirming his structural role as the movie's sole connector.

### Community Detection

| Method | Communities | Modularity | Runtime |
|---|---|---|---|
| Greedy modularity optimization | **7** | **0.432** | 0.03 s |
| Girvan–Newman (bridge removal) | 8 | 0.414 | 0.93 s |

Greedy optimization was selected as the best method. The seven detected communities correspond to distinct narrative groups — Frank's immediate family circle, law enforcement, airline crew, medical staff — all loosely joined through Frank as hub. The Gephi visualization (`gephi_visualization.png`) confirms the hub-and-spoke structure.

### Link Prediction — Top Missing Links

| Pair | Common Neighbors | Adamic-Adar |
|---|---|---|
| **FRANK SR — JOE SHAYE** | **5** | **2.697** |
| FRANK — MOTEL OWNER | 4 | 1.883 |
| JOE SHA — SALESMAN | 4 | 1.500 |

CN and AA produce identical rankings, indicating the top candidates are robust. The strongest predicted missing link connects two characters already tightly orbiting Frank.

### Random Graph Model — PA+TC

A Preferential Attachment with Triad Closure model (n=82, m=2) calibrated to p=0.80 closely reproduces:

| Metric | Original | PA+TC (mean, 50 runs) |
|---|---|---|
| Average degree | 3.951 | 3.927 |
| Average clustering | 0.599 | 0.612 |
| Transitivity | 0.115 | 0.201 *(overestimated)* |

The transitivity gap suggests the movie network's triangle formation is more hierarchical than the model produces — real interactions are selective, not uniformly clustered.

### Contagion Dynamics — SIR Model

Under moderate parameters (β=0.30, μ=0.10):

- Starting from **FRANK**: avg. **74/82** nodes eventually infected
- Starting from **JOE SHAYE**: avg. **74/82** nodes eventually infected  
- Starting from the most **peripheral node**: avg. **60/82** nodes eventually infected
- Increasing from 1 seed to 10 seeds yields only marginal gains in outbreak size

The dense local clustering makes containment difficult regardless of origin. A single central node is sufficient to trigger near-total spread under moderate transmission.

---

## Methodology

| Stage | Technique |
|---|---|
| Graph construction | NetworkX `Graph`, CSV ingestion via pandas |
| Visualization | Spring layout, weighted node sizing |
| Clustering | Custom `local_clustering_manual`, `nx.average_clustering`, `nx.transitivity` |
| CDF analysis | Empirical CDF (ECDF) of node and neighbor clustering |
| Centrality | `nx.betweenness_centrality` (weighted via distance=1/weight); manual PageRank (power iteration, α=0.85) |
| Community detection | `nx.community.girvan_newman`, `nx.community.greedy_modularity_communities` |
| Network export | GEXF export → Gephi for community visualization |
| Link prediction | Common Neighbors, Adamic-Adar index (`nx.adamic_adar_index`) |
| Random graph | Custom PA+TC model, parameter sweep over p ∈ [0,1] |
| Contagion | Discrete-time SIR simulation, 50 Monte Carlo runs per scenario |

---

## Stack

| Library | Purpose |
|---|---|
| `networkx` | Graph construction, algorithms, community detection |
| `pandas` | Data loading and tabular results |
| `numpy` | Numerical computations, CDFs, statistics |
| `matplotlib` | Visualization |
| `IPython` | Notebook display utilities |
| Python stdlib | `pathlib`, `itertools`, `random`, `time`, `collections` |

---

## Project Structure

```
Catch_Me_If_You_Can_Project/
├── Catch_me_if_you_can.ipynb   # Main analysis notebook
├── nodes.csv                   # Character nodes with labels
├── edges.csv                   # Co-scene edges with weights
├── gprops.csv                  # Graph metadata and citation
├── gephi_visualization.png     # Community structure visualization (Gephi)
└── requirements.txt            # Python dependencies
```

---

## Setup

```bash
pip install -r requirements.txt
jupyter notebook Catch_me_if_you_can.ipynb
```

---

## Academic Context

This project was developed as part of the **Social Network Analysis** course at **LUISS Guido Carli University**, academic year **2025/2026**, by Group H.
