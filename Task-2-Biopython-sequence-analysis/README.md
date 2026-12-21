# Biopython Sequence Analysis

**Workora Bioinformatics – Task 2**

This project analyses 12 fictional DNA practice sequences using Biopython.

## Files

- `sequence_analysis.ipynb` – completed notebook with code, outputs to be generated when run, and an explanation of one result.
- `sequence_summary.csv` – summary table for all 12 sequences.
- `data/bio_sequences_v1.fasta` – input FASTA file supplied in the task kit.

## What the notebook does

1. Installs/imports Biopython and reads the FASTA file with `Bio.SeqIO`.
2. Calculates each sequence's length and GC percentage.
3. Transcribes DNA to RNA and translates frame 1 up to the first stop codon.
4. Finds the longest complete open reading frame (ORF) on the forward strand.
5. Saves the results to `sequence_summary.csv` and checks ORF lengths against the task-kit answer key.

## How to run

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `sequence_analysis.ipynb`.
3. Upload `data/bio_sequences_v1.fasta` to the Colab Files panel and set `FASTA_FILE` to `bio_sequences_v1.fasta` if the file is uploaded to the root. Alternatively, upload the FASTA beside the notebook in the session.
4. Choose **Runtime → Run all**.
5. Download the generated `sequence_summary.csv` from the Files panel.

## Note

The 12 sequences are made-up educational data, not real genes. The ORF search is performed on the forward strand, as specified in this task.
