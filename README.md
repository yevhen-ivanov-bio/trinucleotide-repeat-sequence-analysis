# Sequence & Trinucleotide Repeat Analysis in Human Neuromuscular and Aging-Related Genes

## Project Overview
This repository implements an automated bioinformatic pipeline using **Biopython** and **NCBI Entrez** to retrieve, parse, and compare human reference mRNA sequences for key genes involved in trinucleotide repeat expansion disorders and cellular aging: **DMPK** (Myotonic Dystrophy Type 1), **HTT** (Huntington's Disease), **ATXN1** (Spinocerebellar Ataxia Type 1), and **LMNA** (Hutchinson-Gilford Progeria Syndrome / Laminopathies).

## Objectives
* Programmatically fetch curated human RefSeq transcripts (`NM_*`) directly from NCBI GenBank.
* Quantify transcript length (`bp`) and **GC content (%)**—a critical parameter for PCR primer design and thermal cycling optimization in GC-rich loci.
* Screen both total trinucleotide motif counts (`CTG`, `CAG`) and maximum contiguous tandem repeat tracts `(CTG)n` / `(CAG)n`.

## Key Findings
* **DMPK (`NM_001081563.2`)** exhibits the highest GC content (**62.53%**) among the analyzed transcripts (`3,243 bp`) and harbors a contiguous **`(CTG)20`** tandem repeat tract in the wild-type reference sequence (consistent with the physiological human repeat range prior to pathogenic expansion).
* **LMNA (`NM_170707.4`)** also displays a high GC-rich profile (**61.45%**, `3,178 bp`), whereas longer transcripts such as **HTT** (`13,498 bp`, `53.77% GC`) and **ATXN1** (`10,606 bp`, `46.57% GC`) show higher total dispersed `CAG` motif counts (`465` and `297`, respectively) without long contiguous stretches in the reference allele.

![Sequence and Repeat Comparison](repeat_expansion_comparison.png)

## Repository Structure
* `02_Repeat_Expansion_Analysis.ipynb`: Reproducible Google Colab / Jupyter Notebook retrieving sequences via NCBI Entrez and performing sequence analysis.
* `repeat_expansion_comparison.png`: High-resolution two-panel bar chart (300 DPI) comparing GC content and trinucleotide motif distributions.
* `trinucleotide_repeat_summary.csv`: Summary table with sequence metrics and contiguous repeat tract lengths.

## Tools & Libraries
* **Python 3** (Google Colab)
* **Biopython** (`Bio.Entrez`, `Bio.SeqIO`, `Bio.SeqUtils.gc_fraction`) for sequence retrieval and nucleotide composition analysis
* **pandas** & **re** (Regular Expressions) for tandem repeat detection and data structuring
* **matplotlib** for publication-grade visualization

