# breast_cancer_ppi_network

**Disease vs Normal Protein–Protein Interaction Networks in Breast Cancer**

Short portfolio project — structural comparison of condition-specific PPI networks built from tumour-associated and normal-associated genes.

---

## Overview

This project compares two protein–protein interaction (PPI) networks related to breast cancer:

| Network | Description | Nodes | Edges |
|---------|-------------|------:|------:|
| **Disease** | Interactions among genes typically up-regulated in breast tumour tissue | 47 | 1034 |
| **Normal** | Interactions among genes more characteristic of normal breast tissue | 41 | 166 |

**Research focus**
- Automatic identification of key proteins (hubs) from centrality measures
- Condition-specific ranking (Disease-only vs Normal-only)
- Structural comparison of density, hubs and robustness
- Three complementary robustness analyses (single hub, top-5 simultaneous, sequential targeted attack)

---

## Project architecture

```text
┌─────────────────────────┐
│  1. Data loading        │  Curated DEG seeds → STRING API
│                         │  → Disease & Normal PPI graphs
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  2. Centrality &        │  Degree, betweenness, eigenvector
│     key-protein         │  Rankings:
│     discovery           │  • Disease-only
│                         │  • Normal-only
│                         │  • Combined
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  3. Visualisation       │  Network size, centrality comparison,
│                         │  heatmap, network drawings
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  4. Robustness          │  1. Single hub vs random
│                         │  2. Top-5 hubs at once
│                         │  3. Sequential targeted attack
└─────────────────────────┘
```

**Design principles**
- Data-driven ranking — hubs are discovered from topology, not from prior labels
- Condition-specific analysis — each network is ranked on its own terms
- Separation of concerns — loading, ranking, plotting and robustness are independent modules
- Full computational scripts remain in a private local workspace; this public version presents results and method only

---

## Main findings

1. **Density contrast** — The Disease (tumour-associated) network is much denser than the Normal network (1034 vs 166 edges for a similar number of nodes).

2. **Distinct hubs**
   - **Disease-only**: cell-cycle / proliferation proteins (TYMS, CDC6, RRM2, CCNB1/2, AURKA/B, CDK1, TOP2A, MELK…)
   - **Normal-only**: differentiation / adhesion / metabolic proteins (PPARG, CDH1, ESR1, CAV1, LEP, JUN, ADIPOQ…)

3. **Robustness**
   - Disease module remains fully connected even after sequential removal of 10 hubs (high redundancy).
   - Normal module is more sensitive to targeted attack, especially by betweenness (largest-component fraction falls to ~0.39 after 10 removals). Random removal has almost no effect.

These patterns are consistent with published breast-cancer network studies: proliferation genes form dense interaction modules, while normal-associated genes form a different, sparser organisation.

---

## Figures

![Network size](figures/Fig1_network_size.png)

*Figure 1. Network size: Disease vs Normal PPI.*

![Centrality comparison](figures/Fig2_centrality_comparison.png)

*Figure 2. Centrality of top proteins (Disease-only + Normal-only hubs).*

![Eigenvector heatmap](figures/Fig3_eigenvector_heatmap.png)

*Figure 3. Eigenvector centrality (condition-specific hubs).*

![Network drawings](figures/Fig4_network_drawings.png)

*Figure 4. Disease vs Normal PPI networks with condition-specific hubs highlighted.*

![Robustness single / top-5](figures/Fig5a_robustness_single_topk.png)

*Figure 5a. Robustness — single hub vs top-5 simultaneous removal.*

![Robustness sequential](figures/Fig5b_robustness_sequential.png)

*Figure 5b. Sequential targeted attack vs random removal.*

---

## Method (summary)

- **Seed genes**: curated lists of genes repeatedly reported as up-regulated (tumour-associated) or down-regulated (normal-associated) in breast cancer vs normal tissue.
- **Interactions**: retrieved automatically from the STRING database (Homo sapiens, medium confidence score ≥ 400).
- **Key-protein ranking**: eigenvector + betweenness, computed separately inside each network (Disease-only, Normal-only) and as a combined average.
- **Robustness**: (1) single hub vs average random node, (2) simultaneous removal of the top 5 hubs, (3) sequential attack ordered by degree, by betweenness, and at random.

Full scripts and intermediate files are kept private. This repository presents the final results, figures and methodological summary only.

---

## Data source

STRING database: https://string-db.org  

Seed gene lists compiled from published breast-cancer vs normal differential-expression meta-analyses (cell-cycle / proliferation signature vs stromal / differentiation signature).

---

## Scientific report

A short scientific report (methods, results, figures, discussion, limitations) is included:

- [`docs/Breast_Cancer_PPI_Network_Report.docx`](docs/Breast_Cancer_PPI_Network_Report.docx)

---

## Licence & use

Figures and text in this repository are provided for portfolio and academic demonstration purposes.  
Underlying interaction data remain subject to the terms of the STRING database.
