# Molecular Docking

Molecular docking predicts a ligand pose and estimates its fit in a target binding site.
Scores are useful for relative ranking within one consistent experiment, not direct
predictions of clinical potency.

## Protein preparation

- obtain the intended biological assembly;
- resolve missing residues where appropriate;
- add or remove cofactors as defined by the hypothesis;
- assign protonation states;
- remove or explicitly model waters;
- inspect the binding pocket and known ligand interactions.

## Ligand preparation

- standardize 3D structures;
- generate reasonable stereoisomers;
- assign charges and protonation states;
- minimize structures only when justified and reproducible.

## Docking protocol

Record:

- software and version;
- force field or scoring function;
- receptor and ligand file formats;
- grid box center and dimensions;
- search parameters;
- number of poses or runs;
- random seed;
- all post-processing steps.

## Pose evaluation

Inspect at least:

- hydrogen bonds;
- hydrophobic contacts;
- pi interactions;
- charge interactions;
- steric clashes;
- consistency across repeated runs;
- agreement with known binding motifs.

## Suggested output table

| Rank | Compound ID | Docking score | Predicted interactions | ADMET status | Notes |
|---:|---|---:|---|---|---|
