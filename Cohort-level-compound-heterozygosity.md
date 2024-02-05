# Cohort-level compound heterozygosity

PIC HERE

## :cyclone: About

RamediesCH is used to assess whether specific genes harbor more or more deleterious compound heterozygous variant configurations across a cohort than expected by chance. 

## :cyclone: Quick Run

```bash
python ramediesCH.py --i=/path/to/processed/variant/input/
```

> :warning: Processed input variant files *must include* the inheritance column with `maternal` or `paternal` specified per variant. 
> 
> :warning: By default, all properly-formatted and processed files within the directory specified by `--i` will be considered. **You MUST REMOVE processed input files from this directory that correspond to individuals from families with genetic evidence of consanguinity.** 
> 
> :warning: The path specified by `--i` must end in a forward slash `/`.

## :cyclone: Expected Output Files

1. `{prefix}_out_CH_result.txt` contains resulting per-gene unadjusted P-values, indications for genes that passed the specified FDR thresholds, and the Bonferroni correction factor (should be ~16,354, the number of non-overlapping autosomal protein-coding genes) to be used to conservatively adjust P-values.

2. `{prefix}_out_variant_count.txt` contains per-individual variant count distributions (by inheritance and by variant type) to enable basic outlier-detection quality control.

3. `{prefix}_out_mutnum_prod_dist_CH.txt` contains per-individual variant *pair* counts (e.g., coding SNV from mom paired with intronic indel from dad) to enable further outlier-detection quality control. 

The following two summary statistics output files are created by default and can be used as input for running in [meta-analysis mode](https://github.com/hms-dbmi/RaMeDiES/wiki/Cohort-level-compound-heterozygosity#meta-analysis-mode).

4. `{prefix}_out_mutnum_prod_CH.txt` contains per-cohort variant *pair* counts (by variant type) 

5. `{prefix}_out_muttargs_CH.txt` contains per-gene sums of mutational targets for all compound heterozygous variants present in the input variant files

Details about each of these output files are listed below in the [Output File Details](https://github.com/hms-dbmi/RaMeDiES/wiki/Cohort-level-compound-heterozygosity#output-file-details) section.

## :cyclone: Parameters

Print all parameters by running `python ramediesCH.py --help`.

| Parameter | Description | 
| --- | --- | 
| `-h`, `--help` | Show help message and exit | 
| `--variant_annots` <> | Types of variants considered; `C` for coding, `I` for intronic. Default: `CI` | 
| `--i` <> | Input directory containing preprocessed VCFs. Must end with a forward slash `/`. |
| `--o` <> | Prefix for the output files. Default: `out` |
| `--no_qual_track` | Do not output the quality control column; use this if the input variant files have already been QCed. | 
| `--CADD_thr <>` | :exclamation: Minimal CADD (non-Phred-scaled) score allowed for coding variants. Default: 1.5 | 
| `--SAI_thr <>` | :exclamation: Minimal SpliceAI score allowed for intronic variants. Default: 0.15 | 
| `--MAF <>` | :exclamation: Maximal MAF (minor allele frequency) allowed for all variants. A "MAF" column must be present in the preprocessed variant files. Default: -1 (no filter) | 
| `--suppress_indels <>` | Flag to exclude indel variants | 
| `--VCF_gzip` | Flag indicating that input variant files are gzip-compressed | 
| `--metadata_write_mode` | Flag to output *only* meta-analysis files (see items 4 and 5 in []() section). These files are output by default. Will produce an error if paired with `--metadata_run_mode`. | 
| `--N_probands <>` | If `--metadata_write_mode` is enabled, this parameter indicates the number of probands and is required for downstream false diagnosis rate estimates. Default: -1 (no false diagnosis rates estimated) | 
| `--force_overwrite` | Overwrite existing output files if they already exist. This flag has no impact if `--metadata_run_mode` is enabled. | 
| `--metadata_run_mode` | Run a meta-analysis on the summary statistics files produced by default or when `--metadata_write_mode` was enabled. If this flag is set, `--i` is ignored, and parameter `--M` must be set. | 
| `--M <>` | Comma-separated list of full paths to summary statistics output files. Required if `--metadata_run_mode` is enabled. | 

:exclamation: We highly recommend imposing variant functionality and MAF constraints, because ramediesCH assumes that a single gene harbors at most one compound heterozygous variant pair in any given individual. The expected number of inherited, rare variants per gene (that could contribute to a compound heterozygous configuration) increases with more lenient variant functionality constraints. Note that these constraints are stricter in the compound heterozygous case than those applied in the _de novo_ case. We filter by CADD and SpliceAI scores in our implementation, but you can change this by [customizing the configuration file](https://github.com/hms-dbmi/RaMeDiES/wiki/Custom-configuration). 

## :cyclone: Meta-Analysis Mode

### :earth_americas: Producing Summary Statistics

By default, summary statistics files are produced when running ramediesCH on a collection of individual variant files. You can produce these same files with no other output by running `--metadata_write_mode`. Suppose you have two datasets that you would like to analyze together to uncover significant recessive disease genes: the first (`dataset1`) includes exomes with known poor indel calling quality, and the second (`dataset2`) includes high quality genomes. 

```bash
python ramediesCH.py \
--metadata_write_mode \
--variant_annots=C \
--suppress_indels \
--i=/full/path/to/preprocessed/VCFs/from/dataset1/ \
--o=dataset1

python ramediesCH.py \
--metadata_write_mode \
--i=/full/path/to/preprocessed/VCFs/from/dataset2/ \
--o=dataset2
```

This produces shareable files `dataset1_out_mutnum_prod_CH.txt`, `dataset1_out_muttargs_CH.txt`, `dataset2_out_mutnum_prod_CH.txt` and `dataset2_out_muttargs_CH.txt`.

> :warning: The same variant thresholds (`--CADD_thr`, `--SAI_thr`, `--MAF`) must be applied when producing the summary statistics to be used in a meta-analysis. This information is available in the headers of these output files. 
> 
> :warning: A single dataset cannot contain both exome and genome data (as the intronic variant counts will pertain to only a subset of the data). 

### :earth_africa: Running a Meta-Analysis 

You can jointly analyze summary statistics obtained from these two different datasets by running 

```bash
python ramediesCH.py \
--metadata_run_mode \
--N_probands=2000 \
--M=/path/to/first/dataset1,/path/to/second/dataset2 \
--o=joint \
--FDR=0.01,0.05,0.1
```

This will produce an output file `joint_out_CH_result.txt` with a ranked list of genes containing compound heterozygous variants across both datasets together.  

> :warning: Parameter `--M` must contain paths to directories *but end with the prefix used for the output files*. The parameter above expects four files in the following locations: 
>  * `/path/to/first/dataset1_out_mutnum_prod_CH.txt`
>  * `/path/to/first/dataset1_out_muttargs_CH.txt`
>  * `/path/to/second/dataset2_out_mutnum_prod_CH.txt`
>  * `/path/to/second/dataset2_out_muttargs_CH.txt`

## :cyclone: Output File Details
