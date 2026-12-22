# Sequence Alignment and BLAST

**Workora – Bioinformatics Task 3**

This repository contains a reproducible sequence-alignment notebook and the supporting task files for the Workora Bioinformatics Task 3.

## Project objectives

1. Align the supplied practice sequence pairs using Biopython's `PairwiseAligner`.
2. Compare global (Needleman–Wunsch) and local (Smith–Waterman) alignment.
3. Run a protein BLAST (`blastp`) search using the protein identified in Bioinformatics Task 1.
4. Record the five best BLAST hits and explain the E-value.

## Repository contents

| File | Description |
|---|---|
| `sequence_alignment_and_blast.ipynb` | Completed notebook for the four practice alignments; BLAST table section is ready for real search results. |
| `alignment_practice.fasta` | The two supplied practice sequence pairs. |
| `bio_sequences_v1_optional.fasta` | Optional sequence file supplied with the task kit. |
| `blast_results_sheet_template.docx` | Original worksheet for recording the five BLAST hits and explanations. |
| `task_guide.pdf` | Workora task instructions. |
| `requirements.txt` | Python dependencies. |

## Run the notebook

### Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `sequence_alignment_and_blast.ipynb`.
3. In the left **Files** panel, upload `alignment_practice.fasta`.
4. Select **Runtime → Run all**.
5. Review the alignment outputs and the score-check cell.

### Local Jupyter

Place the notebook and FASTA file in the same folder, then run:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open `sequence_alignment_and_blast.ipynb` and run all cells.

## Alignment scoring

The notebook explicitly sets these scoring values so results do not depend on Biopython defaults:

- Match: `+2`
- Mismatch: `-1`
- Gap opening: `-5`
- Gap extension: `-1`

## Expected alignment scores

| Pair | Global | Local |
|---|---:|---:|
| PAIR1 | 607 | 607 |
| PAIR2 | -508 | 234 |

PAIR1 is similar across its full length, so global and local alignment return the same score. PAIR2-PIECE is a short segment from inside PAIR2-LONG. Global alignment penalises the unmatched ends of the long sequence, whereas local alignment focuses on the matching internal region.

## Protein BLAST results — completion required

The BLAST section is intentionally left as a template until the correct protein accession from **Bioinformatics Task 1** is confirmed and searched. Do not treat example values or guessed accessions as experimental results.

At NCBI [Protein BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi):

1. Select **Protein BLAST (blastp)**.
2. Enter the Task 1 protein's UniProt accession or amino-acid FASTA sequence.
3. Select a database (the task guide suggests `UniProtKB/Swiss-Prot` for a reviewed, more compact result list).
4. Record the database and search date.
5. Copy the top five hits' description, scientific species name, percent identity, query cover, E-value and accession into the worksheet/notebook.

The E-value estimates how many matches at least this strong would be expected by chance in a database of that size. A smaller E-value indicates that a match is less likely to have occurred by chance. The E-value is affected by database size and match length.

## Submission checklist

- [x] Four alignments are included: PAIR1 and PAIR2, global and local.
- [x] Alignment scores are checked against the task guide.
- [x] Global versus local alignment is explained.
- [ ] Correct Task 1 protein accession is confirmed.
- [ ] Protein BLAST search is completed.
- [ ] Top five BLAST hits are recorded with species, identity, query cover, E-value and accession.
- [ ] E-value explanation and comparison of the five hits are completed.
- [ ] Notebook is shared with **Anyone with the link – Viewer** access and tested in a private window.

## Notes

The practice sequences in `alignment_practice.fasta` are task-provided teaching material. They are not biological evidence for the BLAST search. The BLAST table must be populated with actual NCBI output.
