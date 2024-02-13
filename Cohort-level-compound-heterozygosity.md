# Compound heterozygous variant recurrence

![github_comphet](https://github.com/hms-dbmi/RaMeDiES/assets/509587/82f4cea2-16f3-4a4f-8a8e-79982c631ee3)


## :cyclone: About

RamediesCH is used to assess whether specific genes harbor more or more deleterious compound heterozygous variant configurations across a cohort than expected by chance. 

## :cyclone: Quick Run

```bash
python ramediesCH.py --i=/path/to/processed/variant/input/
```

> :warning: Processed input variant files *must include* the inheritance column with `mom` or `dad` specified per variant. 
> 
> :warning: By default, all properly-formatted and processed files within the directory specified by `--i` will be considered. **You MUST REMOVE processed input files from this directory that correspond to individuals from families with genetic evidence of consanguinity.** 
> 
> :warning: The path specified by `--i` must end in a forward slash `/`.

## :cyclone: Expected Output Files

1. `{prefix}_CH_result.txt` contains resulting per-gene unadjusted P-values, indications for genes that passed the specified FDR thresholds, and the Bonferroni correction factor (should be ~16,354, the number of non-overlapping autosomal protein-coding genes) to be used to conservatively adjust P-values.

2. `{prefix}_variant_count.txt` contains per-individual variant count distributions (by inheritance and by variant type) to enable basic outlier-detection quality control.

3. `{prefix}_mutnum_prod_dist_CH.txt` contains per-individual variant *pair* counts (e.g., coding SNV from mom paired with intronic indel from dad) to enable further outlier-detection quality control. 

The following two summary statistics output files are created by default and can be used as input for running in [meta-analysis mode](https://github.com/hms-dbmi/RaMeDiES/wiki/Cohort-level-compound-heterozygosity#meta-analysis-mode).

4. `{prefix}_mutnum_prod_CH.txt` contains per-cohort variant *pair* counts (by variant type) 

5. `{prefix}_muttargs_CH.txt` contains per-gene sums of mutational targets for all compound heterozygous variants present in the input variant files

Details about each of these output files are listed below in the [Output File Details](https://github.com/hms-dbmi/RaMeDiES/wiki/Cohort-level-compound-heterozygosity#output-file-details) section.

## :cyclone: Parameters

Print all parameters by running `python ramediesCH.py --help`.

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
--i=/full/path/to/preprocessed/variant/files/from/dataset1/ \
--o=dataset1

python ramediesCH.py \
--metadata_write_mode \
--i=/full/path/to/preprocessed/variant/files/from/dataset2/ \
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
>  * `/path/to/first/dataset1_mutnum_prod_CH.txt`
>  * `/path/to/first/dataset1_muttargs_CH.txt`
>  * `/path/to/second/dataset2_mutnum_prod_CH.txt`
>  * `/path/to/second/dataset2_muttargs_CH.txt`

## :cyclone: Output File Details

1. `{prefix}_CH_result.txt` contains a header with the variant types considered, the Bonferroni correction factor, and rows for every gene that contained 1+ compound heterozygous variants in the starting dataset(s) with the following nine tab-delimited columns: 
   1. `ind_list`: comma-separated list of input filenames where compound heterozygous variants in this gene have been observed
   2. `ens_id`: Ensembl gene ID
   3. `gene_id`: HGNC gene name
   4. `p_val`: uncorrected P-value
   5. `p_cond`: uncorrected P-value conditional on the observation of 1+ compound heterozygous variant pairs in this gene across the cohort. These p-values are expected to be uniformly distributed under the null. 
   6. `p_ch`: probability of observing 1+ compound heterozygous variant pairs in this gene
   7. `pois_lambda`: expected number of compound heterozygous variant pairs to land in this gene
   8. `false_diag_rate`: rounded upper bound for the number of expected false diagnoses associated with this gene
   9. `variant_info`: comma-separated values for each compound heterozygous variant pair in this gene. Each value contains the following pipe-limited information: 
      1. variant chromosome
      2. _first_ variant position on chromosome & _second_ variant position on chromosome
      3. _first_ variant reference allele & _second_ variant alternate allele
      4. _first_ variant alternate allele & _second_ variant alternate allele
      5. two-letter code specifying the _first_ variant type (`CS` = coding SNV, `CI` = coding indel, `IS` = intronic SNV, `II` = intronic indel) & two-letter code specifying the _second_ variant type
      6. _first_ variant functionality score & _second_ variant functionality score
      7. _first_ variant inheritance & _second_ variant inheritance
      8. input variant file name
   10. `FDR`: 'True' or 'False' indicating whether a gene passed the FDR control at each threshold specified

2. `{prefix}_variant_count.txt` contains a header with the variant types considered and functionality score and MAF thresholds applied, and eight tab-delimited rows with four columns each: 
   1. `inheritance`: `M` for maternal and `P` for paternal
   2. `variant_type`: a two-letter code specifying the variant type: `CS` = coding SNV, `CI` = coding indel, `IS` = intronic SNV, `II` = intronic indel
   3. `variant_count`: comma-separated list of the number of variants of this type and inheritance per proband
   4. `frequency`: the number of samples containing 1+ variants of this type and inheritance

3. `{prefix}_mutnum_prod_dist_CH.txt` contains sixteen rows with the following four tab-delimited columns each:
   1. `maternal_variant_type`: two-letter code specifying the type of **maternally**-inherited variant (`CS`, `CI`, `IS`, or `II` as above) 
   2. `paternal_variant_type`: two-letter code specifying the type of **paternally**-inherited variant (`CS`, `CI`, `IS`, or `II` as above) 
   3. `variant_count`: comma-separated list of *PRODUCTS* (count of maternally inherited variants of specified type) x (count of paternally inherited variants of specified type) per proband
   4. `frequency`: the number of samples containing 1+ _compound heterozygous variant pairs_ of this type and inheritance

4. `{prefix}_mutnum_prod_CH.txt` contains sixteen rows with the following three tab-delimited columns each: 
   1. `maternal_variant_type`: two-letter code specifying the type of **maternally**-inherited variant (`CS`, `CI`, `IS`, or `II` as above) 
   2. `paternal_variant_type`: two-letter code specifying the type of **paternally**-inherited variant (`CS`, `CI`, `IS`, or `II` as above) 
   3. `variant_count`: total sum of *PRODUCTS* (count of maternally inherited variants of specified type) x (count of paternally inherited variants of specified type) per proband across the entire cohort

5. `{prefix}_muttargs_CH.txt` contains sixteen tab-delimited rows for every gene, each with three columns:
   1. `variant_type`: FOUR-letter code specifying the type of variant _pair_ (`CSCS`, `CSCI`, `CSIS`, `CSII`, `CICS`, `CICI`, `CIIS`, `CIII`, `ISCS`, `ISCI`, `ISIS`, `ISII`, `IICS`, `IICI`, `IIIS`, and `IIII`)
   2. `ens_id`: Ensembl gene ID
   3. `muttargs`: comma-separated list of compound heterozygous mutational targets computed for each variant pair of the specified type in the specified gene

