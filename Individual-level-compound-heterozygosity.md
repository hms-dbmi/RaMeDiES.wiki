# Individual-level compound heterozygosity

![github_comphet_ind](https://github.com/hms-dbmi/RaMeDiES/assets/509587/bceaef37-5fd1-454d-98ae-171f75a269e8)

## :cyclone: About

RamediesCH_IND is an algorithm for individual-level inference of **monogenic** causes of suspected recessive disorders. This model differs from the other two statistical models in the RaMeDiES suite (ramediesDN and ramediesCH) as follows: 

* Although the other models may theoretically infer digenic causes of disease, ramediesCH_IND explicitly assumes that only up to *one* gene with compound heterozygous variants may be responsible for a recessive disorder. 
* The other models gain power with increasing cohort sizes, whereas ramediesCH_IND loses power when applied to larger cohorts due to conservative multiple test correction.
* RamediesCH_IND is more powerful in a single-individual case and may produce better ranked lists, even across cohorts of 100s of individuals.

## :cyclone: Quick Run

```bash
python ramediesCH_IND.py --i=/path/to/processed/variant/input/
```

> :warning: Processed input variant files *must include* the inheritance column with `maternal` or `paternal` specified per variant. 
> 
> :warning: By default, all properly-formatted and processed files within the directory specified by `--i` will be considered. **You MUST REMOVE processed input files from this directory that correspond to individuals from families with genetic evidence of consanguinity.** 
> 
> :warning: The path specified by `--i` must end in a forward slash `/`.

## :cyclone: Expected Output File

Only one output file, `{prefix}_CH_IND_result.txt` is produced, with a header containing the Bonferroni correction factor and one row for each gene containing a compound heterozygous variant pair in a patient with the following eight tab-delimited columns each: 
1. `ind_id`: input filename where this compound heterozygous variant pair was observed
2. `ens_id`: Ensembl gene ID
3. `gene_id`: HGNC gene name
4. `p_val`: uncorrected P-value
5. `p_cond` uncorrected P-value conditional on the observation of a compound heterozygous variant pair; these values are expected to be uniformly distributed under the null. 
6. `y_stat`: compound heterozygous variant mutational target of the least expected compound heterozygous variant observed in this individual
7. `pois_lambda`: expected count of compound heterozygous variant pairs in this individual
8. `variant_info`: pipe-delimited standard VCF information, variant type (first variant) & variant type (second variant), variant functionality score (first variant) & variant functionality score (second variant), inheritance (first variant) & inheritance (second variant), VCF name

## :cyclone: Parameters

| Parameter | Description | 
| --- | --- | 
| `-h`, `--help` | Show help message and exit | 
| `--variant_annots` <> | Types of variants considered; `C` for coding, `I` for intronic. Default: `CI` | 
| `--i` <> | Input directory containing [preprocessed variant files](https://github.com/hms-dbmi/RaMeDiES/wiki/Variant-data-input). Must end with a forward slash `/`. |
| `--o` <> | Prefix for the output files. Default: `out` |
| `--no_qual_track` | Do not use the Roulette-derived quality control column for filtering. This flag should be used only if the input variant files have already been QCed and contain highly-confident variants. |
| `--CADD_thr <>` | :exclamation: Minimal CADD (non-Phred-scaled) score allowed for coding variants. Default: 1.5 | 
| `--SAI_thr <>` | :exclamation: Minimal SpliceAI score allowed for intronic variants. Default: 0.15 | 
| `--MAF <>` | :exclamation: Maximal MAF (minor allele frequency) allowed for all variants. A "MAF" column must be present in the preprocessed variant files. Default: -1 (no filter) | 
| `--suppress_indels <>` | Flag to exclude indel variants | 
| `--VCF_gzip` | Flag indicating that input variant files are gzip-compressed | 
| `--force_overwrite` | Overwrite existing output files if they already exist. This flag has no impact if `--metadata_run_mode` is enabled. | 

:exclamation: We highly recommend imposing variant functionality and MAF constraints, because the expected number of inherited, rare variants per gene (that could contribute to a compound heterozygous configuration) increases with more lenient variant functionality constraints. We filter by CADD and SpliceAI scores in our implementation, but you can change this by [customizing the configuration file](https://github.com/hms-dbmi/RaMeDiES/wiki/Custom-configuration). 