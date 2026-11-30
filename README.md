# Automated Antimicrobial Resistance (AMR) Gene Detection Pipeline

An end-to-end bioinformatics workflow built in Python and Linux to screen bacterial plasmid sequences against a multi-gene panel of clinically critical antibiotic resistance genes (**blaNDM-1**, **mcr-1**, and **mecA**).

## Pipeline Visualization
<img width="602" height="337" alt="image" src="https://github.com/user-attachments/assets/d76fd6b9-aa5c-43b8-8e69-281dc62d4701" />


## Tools & Technologies
* **Data Retrieval:** Biopython (`Bio.Entrez`) & NCBI Nucleotide Database
* **Environment & File Handling:** Linux CLI (`grep`, `head`, `ls`)
* **Sequence Alignment:** NCBI BLAST+ (`makeblastdb`, `blastn`)
* **Data Filtering & Visualization:** Python (`Pandas`, `Matplotlib`)

## Biological Workflow
1. **Multi-Gene Reference Construction:** Programmatically fetched three major resistance genes—`blaNDM-1` (`FN396876.1`), `mcr-1` (`KP347127.1`), and `mecA` (`NG_047936.1`)—and compiled them into a local multi-FASTA database.
2. **Sequence Alignment:** Screened a clinical *Klebsiella pneumoniae* plasmid (`CP009116.1`) against the resistance panel using `makeblastdb` and `blastn` (`-outfmt 6`).
3. **Post-Processing & Visualization:** Filtered high-confidence matches (`Percent Identity > 95.0%` and `E-value < 1e-50`) in Pandas and plotted BLAST Bit Scores using Matplotlib.

## Key Findings
* **Positive Detection (`blaNDM-1`):** Identified **5 high-confidence alignments** matching `blaNDM-1` (up to **99.63% identity**, `E-value: 1.51e-142`), confirming carbapenem resistance potential.
* **Specificity Check (`mcr-1` & `mecA`):** Zero false-positive hits detected for colistin or methicillin resistance genes, validating pipeline specificity.
# amr-gene-detection-pipeline
