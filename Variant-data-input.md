







## :cyclone: About

Our RaMeDiES statistical tools require specifically-formatted variant files *for each patient in your dataset*. Here we provide details about the input file format and scripts for processing your variant files for use with our framework. 

## :cyclone: Variant file format
The input files for all RaMeDiES tools must have the following eleven tab-delimited columns (named accordingly, but in any order). Other columns, misnamed columns, and lines beginning with `#` will be ignored.

| column name | description | example value | 
| ------ | --- | --- | 
| `ensembl_gene_id` | Ensembl canonical gene ID without version suffix | `ENSG00000087884` | 
| `chromosome` | chromosome name in Ensembl format | `11` | 
| `1-indexed_location` | variant position according to genome build GRCh38/hg38 | `77872333` |
| `ref_allele` | reference allele of variant | `A` | 
| `alt_allele` | alternate allele of variant | `G` | 
| `consequence` | `,`- or `&`-delimited Ensembl VEP (Variant Effect Predictor) consequences *which must be found* in the `VEP_cons_dict` dictionary in `cfg.py` | `intron_variant,3_prime_UTR_variant` | 
| `inherited_from` | variant inheritance; must be one of `mom`, `dad`, `neither` or an empty string ` ` (indicating a _de novo_) | `dad` | 
| `CADD-raw` | CADD v1.6 raw score (i.e., not Phred-scaled) | `1.80659` | 
| `MAF` | gnomAD popmax minor allele frequency, -1 indicates not present | `-1` | 
| `SpliceAI_acceptor-gain-score` | SpliceAI acceptor gain delta score | `0.0` | 
| `SpliceAI_acceptor-loss-score` | SpliceAI acceptor loss delta score | `0.0` | 
| `SpliceAI_donor-gain-score` | SpliceAI donor gain delta score | `0.0` | 
| `SpliceAI_donor-loss-score` | SpliceAI donor loss delta score | `0.0` | 
| `DenovoMutationRate` | comma-separated Roulette mutation rate estimate and quality track | `8.16e-14,high` |


 


The genome-wide SNV/indel variants we use in our work (and have seen across cohorts) are in Variant Calling Format (VCF). These files are easily parseable and formatted according to [well-documented specifications](https://samtools.github.io/hts-specs/VCFv4.3.pdf), and [many tools exist](https://samtools.github.io/bcftools/bcftools.html) for rapidly querying and filtering VCF files. 

that we generate from jointly-called trios VCFs 