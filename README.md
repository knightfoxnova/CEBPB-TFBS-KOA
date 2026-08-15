# An Integrative Bioinformatics Pipeline for C/EBPβ TFBS Variant Discovery

This repository contains the computational pipeline for identifying functional transcription factor binding site (TFBS) variants associated with Knee Osteoarthritis (OA), as described in our study.

## Pipeline Overview
1. **Motif Alignment**: Screen NGS variant data against canonical C/EBPβ DNA consensus motifs.
2. **ChIP-Seq Filtering**: Intersect identified variants with JASPAR ChIP-seq binding peaks.
3. **Statistical Association**: Perform multivariable logistic regression on target variants.

## Prerequisites & Installation
Ensure you have Python 3.8+ and R 4.0+ installed.

## Data Availability & Taiwan Biobank Access

### Primary Sequencing Data
The primary genomic dataset used in this study was obtained from the **Taiwan Biobank (TWB)**. Due to legal regulations, participant privacy protections, and institutional data use agreements, the raw sequencing data cannot be publicly shared in this repository.

Researchers wishing to access the Taiwan Biobank dataset can apply through the official portal:
* **Taiwan Biobank Portal**: https://www.twbiobank.org.tw/
* **Application Procedure**: Access is granted to qualified researchers upon submission and approval of a formal research protocol, Institutional Review Board (IRB) ethical approval, and a signed Data Access Agreement.

### Public Databases Used
* **JASPAR 2020 (ChIP-seq & TFBS Profiles)**: https://jaspar.genereg.net/ (Matrix ID: MA0511.1)
* **GTEx Portal (v8 eQTL/sQTL Data)**: https://www.gtexportal.org/
* **NCBI Human Reference Genome (GRCh37/hg19)**: https://www.ncbi.nlm.nih.gov/

### Sample / Demo Dataset
To demonstrate and test the computational pipeline, a small synthetic dataset (`data/toy_sample.vcf`) containing randomized genomic coordinates and dummy variants is provided in this repository. 

```bash
git clone [https://github.com/your-username/TFBS-OA-Pipeline.git](https://github.com/your-username/TFBS-OA-Pipeline.git)
cd TFBS-OA-Pipeline
pip install -r requirements.txt

To run the pipeline with the test dataset:
python scripts/01_tfbs_alignment.py --input data/toy_sample.vcf --output results/
