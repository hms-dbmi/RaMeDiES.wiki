:construction: This page is still under construction! :construction:

## Why analyze pathways?
Genes involved in the :small_orange_diamond:**same molecular pathway**:small_orange_diamond: ("functional unit") are frequently involved in :small_blue_diamond:**similar patient phenotypic presentations**:small_blue_diamond:. *This means* that we might draw statistical power from multiple independent, deleterious variants in the same **functional units**, rather than just in the **same genes** !

## We must still be cautious...
However, *such an approach should be pursued with caution*, as patient phenotypes stemming from changes to different genes in the same functional unit may vary to a great extent. **Such differences in patient presentations may render the clinical evaluations and therapeutic potential of statistically significant findings virtually impossible.** 

# Our approach
To mitigate this issue, we first initially consider groups of patients with similar phenotypes, and then within each of these groups, assess the overrepresentation of deleterious mutations across established biological pathways.

![github_pathways](https://github.com/hms-dbmi/RaMeDiES/assets/509587/1efb15d5-af6a-4376-a3b6-d905f5124bcd)

## :cyclone: Step 1: Compute semantic similarity of patients' phenotypes using Phrank

We compute all-against-all semantic similarity of patients' HPO phenotype terms using [Phrank](https://pubmed.ncbi.nlm.nih.gov/29997393/), for which [open-source code](https://bitbucket.org/bejerano/phrank/src/master/) is available. 

1. Download the relevant [Phrank Python scripts](https://bitbucket.org/bejerano/phrank/src/master/) from Bitbucket into this working directory as follows:
   ```bash
   RAMEDIES_REPO=/full/path/to/github/repo/RaMeDiES
   mkdir -p $RAMEDIES_REPO/phrank
   wget -O $RAMEDIES_REPO/phrank/__init__.py https://bitbucket.org/bejerano/phrank/raw/7e0adbbe07cb12589ddba730565d283f6f06507e/phrank/__init__.py
   wget -O $RAMEDIES_REPO/phrank/utils.py https://bitbucket.org/bejerano/phrank/raw/7e0adbbe07cb12589ddba730565d283f6f06507e/phrank/utils.py

   ```
 
2. Create a tab-delimited file (called `test_patient_hpoterms.tsv` in our implementation) with the following columns: 
   * **Required:** `sample_id` corresponding to a unique patient, e.g., UDN123456 
   * **Required:** `hpo_id` with no spaces and prefixed with "HP:", e.g., HP:0004209
   * (optional) `affected_status` with a string indicating `affected`, `unaffected`, or `unknown`; only affected patients are considered
   * (optional) `hpo_name` full name of HPO term, e.g., `Clinodactyly of the 5th finger`
   * (optional) `hpo_status` indicating if the HPO term is present (True) or absent (False); only True terms are considered
   * (optional) `quality_flag` indicating PASS if the HPO terms should be considered; some artifactual HPO terms or those obtained from questionable procedures can be excluded; only PASS terms are considered

```python
def pairwise_phrank_similarity(hpo_file='udn_patient_hpoterms.tsv', out_file='udn_pairwise_similarity.tsv'):
    """
    :param hpo_file: tab-delimited file with patient_id, affected_status, hpo_id, hpo_name, status (True or False), quality_flag (PASS or False)
    :param out_file: full path to a file where tab-delimited pairwise similarity scores should be written
    :return: ALL-AGAINST-ALL phenotype comparisons of all patients with 1+ positive HPO terms from hpo_file
    """

    # how well does this gene match the patient's phenotypes?
    phrank_instance = create_phrank_instance(config.data_path + 'phrank/pheno_to_disease_2021-11-22.txt',
                                             config.data_path + 'phrank/gene_to_disease_2021-11-22.txt',
                                             config.data_path + 'phrank/phenotype_to_gene_2021-11-22.txt',
                                             config.data_path + 'phrank/hpo_dag_2021-11-22.txt')

    # first, get all the HPO terms per affected individual
    proband_to_hpos = hpo_from_hpofile(hpo_file)  # dictionary of patient_id -> {hpo_id1, hpo_id2, ...}

    udn_ids = sorted([udn_id for udn_id, hpo_set in proband_to_hpos.items() if len(hpo_set) > 0])

    outhandle = open(out_file, 'w')
    outhandle.write('\t'.join(['normalized_pairwise_similarity', 'raw_pairwise_similarity',
                               'sorted_patient_max', 'patient1', 'patient2'])+'\n')

    for i in range(len(udn_ids)):
        for j in range(i, len(udn_ids)):
            if i < j:
                pairwise, patient1max, patient2max = patient_pheno_match(
                    proband_to_hpos.get(udn_ids[i], set()),
                    proband_to_hpos.get(udn_ids[j], set()),
                    phrank_instance)
                outhandle.write('\t'.join([
                    str(pairwise/(max(patient1max, patient2max))),
                    str(pairwise),
                    str(max(patient1max, patient2max))+','+str(min(patient1max, patient2max)),
                    udn_ids[i],
                    udn_ids[j]
                ])+'\n')
    outhandle.close()
```

## :cyclone: Step 2: Perform complete linkage hierarchical clustering to extract patient subgroups

We load pairwise similarity scores into a dissimilarity matrix in R to perform hierarchical clustering of patients and export the per-patient cluster assignments. 

```R
library(cluster)

# Read in Phrank similarity scores produced in previous step
data <- read.table("udn_pairwise_similarity.tsv", header = TRUE, sep = "\t")
items <- unique(c(data$patient1,data$patient2))

# Initialize an empty similarity matrix
n_items <- length(items)
similarity_matrix <- matrix(1, nrow = n_items, ncol = n_items)

# Fill in the similarity matrix
for (i in 1:nrow(data)) {
  item1 <- data[i, "patient1"]
  item2 <- data[i, "patient2"]
  similarity <- data[i, "normalized_pairwise_similarity"]
  
  # Find the row and column indices for the items
  row_index <- which(items == item1)
  col_index <- which(items == item2)
  
  # Fill in the similarity values in the matrix
  similarity_matrix[row_index, col_index] <- similarity
  similarity_matrix[col_index, row_index] <- similarity  # Similarity matrix is symmetric
}
rownames(similarity_matrix) <- colnames(similarity_matrix) <- items

# Calculate the distance matrix from the similarity matrix
distance_matrix <- 1 - similarity_matrix

# Perform hierarchical clustering
clustering_result <- agnes(distance_matrix, method = "complete")
clustering_result <- as.hclust(clustering_result)  # Ensure it's in hclust format

# Cut the dendrogram to obtain cluster assignments and write to file
cluster_assignments <- cutree(clustering_result, h = 3.5)

write.table(cluster_assignments, 
            file = "udn_cluster_assignments_hc-complete-35.tsv", 
            sep = "\t", quote = FALSE, col.names=FALSE)

```

## :cyclone: Step 3: Assign per-patient candidate genes to each cluster

We identify candidate genes per patient and assign these genes to each cluster. In our implementation, we consider *candidate genes* to be: 
1. all known diagnostic gene(s) as annotated in the Undiagnosed Diseases Network (UDN) researcher portal
2. genes harboring a compelling *de novo* variant (see details in [our bioRxiv preprint](https://www.biorxiv.org/content/10.1101/2024.02.13.580158v1.full)) if no certain and complete diagnostic gene(s) were listed
2. genes harboring a compound heterozygous variant ranked in the top 100 using [RaMeDiES individual-level test](https://github.com/hms-dbmi/RaMeDiES/wiki/Individual-level-compound-heterozygosity) if no certain and diagnostic gene(s) were listed and fewer than two *de novo* candidates were identified.

You must create a tab-delimited list of candidate genes for all samples in your cohort with the following columns:
* `sample_id` corresponding to a unique patient and matching sample_id from the previous step, e.g., UDN123456
* `gene_name` corresponding to an HGNC gene symbol
* (Optional) `gene_type` in our case, corresponding to `known_diagnosis`, `denovo`, or `comphet`
* (Optional) `diagnosis` in our case, corresponding to `diagnosis_match_{tentative/likely/certain}_{partial/complete}`
* (Optional) `pheno_match` in our case, corresponding to the Phrank similarity score between patient and gene

## :cyclone: Step 4: Run gene set enrichment analysis using g:Profiler API

```python
import requests

# Read in the set of query genes and corresponding details 
query_genes = get_query_genes('udn_cluster_details.tsv')
compelling_genes = compelling_gene_info('udn_cluster_details.tsv')

# Send the request to g:Profiler API
r = requests.post(
    url='https://biit.cs.ut.ee/gprofiler/api/gost/profile/',
    json={
        'user_threshold': 0.99,
        'organism': 'hsapiens',
        'sources': ["KEGG", "REAC"],
        'domain_scope': 'annotated',
        'query': query_genes
})

# Get Ensembl mapping (to print out gene names rather than Ensembl IDs)
ensg_mapping = {}
for query in query_genes.keys():
    if query in r.json()['meta']['genes_metadata']['query']:
        for gene_name, ensg_list in r.json()['meta']['genes_metadata']['query'][query]['mapping'].items():
            for ensg in ensg_list:
                ensg_mapping[ensg] = gene_name

# Print out enrichment results
outfile = 'udn_cluster_enrichments_ensembl-gns-only.tsv'
outhandle = open(outfile, 'w')
outhandle.write('\t'.join([
    'pathway_id', 'pathway_name', 'pathway_size', 'cluster_id', 'query_size', 'p_value', 'core_genes'
])+'\n')

for result in r.json()['result']:

    if result['native'] in ['REAC:0000000', 'KEGG:00000']:  # skip root pathways
        continue

    if len([i for i, v in enumerate(result['intersections']) if len(v) > 0]) > 1:  # for each enriched pathway

        outhandle.write('\t'.join(map(str, [
            result['native'],
            result['name'],
            result['term_size'],
            result['query'],
            result['query_size'],
            result['p_value'],
            ','.join([
                compelling_genes.get(result['query'], {}).get(ensg_mapping[r.json()['meta']['genes_metadata']['query'][result['query']]['ensgs'][i]],
                ensg_mapping[r.json()['meta']['genes_metadata']['query'][result['query']]['ensgs'][i]]) for i, v in enumerate(result['intersections']) if len(v) > 0
            ])
        ]))+'\n')
outhandle.close()
```