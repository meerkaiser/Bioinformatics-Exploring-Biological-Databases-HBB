# Bioinformatics Task 4 — Multiple Alignment and Phylogenetic Tree

This repository is organised from the Workora Task 4 kit.

## Project objective
Align the same protein (recommended: cytochrome c) from 6–10 species, build a phylogenetic tree with bootstrap support, and explain the evolutionary groups and one limitation of a single-gene tree.

## Folder structure
- `docs/` — original task guide and START-HERE instructions.
- `templates/` — supplied report template.
- `data/practice/` — supplied artificial practice family (eight fictional sequences).
- `data/real_sequences/` — UniProt accession list for real cytochrome c sequences.
- `results/alignment/` — save the Clustal Omega alignment and its screenshot here.
- `results/tree/` — save the MEGA tree image and exported tree file here.
- `report/` — save the completed report and final PDF here.

## Recommended real-data set
Use 8 species for a manageable analysis:
Human (P99999), chimpanzee (P99998), mouse (P62897), cow (P62894),
horse (P00004), dog (P00011), chicken (P67881), and baker's yeast (P00044).
The complete accession list, including alternatives, is in
`data/real_sequences/cytochrome_c_accessions.csv`.

**Important:** The FASTA file in `data/practice/` contains made-up training sequences.
Do not present those as real species or use them as the final biological dataset.

## Workflow
1. Download each selected protein sequence in FASTA format from UniProt.
2. Combine the FASTA records into one file in `data/real_sequences/`.
   Use short headers such as `>Human`, `>Chimpanzee`, etc.
3. Submit the combined FASTA to EMBL-EBI Clustal Omega as a protein alignment.
   Save the CLUSTAL output and a screenshot showing species labels and a gap-containing region.
4. Open the aligned FASTA in MEGA. Construct a Neighbour-Joining or Maximum-Likelihood tree.
   Use a protein substitution model (e.g. JTT or Poisson) and 500 bootstrap replications.
5. Root the tree using a distant outgroup (the guide suggests baker's yeast or fruit fly).
6. Save the tree image with bootstrap values visible.
7. Complete the supplied Word report template, insert the actual alignment and tree screenshots,
   explain the species groups and bootstrap support, and discuss one limitation of a single-gene tree.
8. Export the completed report to PDF and check that the share link has viewer access.

## Expected biological pattern (guide's check)
For cytochrome c, human and chimpanzee are expected to cluster together; mammals are expected
to form a group, with chicken and frog outside that group, and fruit fly and yeast more distant.
Actual bootstrap values and exact branching must be taken from your own MEGA analysis.

## Submission checklist
- [ ] 6–10 species, all the same protein, with accession numbers and sequence lengths.
- [ ] Alignment screenshot with labels and at least one region containing gaps.
- [ ] Phylogenetic tree screenshot with bootstrap values.
- [ ] Method, model, bootstrap count and rooting method recorded.
- [ ] Species groups interpreted and compared with expectations.
- [ ] One limitation of a single-gene phylogeny explained.
- [ ] Final report exported as PDF and reviewed.

## Status of this ZIP
This is an organised project bundle containing the supplied task-kit files, report template,
practice FASTA, and a real-data accession list. It is **not yet a completed biological analysis**:
the real sequences, alignment screenshot, MEGA tree, and final filled report must be generated
from the downloaded sequences and actual software results. No results or bootstrap values have
been invented.
