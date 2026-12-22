# CADD Workflow

Computer-aided drug design uses computational models to prioritize compounds or
suggest how candidate molecules interact with a biological target.

## 1. Problem definition

- choose disease and parasite species;
- select a disease stage or biological process;
- define a target hypothesis;
- write the intended endpoint.

## 2. Target identification

- review the literature;
- collect pathway and gene information;
- assess target essentiality;
- inspect target structures;
- evaluate selectivity against human proteins.

## 3. Compound collection

- obtain compounds from an appropriate public or institutional library;
- remove duplicates;
- clean structures;
- generate a consistent 3D representation;
- record compound identifiers and sources.

## 4. Virtual screening

Structure-based screening typically includes:

- protein preparation;
- binding-site definition;
- docking-grid or pocket setup;
- docking and scoring;
- pose inspection;
- ranking with interaction and ADMET criteria.

Ligand-based methods are alternatives when no suitable target structure is available.

## 5. Candidate triage

Use more than docking score:

- binding-pocket fit;
- conserved or target-specific interactions;
- chemical diversity;
- drug-likeness;
- predicted metabolism and toxicity;
- commercial availability;
- evidence of novelty.

## 6. Experimental planning

Design the smallest practical set of confirmatory experiments, such as:

- binding or enzyme assays;
- parasite culture assays;
- cytotoxicity measurements;
- selectivity assays;
- orthogonal experiments for promising hits.
