# An Integrative Bioinformatics Pipeline for C/EBPβ TFBS Variant Discovery

This repository contains the computational pipeline for identifying functional transcription factor binding site (TFBS) variants associated with Knee Osteoarthritis (OA), as described in our study.

## Pipeline Overview
1. **Motif Alignment**: Screen NGS variant data against canonical C/EBPβ DNA consensus motifs.
2. **ChIP-Seq Filtering**: Intersect identified variants with JASPAR ChIP-seq binding peaks.
3. **Statistical Association**: Perform multivariable logistic regression on target variants.

## Prerequisites & Installation
Ensure you have Python 3.8+ and R 4.0+ installed.

```bash
git clone [https://github.com/your-username/TFBS-OA-Pipeline.git](https://github.com/your-username/TFBS-OA-Pipeline.git)
cd TFBS-OA-Pipeline
pip install -r requirements.txt
