:construction: This page is still under construction! :construction:

## Why analyze pathways?
Genes involved in the :small_orange_diamond:**same molecular pathway**:small_orange_diamond: ("functional unit") are frequently involved in :small_blue_diamond:**similar patient phenotypic presentations**:small_blue_diamond:. *This means* that we might draw statistical power from multiple independent, deleterious variants in the same **functional units**, rather than just in the **same genes** !

## We must still be cautious...
However, *such an approach should be pursued with caution*, as patient phenotypes stemming from changes to different genes in the same functional unit may vary to a great extent. **Such differences in patient presentations may render the clinical evaluations and therapeutic potential of statistically significant findings virtually impossible.** 

# Our approach
To mitigate this issue, we first initially consider groups of patients with similar phenotypes, and then within each of these groups, assess the overrepresentation of deleterious mutations across established biological pathways.

![github_pathways](https://github.com/hms-dbmi/RaMeDiES/assets/509587/1efb15d5-af6a-4376-a3b6-d905f5124bcd)

### :sparkles: Step 1: Compute semantic similarity of patients' phenotypes using Phrank

We compute all-against-all semantic similarity of patients' HPO phenotype terms using Phrank. 

### :sparkles: Step 2: Perform complete linkage hierarchical clustering to extract patient subgroups

We load pairwise similarity scores into a dissimilarity matrix in R to perform hierarchical clustering of patients

### :sparkles: Step 3: Identify candidate genes per patient 

We identify candidate genes per patient and assign these genes to each cluster.

### :sparkles: Step 4: Run gene set enrichment analysis using g:Profiler API