# snakemake-fastq-qc

A small Snakemake workflow for paired FASTQ files: read statistics, quality trimming with fastp, a fixed-size
subsample and a summary table. Each rule has a conda environment with one pinned tool.

## Run it

    snakemake --cores 2 --software-deployment-method conda

It runs on the two made-up samples in `test-data/`. For your own, list them in `config/samples.tsv`:

| sample | fq1 | fq2 |
| --- | --- | --- |
| DEMO1 | test-data/DEMO1_R1.fastq.gz | test-data/DEMO1_R2.fastq.gz |

Settings are in `config/config.yaml`.

## Results

For each sample, in `results/<sample>/`:

- `raw_stats.tsv` and `trimmed_stats.tsv`: read statistics before and after trimming (SeqKit)
- `trimmed_R1.fastq.gz`, `trimmed_R2.fastq.gz`, `fastp.json`, `fastp.html`: trimmed reads and fastp's reports
- `lengths.tsv`: length and GC of each trimmed read
- `subsample_R1.fastq`, `subsample_R2.fastq`, `composition.tsv`: a fixed number of read pairs and their bases (seqtk)

`results/summary.tsv` has every sample's statistics in one table.

The reads in `test-data/` are random sequences made for testing. They come from no person or organism.
## Licence

[Apache](LICENSE)
