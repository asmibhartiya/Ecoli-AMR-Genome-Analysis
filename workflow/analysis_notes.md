# Analysis Notes & Data Provenance

## Galaxy Dataset-to-Isolate Mapping

- Dataset 12 (`Galaxy43`, header-only 0-hit TSV): User-confirmed `EC01` (`GCF_000005845.2`, `K-12`).
- Dataset 13: Empty / 0-hit report confirmed by analyst as `EC02` (`GCF_000008865.2`, `sakai`).
- Dataset 14 (`Galaxy39` + `Galaxy40` FASTA): Verified `EC07` (`GCF_000010385.1`, `SE11`) via plasmid `NC_011419.1` (`pSE11-1`).
- Dataset 15 (`Galaxy37`, header-only 0-hit TSV): User-confirmed `EC04` (`GCF_000013265.1`, `UTI89`).
- Dataset 16 (`Galaxy35`): Verified `EC08` (`GCF_000019645.1`, `SMS-3-5`) via plasmid `NC_010488.1` (`pSMS35_130`).
- Dataset 17 (`Galaxy33`, header-only 0-hit TSV): User-confirmed `EC06` (`GCF_000210475.1`, `ETEC H10407`).
- Dataset 18 (`Galaxy31` + `Galaxy32` FASTA): Verified `EC03` (`GCF_002853715.1`, `14EC020`) via plasmids `NZ_CP024139.1` (`p14EC020a`) and `NZ_CP024140.1` (`p14EC020b`).
- Dataset 19 (`Galaxy29` + `Galaxy30` FASTA): Verified `EC09` (`GCF_003018455.1`, `97-3250`) via plasmid `NZ_CP027600.1` (`unnamed1`).
- Dataset 20 (`Galaxy27`, header-only 0-hit TSV): User-confirmed `EC05` (`GCF_003697165.2`, `ATCC 11775`).
- Dataset 21 (`Galaxy25`, header-only 0-hit TSV): User-confirmed `EC10` (`GCF_053078305.1`, `48`). Exact duplicate upload `Galaxy25 (1)` excluded.

## Method Notes & Quality Flags

- **Nucleotide mode:** `Protein id`, `HMM accession`, and `HMM description` columns are `NA` across all 29 hits (expected for AMRFinderPlus nucleotide screening).
- **Partial hit:** `EC09` `aph(6)-Id` is `PARTIALX` (`247/278` aa, `88.85%` coverage, `100.00%` identity).
- **Near-exact hit:** `EC08` `aph(3'')-Ib` is `BLASTX` (`267/267` aa, `100.00%` coverage, `99.63%` identity).
- **Tool/Database Versions:** Fill in exact Galaxy QUAST version and AMRFinderPlus version/database release date before final submission.

## Galaxy Tool Versions
- **QUAST:** Version 5.3.0 (Galaxy dataset 22)
- **ncbi-amrfinderplus:** Version 4.2.7 (nucleotide mode)
