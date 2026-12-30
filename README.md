# From docking to scripts: a small learning project in computational drug discovery

**Author:** Lamis Madjda Benraad
**Status:** learning project (December 2026). Not a publication; results are a learning exercise.

## Background
My Master's thesis (Applied Biochemistry, ENS Laghouat, Algeria, 2025) was an in silico study of five phenolic compounds from *Juniperus phoenicea* L. as inhibitors of pancreatic lipase, alpha-amylase and alpha-glucosidase. I used graphical tools (AutoDock Tools, Discovery Studio) and web servers (SwissADME, ADMETlab 2.0).
This repository is my first step towards doing the same kind of work with Python scripts, so that it can be repeated and automated.

## Contents
| File | What it does |
|---|---|
| `01_descriptors.ipynb` | Computes physicochemical descriptors and Lipinski violations of the five thesis compounds with Python/RDKit and compares them with SwissADME. |
| `02_vina_repro_v2.ipynb` | Re-docks cosmosiin against pancreatic lipase (PDB 1LPB) with AutoDock Vina, using the grid parameters from my thesis. |
| `descriptors.csv` | Output of notebook 01. |
| `vina_reproduction.csv` | Output of notebook 02. |

## Results
**Descriptors (RDKit vs SwissADME).** Molecular weight and H-bond donors agree for all five compounds; TPSA differs only by rounding; H-bond acceptors differ for gallic acid and cinnamic acid (different counting rules). Rutin has 3 Lipinski violations and cosmosiin has 1 (6 H-bond donors) in both tools.

**Re-docking of cosmosiin vs 1LPB.** Thesis value: -10.0 kcal/mol (AutoDock Tools + Vina). My script: -10.04, -10.02 and -10.05 kcal/mol (three seeds, mean -10.04).

## Limitations (important)
- The receptor and ligand were prepared with Open Babel (Gasteiger charges), not with AutoDock Tools (Kollman charges) as in the thesis.
- Only ATOM records of the PDB file were kept.
- I did **not** redock the co-crystallized inhibitor, so this is **not** a validation of the docking protocol. It only shows that my script reproduces my earlier number.
- Vina results can vary slightly between runs, even with the same seed.
- A docking score is an approximate estimate. It does not show that a compound is a good inhibitor; molecular dynamics and enzyme-inhibition assays would be needed. Cosmosiin is also predicted AMES-positive, so I consider it a starting scaffold, not a lead compound.

## What I learned (to be written in my own words)
- TODO: what TPSA and Lipinski's rule tell us, and why different programs give different values.
- TODO: what I understood about preparing a receptor and a ligand for docking.
- TODO: what I want to learn next.

## How to run
Both notebooks were run on Kaggle with Internet enabled (they download 1LPB from the PDB and cosmosiin from PubChem). Notebook 01 needs `rdkit` and `pandas`; notebook 02 needs `openbabel-wheel` and the AutoDock Vina 1.2.5 command-line program (downloaded in the notebook).

## Planned next steps
- Learn molecular dynamics with a short OpenMM tutorial (not done yet).
