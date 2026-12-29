# DNA-Sequence-Analysis-with-Python-and-Biopython
Write code that reads and analyses DNA sequences.
A small, notebook-based workflow for exploring DNA and mRNA FASTA sequences with
[Biopython](https://biopython.org/) and Matplotlib. The notebook validates its
analysis functions against a synthetic 1,005-base test sequence with known
answers before optionally analyzing a Task 1 FASTA file.

## Analyses

- Count A, C, G, and T bases (U is treated as T for RNA input).
- Calculate GC percentage, excluding ambiguous bases from the denominator.
- Find the longest ATG-to-stop open reading frame on both strands and report
  1-based coordinates on the forward sequence.
- Translate the ORF and report motif locations on the forward and reverse
  strands.
- Plot GC percentage in overlapping sliding windows.

The test sequence is synthetic practice data, not a real gene. The notebook
includes checks for its expected length, base counts, GC percentage, ORF,
translation prefix/suffix, and motif positions.

## Setup

Install Python 3.9 or later, then install the notebook dependencies:

```bash
python -m pip install biopython matplotlib jupyter
```

Open `biopython_starter.ipynb` in Jupyter or Visual Studio Code. Place
`test_sequence.fasta` in the notebook's working directory, or update the
`TEST_FASTA` path in the notebook. The supplied practice bundle also includes
`test_sequence_protein.fasta` for an optional full translation comparison.

## Analyze your Task 1 sequence

After the test checks pass, set `TASK1_FASTA` in the notebook to the path of
your mRNA FASTA file and rerun the analysis cell. If you have the official
protein FASTA, set `TASK1_PROTEIN_FASTA` as well to compare it with the
translated longest ORF. RNA U bases are normalized to T for the DNA-based
codon and motif analyses.

The notebook reports 1-based sequence coordinates. ORF end positions include
the stop codon; the translated protein does not. This simple longest-ORF
heuristic is for practice and should not be treated as a definitive gene
annotation.
