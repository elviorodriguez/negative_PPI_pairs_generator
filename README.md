# Negative PPI pairs generator
This code was used to generate the negative dataset for predicting protein-protein interactions (PPIs) in trypanosomatid species for the original article of MultimerMapper.

References:
  - Manuscript: https://www.biorxiv.org/content/10.1101/2025.10.24.684463v1
  - MultimerMapper code: https://github.com/elviorodriguez/MultimerMapper/tree/main

# How does it work?
The R script generates a set of negative protein–protein interaction (PPI) pairs for trypanosomatids. These pairs are created by randomly selecting proteins from different cellular complexes that are highly unlikely to interact, ensuring that the resulting dataset represents biologically plausible non‑interacting protein pairs.

The workflow follows the same procedure described in the MultimerMapper manuscript:

1) Load complex composition data: Each protein is associated with the eukaryotic complex it belongs to.
2) Load predefined pairs of non‑interacting complexes: These complex pairs were manually curated based on unrelated biological functions and distinct subcellular localizations.
3) Random selection of non‑interacting protein pairs. For each negative pair:
   - A random pair of non‑interacting complexes is chosen.
   - One protein is randomly sampled from each complex.
   - The resulting protein pair is checked to ensure it has not been generated before.
4) Repeat until the desired number of unique pairs is reached: By default, the script generates 200 non‑redundant negative PPI pairs.
5) Export results: The final dataset is written to negative_interactors.xlsx. The final dataset used in the manuscript is provided.
