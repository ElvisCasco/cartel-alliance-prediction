# Replication Package

This repository contains the replication package for the study:

## Latent Pathways and Post-Disruption Reorganization in Mexican Cartel Networks

Xianrui Cao  
Elvis Casco  
Cherryl Chico

Networks I: Concepts and Algorithms  
Winter 2026  
Master in Data Science for Decision Making  
Barcelona School of Economics

Instructor: Pau Milan

## Project Overview

The code reproduces descriptive and predictive analyses of Mexican cartel alliance and rivalry networks using BACRIM 2020 data. The main script builds signed and alliance-only graphs, computes network statistics, runs link prediction and logistic models, performs resilience and disruption simulations, and exports figures/tables.

## Repository Structure

- `bacrim_analysis.py`: Main analysis script.
- `pyproject.toml`: Project metadata and Python dependencies.
- `BACRIM2020_Nodes.csv`: Node-level metadata.
- `BACRIM2020_Nodes_With_Specialties.csv`: Node metadata with organization type and specialties.
- `BACRIM2020_Alliances.csv`: Alliance edges.
- `BACRIM2020_Rivals.csv`: Rivalry edges.

The script also requires:

- `Trends2012_2021.csv`: Time-series data used for the crime trends figure.

## Requirements

- Python `>=3.10`
- Dependencies (declared in `pyproject.toml`):
	- `numpy`
	- `pandas`
	- `networkx`
	- `matplotlib`
	- `scikit-learn`

## Setup

Option 1 (recommended): using `uv`

```bash
uv sync
```

Option 2: using `venv` and `pip`

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
pip install -e .
```

## Reproduce Results

Run the analysis from the repository root:

```bash
uv run bacrim_analysis.py
```

or

```bash
python bacrim_analysis.py
```

## Outputs

All generated artifacts are written to:

- `outputs/` (created automatically by the script)

This includes `.csv` summary tables and `.png` figures used in the study.

## Notes

- Ensure all required input CSV files are present in the repository root before running.
- The script is deterministic where seeds are explicitly set, but output ordering may still vary slightly across package versions.
