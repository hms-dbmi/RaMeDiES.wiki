# _De novo_ recurrence

<img src="https://github.com/hms-dbmi/RaMeDiES/assets/509587/d4f64e0d-6404-4f99-a3e6-4fb655559ffa" alt="ramedies_denovo_schematic" width="75%" />

## About

RamediesDN is an ultra-fast, resource-efficient algorithm for assessing whether specific genes harbor more or more deleterious _de novo_ mutations across a cohort than expected by chance. 

## Quick Run

```
python ramediesDN.py --i=/path/to/processed/variant/input
```

:warning: By default, all properly-formatted and processed files within the directory specified by `--i` will be considered. Other file types are ignored. You must remove processed input files from this directory if they are to be excluded. 

## Expected output files*
1. `*out_variant_count.txt` contains per-individual variant count distributions for basic quality control. For instance, if the mode variant count is only 2 but you see files with 50+ variants, those files may have variant calling or filtering issues. 
2. `*out_varcount_sums_DN.txt` contains per-cohort variant counts.
3. `*out_muttargs_list_DN_ID.txt` contains per-gene mutational targets for all variants present in the input VCF list.
4. `*out_DN_results.txt` contains resulting per-gene P-values with indications for genes that passed the weighted FDR of 5% and 10%. In addition, the Bonferroni correction factor (should be ~16,354) will be printed and can be used to conservatively adjust P-values and weighted Q-values.

*Output files 1, 2 and 3 will be used as input for running in [metadata mode](https://github.com/hms-dbmi/RaMeDiES/wiki/Cohort-level-de-novo-recurrence#metadata-mode). 

## Parameters

Print all parameters by running `python ramediesDN.py --help`. 

| Parameter | Description | 
| -------- | --- |
|  `-h`, `--help`         |   show help message and exit |
|  `--variant_annots <>` | Types of variants considered; 'C' for coding, 'I' for intronic. Default: `CI` |
| `--i <>`                |  Input directory containing VCFs. Must end with a forward slash (`/`). |
| `--o <>` | Prefix for the output files. Default: `DN_result` | 
|  `--no_qual_track`  |     Include if the input VCFs are already quality-controlled and/or do not include the quality control column. |
|  `--CADD_thr <>` |  Minimal CADD (raw) score allowed for coding variants. Default: 0.5 |
| `--SAI_thr <>`  | Minimal SpliceAI score for intronic regions. Default: 0.05 |
| `--MAF <>` | MAF threshold for variant filtering. Optional parameter for which the `MAF` column in VCF has to be specified. Set to -1 for the absence of the MAF filter. default -1. |
| `--FDR <>` | Comma-separated FDR thresholds for output reporting. Default: 0.05,0.1 |
| `--suppress_indels`  |   Include this argument to not count indel variants |
|  `--VCF_gzip`  |          Include this argument if VCFs are gzip-compressed |
|  `--metadata_write_mode` | Include this argument if only metadata files are needed. In a default run, the program will produce metadata files anyway. Will produce an error if paired with `--metadata_run_mode`. |
| `--N_probands <>`  | Specify the cohort size in the case of `--metadata_write_mode`. The parameter is needed only for the false diagnosis rate estimates. If set to -1, false diagnosis rate will just not be estimated. Default -1. | 
 | `--metadata_run_mode`  | Include this argument for a metadata-only run. In a default run, a directory with VCFs is specified with the `--i` parameter. In a metadata-only run, `--i` parameter is not specified and the input is given by the `--M` parameter. |
|  `--force_overwrite`   |  Include to overwrite metadata files if existing output files with the same prefix specified by `--o` are already present. If paired with `--metadata_run_mode`, this parameter has no impact. |
| `--M <>` | Comma-separated list of identifiers of metadata files. Needed only if `--metadata_run_mode` is enabled |


## Metadata mode