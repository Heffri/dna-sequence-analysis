# DNA Sequence Analysis

A Python toolkit for parsing and analysing DNA sequences in FASTA format. Includes analysis of the SARS-CoV-2 genome alongside other reference sequences.

**Course:** Programming Techniques for Mathematicians — Stockholm University (DA2005)

---

## Overview

This project reads biological sequence data from `.fa` (FASTA) files and performs sequence-level analysis such as nucleotide frequency, GC content, and basic alignment comparisons.

Sequences included:
- `sars_cov_2.fa` — SARS-CoV-2 reference genome
- `ex1.fa`, `ex2.fa` — example/reference sequences

## Project Structure

```
dna-sequence-analysis/
├── src/
│   └── main.py             # Core analysis logic
├── data/
│   └── sequences/          # FASTA files (.fa)
│       ├── sars_cov_2.fa
│       ├── ex1.fa
│       └── ex2.fa
├── notebooks/
│   └── exploration.ipynb   # Interactive analysis
├── results/                # Output tables, plots
├── requirements.txt
└── README.md
```

## Getting Started

```bash
pip install -r requirements.txt
python src/main.py
```

## What's Next

- [ ] Nucleotide frequency and GC content analysis across sequences
- [ ] Pairwise sequence alignment (Smith-Waterman or Needleman-Wunsch)
- [ ] Mutation frequency analysis across SARS-CoV-2 variants
- [ ] Visualise sequence similarity as a heatmap
- [ ] Command-line interface so the tool works on any FASTA file

## References

- NCBI Reference Sequence: [NC_045512.2](https://www.ncbi.nlm.nih.gov/nuccore/NC_045512) (SARS-CoV-2)
- [Biopython documentation](https://biopython.org/)
