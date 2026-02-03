## 1. Summary
add notebook into the repo
go over the id mapping book
read and implement the example code

## 2. Bookdown notebook
```{bash}
git remote add external_exercise2 https://github.com/bcb420-2026/Exercise_identifier_mapping.git
git subtree add --prefix=in_class_exercises/id_mapping external_exercise2 main --squash
```
```{r}
bookdown::render_book(".")
```
output in /home/rstudio/projects/Xiaofeng_Li/in_class_exercises/id_mapping/docs/index.html

## 3. Identifiers clean
Example: removing version suffixes from Ensembl identifiers before mapping.

### Ensembl transcript IDs with version suffixes
ids <- c("ENST00000335137.4", "ENST00000448914.1")

### Strip version suffix
ids_clean <- sub("\\..*$", "", ids)

ids_clean

This normalization step should always precede annotation queries or table joins.

## 4. biomaRt step-by-step

- The workflow begins by selecting the correct mart and dataset corresponding to the organism of interest. 
- Filters define the type of input identifier supplied to the query, while attributes specify the annotation fields to retrieve. 

Example: mapping Ensembl gene IDs to HGNC symbols using biomaRt.
```{r}
library(biomaRt)

### Connect to Ensembl
mart <- useMart(
  biomart = "ensembl",
  dataset = "hsapiens_gene_ensembl"
)

### Input Ensembl gene IDs
ensembl_ids <- c("ENSG00000139618", "ENSG00000157764")

### Query mapping
mapping <- getBM(
  filters = "ensembl_gene_id",
  attributes = c("ensembl_gene_id", "hgnc_symbol"),
  values = ensembl_ids,
  mart = mart
)
```
mapping

Example: caching the mapping for reproducibility.
```{r}
saveRDS(mapping, file = "ensembl_to_hgnc_mapping.rds")
```
## 5. GEO example merging expression results with an annotation table.
```{r}
### Differential expression results
expr <- data.frame(
  ensembl_gene_id = c("ENSG00000139618", "ENSG00000157764"),
  logFC = c(1.2, -0.8)
)

### Merge with annotation
expr_annotated <- merge(
  expr,
  mapping,
  by = "ensembl_gene_id",
  all.x = TRUE
)

expr_annotated

Example: checking mapping coverage.

### Proportion of genes successfully mapped
mean(expr_annotated$hgnc_symbol != "")
```