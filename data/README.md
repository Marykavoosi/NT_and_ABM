
```markdown
# Data

## Primary dataset

NCBI GEO accession:

**GSE309522**

The dataset contains Xenium spatial transcriptomics samples from mouse mesenteric lymph nodes in the context of persistent Salmonella infection.
For the network analysis, individual cells will be represented as nodes and spatial neighbourhood relationships will define edges.

## Reproducibility

Raw files should be downloaded directly from GEO.
The exact sample selected for the course analyses will be documented here once the WT samples have been compared.

Access:
https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE309522

### Raw Data Files

| File | Description |
|---|---|
| `GSE309522_clusters_per_cell.csv.gz` | Integrated cell metadata, including sample IDs, experimental groups, batches, Seurat clusters, and gene expression summary statistics. |
| `GSM9268674_WT4_cells.csv.gz` | Cell-level information for WT4, including cell IDs, spatial coordinates (X, Y), transcript counts, quality-control counts, cell area, and nucleus area. Contains 95,630 cells. |
| `GSM9268674_WT4_transcripts.parquet.gz` | Transcript-level data for WT4, including gene/feature names, transcript locations, cell assignments, and detection quality information. Used to construct a cell-by-gene expression matrix. |

### Processed Data Files

| File | Description |
|---|---|
| `WT4_master_roi_10000.csv` | A subset of 10,000 WT4 cells selected based on their distance from the spatial median. |
| `WT4_spatial_network_r15.graphml` | Undirected spatial network connecting cells within a Euclidean distance of 15. Contains 10,000 nodes and 50,583 edges. |
| `WT4_spatial_network_r15_summary.csv` | Summary of network properties, including node and edge counts, average degree, isolated nodes, and connected components. |

### Data Organization

- `NT_and_ABM/` — Source code, Jupyter notebooks, documentation, and figures tracked by Git.
- `NT_and_ABM_data/raw/` — Original downloaded datasets.
- `NT_and_ABM_data/processed/` — Processed datasets and generated networks.

Large data files are stored locally and are not uploaded to GitHub.
