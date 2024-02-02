# _De novo_ recurrence

<img src="https://github.com/hms-dbmi/RaMeDiES/assets/509587/d4f64e0d-6404-4f99-a3e6-4fb655559ffa" alt="ramedies_denovo_schematic" width="75%" />

## About
RamediesDN is an ultra-fast, resource-efficient algorithm for assessing whether specific genes harbor more or more deleterious _de novo_ mutations across a cohort than expected by chance. 

## Quick Run
By default, all files within the directory specified by `--i` will be considered; you must remove files from this directory if they are to be excluded. 

```
python ramediesDN.py --i=/path/to/processed/variant/input
```

## Expected output files*
1. `*out_variant_count.txt` contains per-individual variant count distributions for basic quality control. For instance, if the mode variant count is only 2 but you see files with 50+ variants, those files may have variant calling or filtering issues. 
2. `*out_varcount_sums_DN.txt` contains per-cohort variant counts.
3. `*out_muttargs_list_DN_ID.txt` contains per-gene mutational targets for all variants present in the input VCF list.
4. `*out_DN_results.txt` contains resulting per-gene P-values with indications for genes that passed the weighted FDR of 5% and 10%. In addition, the Bonferroni correction factor (should be ~16,354) will be printed and can be used to conservatively adjust P-values and weighted Q-values.

*Output files 1, 2 and 3 will be used as input for running in [metadata mode](https://github.com/hms-dbmi/RaMeDiES/wiki/Cohort-level-de-novo-recurrence#metadata-mode). 

## Parameters

To print all parameters, run 

```
> python ramediesDN.py --help
usage: ramediesDN.py [-h] [--variant_annots VARIANT_ANNOTS] [--i I] [--M M]
                     [--o O] [--CADD_thr CADD_THR] [--SAI_thr SAI_THR]
                     [--FDR FDR] [--MAF MAF] [--N_probands N_PROBANDS]
                     [--suppress_indels] [--VCF_gzip] [--metadata_write_mode]
                     [--metadata_run_mode] [--force_overwrite]
                     [--no_qual_track]
```

## Metadata mode