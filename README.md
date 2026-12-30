# From docking to scripts: a small learning project in computational drug discovery

**Author:** Lamis Madjda Benraad
**Status:** learning project (December 2026). Not a publication; results are a learning exercise.

## Background
My Master's thesis (Applied Biochemistry, ENS Laghouat, Algeria, 2025) was an in silico study of five phenolic compounds from *Juniperus phoenicea* L. as inhibitors of pancreatic lipase, alpha-amylase and alpha-glucosidase. I used graphical tools (AutoDock Tools, Discovery Studio) and web servers (SwissADME, ADMETlab 2.0).
This repository is my first step towards doing the same kind of work with Python scripts, so that it can be repeated and automated.
## Goal
My goal is to progressively develop reproducible computational workflows for the screening and evaluation of natural products as potential enzyme inhibitors, starting from the compounds of my Master's thesis.
## Contents
| File | What it does |
|---|---|
| `01_descriptors.ipynb` | Computes physicochemical descriptors and Lipinski violations of the five thesis compounds with Python/RDKit and compares them with SwissADME. |
| `02_vina_repro_v2.ipynb` | Re-docks cosmosiin against pancreatic lipase (PDB 1LPB) with AutoDock Vina, using the grid parameters from my thesis. |
| `descriptors.csv` | Output of notebook 01. |
| `vina_reproduction.csv` | Output of notebook 02. |

## Results
**Descriptors (RDKit vs SwissADME).** Molecular weight and H-bond donors agree for all five compounds; TPSA differs only by rounding; H-bond acceptors differ for gallic acid and cinnamic acid (different counting rules). Rutin has 3 Lipinski violations and cosmosiin has 1 (6 H-bond donors) in both tools.

**Re-docking of cosmosiin vs 1LPB.** Thesis value: -10.0 kcal/mol (AutoDock Tools + Vina). My script: -10.07, -10.04 and -10.05 kcal/mol (three seeds, mean -10.05). Running the same notebook twice gave slightly different values (for example seed 1 gave -10.04 and then -10.07), so I report the values saved in vina_reproduction.csv.

## Limitations (important)
- The receptor and ligand were prepared with Open Babel (Gasteiger charges), not with AutoDock Tools (Kollman charges) as in the thesis.
- Only ATOM records of the PDB file were kept.
- I did **not** redock the co-crystallized inhibitor, so this is **not** a validation of the docking protocol. It only shows that my script reproduces my earlier number.
- Vina results can vary slightly between runs, even with the same seed.
- A docking score is an approximate estimate. It does not show that a compound is a good inhibitor; molecular dynamics and enzyme-inhibition assays would be needed. Cosmosiin is also predicted AMES-positive, so I consider it a starting scaffold, not a lead compound.

## What I learned (to be written in my own words)
- **Descriptors:** I learned how to calculate molecular weight, logP, TPSA and H-bond donors/acceptors with RDKit and to check Lipinski's rule. My values matched SwissADME for molecular weight and H-bond donors. H-bond acceptors differed for gallic acid and cinnamic acid because the two tools count atoms differently, and logP differs because SwissADME averages five methods.
- **Docking with a script:** I learned how to prepare a receptor (protein atoms only, hydrogens added, charges) and a ligand, and how to run AutoDock Vina from the command line. I re-docked cosmosiin against 1LPB and obtained -10.07, -10.04 and -10.05 kcal/mol, close to the thesis value of -10.0.
- **Reproducibility:** Even with the same seed, Vina gave slightly different values in two runs, so I report the saved results and describe the differences from my thesis protocol.
- **Limits:** My reproduction is not a validation (I have not redocked the crystal inhibitor yet), a docking score does not prove inhibition, and cosmosiin is predicted AMES-positive, so I treat it as a starting scaffold.

## Key takeaway

This project helped me move from graphical tools to simple Python scripts. It also showed me what I still need to learn: validation by redocking, interaction analysis and molecular dynamics.

## How to run
Both notebooks were run on Kaggle with Internet enabled (they download 1LPB from the PDB and cosmosiin from PubChem). Notebook 01 needs `rdkit` and `pandas`; notebook 02 needs `openbabel-wheel` and the AutoDock Vina 1.2.5 command-line program (downloaded in the notebook).
## Planned next steps

Short term
- [ ] Redock the co-crystallized inhibitor of 1LPB and calculate RMSD to validate the docking protocol.
- [ ] Analyze ligand-protein interactions (hydrogen bonds, hydrophobic contacts) and visualize the binding poses.
- [ ] Compare the docking scores with reference inhibitors (orlistat, acarbose).

Later
- [ ] Learn molecular dynamics with a short OpenMM tutorial.
- [ ] Extend the workflow to the other thesis compounds and targets (alpha-amylase, alpha-glucosidase).
- [ ] Cross-check the computational results with published experimental data.
- [ ] Improve my Python skills and document each step and its scientific rationale.
## Planned next steps
- Learn molecular dynamics with a short OpenMM tutorial (not done yet).
