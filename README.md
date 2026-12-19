# HW3: Eukaryotic RNA-seq Snakemake Workflow

Reproducible Snakemake workflow for processing human RNA-seq data (`hg38`/`GRCh38`).

## Project Structure
- `workflow/` - Snakefile, Conda environment definitions (`envs/`), and helper scripts (`scripts/`).
- `config/` - Configuration file (`config.yaml`) and sample sheet.
- `resources/` - Reference genome, transcriptome, and annotations (not tracked in Git).
- `data/` - Raw and trimmed sequencing reads (not tracked in Git).
- `results/` - Quality control reports, alignments, and quantification tables (not tracked in Git).

## Execution

1. Clone the repository and navigate into the project directory:
   ```bash
   git clone https://github.com/1cete/Eukaryotic_RNA-seq_analysis.git
   cd Eukaryotic_RNA-seq_analysis

   bash workflow/scripts/prepare_data.sh
   ```

2. Ensure Snakemake and Conda/Mamba are available, and configure sample paths in `config/config.yaml`.

3. Run the workflow (dry-run first to verify):
```bash
snakemake -n
snakemake --use-conda --cores 4
```

---

## HW4: Downstream RNA-seq Analysis (*Danio rerio* *Tbx5* KO vs WT)

Downstream analysis (featureCounts vs. Kallisto comparison, DESeq2 differential expression, GO BP ORA, and MSigDB Hallmark GSEA) was performed on *Danio rerio* (`GRCz11.113`) *Tbx5* KO vs. WT (`D0`) RNA-seq data.

All HW4 files are located in the `HW4/` directory:
* `HW4/report.Rmd` and `HW4/report.html` – reproducible R Markdown source and rendered HTML report.
* `HW4/samples.csv` – sample metadata.
* `HW4/*.csv` – quantification comparison metrics, DESeq2 results, DEG summaries, and ORA/GSEA tables.
