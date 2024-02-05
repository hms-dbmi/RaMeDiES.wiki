# Cohort-level compound heterozygosity

PIC HERE

## :sparkles: About

RamediesCH is used to assess whether specific genes harbor more or more deleterious compound heterozygous variant configurations across a cohort than expected by chance. 

## :sparkles: Quick Run

```bash
python ramediesCH.py --i=/path/to/processed/variant/input/
```

:warning: Processed input variant files *must include* the inheritance column with `maternal` or `paternal` specified per variant. 

:warning: By default, all properly-formatted and processed files within the directory specified by `--i` will be considered. **You MUST REMOVE processed input files from this directory that correspond to individuals from families with genetic evidence of consanguinity.** 

:warning: The path specified by `--i` must end in a forward slash `/`.

## :sparkles: Expected Output Files

1. `{prefix}_out_CH_result.txt` contains resulting per-gene unadjusted P-values and the Bonferroni correction factor (should be ~16,354) to be used to conservatively adjust P-values.

2. `{prefix}_out_variant_count.txt` contains per-individual variant count distributions (by inheritance and by variant type) to enable basic outlier-detection quality control.

3. `{prefix}_out_mutnum_prod_dist_CH.txt` contains per-individual variant *pair* counts (e.g., coding SNV from mom paired with intronic indel from dad) to enable further outlier-detection quality control. 

The following two summary statistics output files are created by default and can be used as input for running in [meta-analysis mode](https://github.com/hms-dbmi/RaMeDiES/wiki/Cohort-level-compound-heterozygosity#meta-analysis-mode).

4. `{prefix}_out_mutnum_prod_CH.txt` contains per-cohort variant *pair* counts (by variant type) 

5. `{prefix}_out_muttargs_CH.txt` contains per-gene sums of mutational targets for all compound heterozygous variants present in the input variant files

Details about each of these output files are listed below in the [Output File Details](https://github.com/hms-dbmi/RaMeDiES/wiki/Cohort-level-compound-heterozygosity#output-file-details) section.

## :sparkles: Parameters

Print all parameters by running `python ramediesCH.py --help`.

| Parameter | Description | 
| --- | --- | 


## :sparkles: Meta-Analysis Mode

## :sparkles: Output File Details
