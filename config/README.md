## Sample sheet

List your samples in `config/samples.tsv`, a tab-separated file with one row for each sample:

| sample | fq1 | fq2 |
| --- | --- | --- |
| DEMO1 | test-data/DEMO1_R1.fastq.gz | test-data/DEMO1_R2.fastq.gz |

- `sample`: a unique name, used for the result folder `results/<sample>/`
- `fq1`, `fq2`: the gzipped FASTQ files with the first and second reads of each pair

Paths are relative to the directory you run Snakemake in. The two samples listed by default are made-up test data
from the workflow's repository, so replace them with your own.

## Settings

Set the trimming thresholds and the subsample in `config/config.yaml`. Every setting must be present:

- `samples`: path to the sample sheet
- `min_mean_quality`: reads with a mean quality under this are dropped
- `min_length`: reads shorter than this after trimming are dropped
- `subsample_pairs`: how many read pairs of each sample to keep in the subsample
- `subsample_seed`: the random seed that chooses those pairs
