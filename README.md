# Faster-adapting marram grass for dune defence

**Institution(s) / Lab:** The University of Sheffield & Dunning Lab  
**Contacts:** Postdoc/Technician Name & Email  
**External code repository (if applicable):** Link to Lab GitHub Repo or `Hosted in this repo`  
**ENA BioProject accession (if applicable):** `Pending (e.g. PRJEBXXXXXX)`

---

This repository condenses your project's metadata, sample records, and analysis workflows.

### Include these:
* **`manifests/`**: 1) sample and 2) experiment and if applicable, 3) sequencing manifest files (`.tsv`, `.xlsx`)
* **`scripts/`**: Analysis scripts (R, Python, Nextflow, Snakemake, Bash) and environment files (`environment.yml`, `renv.lock`).
* **`README.md`**: Study overview, contacts, and repository accession links.

### Do not include these here:
* **Raw sequencing files** (`*.fastq.gz`, `*.bam`, `*.cram`) $\rightarrow$ Keep on HPC scratch/storage during analysis, and deposit into a relevant repository via **COPO** (`PRJEB...`) when ready.
* **Large raw instrument files or bulk archives** (`*.mzML`, `*.raw`, `*.zip`, files >50 MB) $\rightarrow$ Keep on your institutional OneDrive/shared/HPC drives during active work and deposit into a relevant repository via **COPO** when ready.


---

## Repository structure

Maintain this core layout (`manifests/` and `README.md` are required; add `scripts/`, or any other directory as needed for your project):

```text
├── README.md                  # Project overview, contacts, and ENA / external repo links
├── .gitignore                 # Blocks accidental uploads of large raw files (*.fastq.gz, *.raw, etc.)
├── manifests/
│   ├── COPO_MIAPPE_sample_manifest.xlsx  # Manifest file for samples
│   ├── COPO_MIAPPE_experiment_manifest.xlsx     # Manifest file for experiments
├── scripts/                   # Reproducible analysis scripts and environment files
```
---

## Need help?
  Email: ariata4@sheffield.ac.uk. 
  
  Training and resources: https://fair2-for-research-software.github.io/. 
  
  COPO manifest submission: https://copo-project.org/. 
