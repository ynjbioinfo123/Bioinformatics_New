# Ligand and Screening Library

## Define the library

Document whether the library contains:

- known antimalarial compounds;
- approved drugs;
- natural products;
- fragment molecules;
- purchasable compounds;
- virtual-only compounds.

## Library preparation

For every compound record:

- original identifier;
- canonical SMILES or InChI;
- molecular formula;
- stereochemistry;
- salt or mixture status;
- source and license;
- charge and protonation state;
- 3D structure generation method.

## Quality control

- remove exact duplicates;
- standardize structures;
- neutralize or protonate consistently;
- exclude invalid molecules;
- filter covalent-reactive or unstable structures if the project is not designed for them;
- retain a compound ID that can be traced back to the original source.

## Suggested filters

Beginner projects can start with Lipinski and lead-like rules, but these should guide
selection rather than eliminate all candidates automatically. Additional filters may
include molecular weight, logP, hydrogen-bond counts, and toxicophore alerts.
