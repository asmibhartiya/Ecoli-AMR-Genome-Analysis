# Comparative Bioinformatics Analysis of Antimicrobial Resistance-Associated Genes in *Escherichia coli* Genomes

An undergraduate B.Tech Biotechnology portfolio project screening 10 publicly available *Escherichia coli* complete genome assemblies from NCBI using QUAST v5.3.0 (assembly quality assessment) and NCBI AMRFinderPlus v4.2.7 (via Galaxy).

> **Important Scope Notice:** This is an independent computational analysis of publicly available genomic data. It is **not** a clinical diagnostic test. Computational gene detection does not confirm phenotypic antibiotic resistance, and zero reported hits do not prove antibiotic susceptibility.

## Research Question

Which known antimicrobial-resistance-associated (AMR) genes are detected in a selected set of 10 complete *E. coli* genome assemblies, and how do the detected gene profiles differ between isolates?

## Key Findings Summary (n = 10 Isolates)

- **Total AMR gene detections:** 29 core AMR hits across **4 positive isolates** (`EC03`: 12, `EC08`: 10, `EC09`: 6, `EC07`: 1)
- **Zero reported hits:** 6 isolates (`EC01`, `EC02`, `EC04`, `EC05`, `EC06`, `EC10`)
- **Unique AMR-associated genes:** 15 across **8 antimicrobial classes** (`Aminoglycoside`, `Sulfonamide`, `Tetracycline`, `Beta-lactam`, `Macrolide`, `Phenicol`, `Trimethoprim`, `Colistin`)
- **Most prevalent genes (3/10 isolates, 30.0%):** `aph(3'')-Ib`, `aph(3')-Ia`, `aph(6)-Id`, `blaTEM-1`, `sul2`, `tet(A)`
- **Notable finding:** All 29 detected AMR genes mapped to plasmid contigs (`p14EC020a`, `p14EC020b`, `pSMS35_130`, plasmid `unnamed1`, and `pSE11-1`), including plasmid-borne `mcr-1.1` (colistin) in clinical isolate `14EC020` (`EC03`).

## Repository Structure

```text
Ecoli-AMR-Genome-Analysis/
├── README.md
├── metadata/
│   └── genome_metadata.csv
├── results/
│   ├── assembly_quality.csv
│   ├── amr_gene_detections.csv
│   └── amr_presence_absence_matrix.csv
├── figures/
│   ├── genes_per_isolate.png
│   ├── gene_presence_absence_heatmap.png
│   ├── class_distribution.png
│   └── gene_frequency.png
├── workflow/
│   └── analysis_notes.md
└── report/
    └── Ecoli_AMR_Final_Report.pdf
```

## Dataset Accessions (Retrieved 2026-12-28)

| Sample ID | Assembly Accession | Strain | Total Length (bp) | Contigs | GC (%) | AMR Hits |
|---|---|---|---:|---:|---:|---:|
| EC01 | `GCF_000005845.2` | K-12 | 4,641,652 | 1 | 50.79 | 0 |
| EC02 | `GCF_000008865.2` | sakai | 5,594,605 | 3 | 50.48 | 0 |
| EC03 | `GCF_002853715.1` | 14EC020 | 5,145,882 | 3 | 50.70 | 12 |
| EC04 | `GCF_000013265.1` | UTI89 | 5,179,971 | 2 | 50.61 | 0 |
| EC05 | `GCF_003697165.2` | ATCC 11775 | 5,034,834 | 2 | 50.64 | 0 |
| EC06 | `GCF_000210475.1` | ETEC H10407 | 5,325,888 | 5 | 50.69 | 0 |
| EC07 | `GCF_000010385.1` | SE11 | 5,155,626 | 7 | 48.87 Mb N50 / 50.74 | 1 |
| EC08 | `GCF_000019645.1` | SMS-3-5 | 5,215,377 | 5 | 50.49 | 10 |
| EC09 | `GCF_003018455.1` | 97-3250 | 6,156,163 | 3 | 50.58 | 6 |
| EC10 | `GCF_053078305.1` | 48 | 6,250,413 | 5 | 50.49 | 0 |

## Reproducible Workflow

1. Download the 10 *E. coli* RefSeq genomic FASTA files from [NCBI Datasets](https://www.ncbi.nlm.nih.gov/datasets/) using the accessions above (do not commit large FASTA files directly to GitHub).
2. Run **QUAST** in [Galaxy](https://usegalaxy.org/) on datasets 12–21 to collect assembly statistics (`Total length`, `# contigs`, `N50`, `GC (%)`).
3. Run **NCBI AMRFinderPlus** in Galaxy (nucleotide mode) consistently across all 10 assemblies; record exact tool and database versions from Galaxy history before publication.
4. Curate all 22 AMRFinderPlus output columns and construct the gene-by-isolate `1`/`0` presence/absence matrix (`results/amr_presence_absence_matrix.csv`).
5. Generate figures (`figures/`) and compile the final report (`report/Ecoli_AMR_Final_Report.pdf`).

## Limitations

- Computational gene presence does not establish expression or clinical resistance.
- Zero detected hits do not prove susceptibility (coverage, database version, and assembly gaps can affect screening).
- Five isolates lack collection source/date metadata in the current record.
- Small sample size (`n = 10`) is not representative of global *E. coli* diversity.

## CV Summary Bullets

- Curated and audited 10 complete *Escherichia coli* RefSeq genome assemblies from NCBI, recording accessions, BioSample IDs, and metadata.
- Performed assembly quality assessment using QUAST and screened genomes for AMR-associated genes using NCBI AMRFinderPlus in Galaxy.
- Extracted and verified 29 plasmid-associated AMR gene detections across 15 unique genes and 8 antimicrobial classes, flagging partial (`PARTIALX`) and variant (`BLASTX`) hits.
- Built a dynamic Google Sheets analytical dashboard, presence/absence heatmap, publication-ready Python/Matplotlib figures, and a reproducible GitHub documentation package.
