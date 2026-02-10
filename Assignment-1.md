# 1.Data Selection
## Finding Data Through GEO
```{r}
sqlite_file <- getSQLiteFile()
con <- dbConnect(SQLite(), sqlite_file)
dbListTables(con)
rna_seq_gpl <- dbGetQuery(con, "
SELECT gpl
FROM gpl
WHERE technology LIKE '%high-throughput sequencing%'
")
human_rnaseq_gsm <- dbGetQuery(con, "
SELECT gsm.gsm, gsm.gpl
FROM gsm
WHERE organism_ch1 = 'Homo sapiens'
  AND gsm.gpl IN (
        SELECT gpl
        FROM gpl
        WHERE technology LIKE '%high-throughput sequencing%'
  )
")
human_rnaseq_gse <- dbGetQuery(con, "
SELECT DISTINCT gse_gsm.gse
FROM gse_gsm
WHERE gse_gsm.gsm IN (
    SELECT gsm
    FROM gsm
    WHERE organism_ch1 = 'Homo sapiens'
      AND gpl IN (
            SELECT gpl
            FROM gpl
            WHERE technology LIKE '%high-throughput sequencing%'
      )
)
")

diabetes_gse <- dbGetQuery(con, "
SELECT gse.gse, gse.title, gse.summary, gse.overall_design
FROM gse
WHERE gse.gse IN (
    SELECT DISTINCT gse
    FROM gse_gsm
    WHERE gsm IN (
        SELECT gsm
        FROM gsm
        WHERE organism_ch1 = 'Homo sapiens'
          AND gpl IN (
                SELECT gpl
                FROM gpl
                WHERE technology LIKE '%high-throughput sequencing%'
          )
    )
)
AND (
       gse.title LIKE '%diabetes%'
    OR gse.summary LIKE '%diabetes%'
    OR gse.overall_design LIKE '%diabetes%'
)
")
gse_sample_counts <- dbGetQuery(con, "
SELECT gse, COUNT(gsm) AS n_samples
FROM gse_gsm
GROUP BY gse
HAVING n_samples >= 10
")
final_gse <- Reduce(
    intersect,
    list(
        diabetes_gse$gse,
        gse_sample_counts$gse
    )
)
final_gse
final_info <- dbGetQuery(
    con,
    paste0(
        "SELECT gse, title, summary, overall_design
         FROM gse
         WHERE gse IN ('",
        paste(final_gse, collapse = "','"),
        "')"
    )
)
final_info
```
[interest_data.csv](https://github.com/user-attachments/files/25163231/interest_data.csv)

## Go Over all possible datasets
SQL filtered out 65 datasets that met my requirements. I then searched for "bulk RNA seq" using the keyword and selected 18 of them, reviewing each one. Ultimately, I chose the GSE104674 dataset.

## [GSE104674](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE104674)
- [The diurnal rhythm of adipose tissue gene expression is reduced in obese patients with type 2 diabetes](https://pubmed.ncbi.nlm.nih.gov/30737520/)
This dataset investigates the diurnal rhythm variations of gene expression in human subcutaneous adipose tissue, directly linked to metabolic regulation and the physiological mechanisms of type 2 diabetes. It utilizes bulk RNA-seq data from human adipose tissue, ensuring high biological relevance.  
- The dataset clearly categorizes the control and experimental groups: the control group consists of healthy individuals, while the experimental group comprises obese diabetic patients. The dataset contains 48 samples from 12 patients, including 6 obese diabetic patients and 6 age-matched lean healthy individuals.

# 2. Data Cleaning

Before differential expression analysis, the raw RNA-seq counts data needs to be filtered for low-expression genes to remove genes that are almost undetectable and lack statistical information in all samples.

In the initial exploration phase, I tried a relatively straightforward filtering strategy: retaining only genes with expression levels ≥10 in at least 3 samples, for example:

`keep <- rowSums(counts >= 10) >= 3` `counts_filtered <- counts[keep, ]`

However, this strategy proved too strict in practice, resulting in the removal of a large number of genes and a significant decrease in overall coverage. Therefore, after considering phenotypic information and experimental design, I switched to using the `filterByExpr()` function in the edgeR framework for low-expression gene filtering. This method explicitly considers the grouping structure (design matrix) during the filtering process, maximizing the retention of genes with potential information for differential expression analysis while avoiding the retention of purely noisy genes. The final filtering strategy, while ensuring statistical reasonableness, relaxed the expression requirements, resulting in a final dataset retaining approximately 63% gene coverage, providing a more comprehensive gene set for subsequent analysis.

# 3. ID Mapping

Before performing differential expression analysis, I first examined the format of gene identifiers in the original counts data. The results showed that the row names in the original data already used HUGO gene symbols as gene identifiers, but in some cases, additional transcript information was included.

Based on this observation, I directly used regular expressions to extract standard gene symbol forms from the original identifiers, normalizing them to pure HUGO symbols. Subsequently, I verified the extracted gene symbols using biomaRt. 
I found many genes cannot be mapped in biomaRT and take look of some of them: `"A2LD1","AARS","ACCN2","ACCN3","ACN9","ACPL2","ACPP","ACRC"`. They are looked like HUGO symbols so I'm thinking about their are old alias name of these gene. Thus, I used following code to check "A2LD1"
```{r}
getBM(
  attributes = c(
    "hgnc_symbol",
    "external_synonym",
    "ensembl_gene_id",
    "description"
  ),
  filters = "external_synonym",
  values  = "A2LD1",
  mart    = mart
)
```
And the result is:  

<img width="888" height="37" alt="image" src="https://github.com/user-attachments/assets/65e1e3b4-5461-4c46-b0db-5fcb9a9c4169" />. 

This `A2LD1` mapped to the official name GGACT. So these genes are alias name and I performed this mapping to all unmapped genes. 

There still 507 genes cannot be mapped. genes with deprecated or ambiguous identifiers that could not be uniquely mapped to a current HUGO symbol were excluded to avoid introducing annotation ambiguity into downstream gene-level analyses. Finally this dataset does not have any issues with unmapped or highly ambiguous IDs and can be directly used for subsequent gene-level analysis.

# 4.Normalization

After data cleaning, I normalized the expression matrix to eliminate systematic bias caused by differences in sequencing depth and library size among different samples.

Because differential expression analysis would be performed later, I chose edge2's TMM and DESeq2's size factor, both of which have good NB-based models for count. Ultimately, I learned from the [paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC4302049/) that DESeq2 uses shrinkage estimators for dispersion and fold change. This can, to some extent, eliminate the difficulty in comparing FC values ​​caused by inter-gene reads, making it more suitable for subsequent analysis. Therefore, I ultimately used DESeq2.


# 5. Differential Expression Analysis

After completing the size factor normalization using DESeq2, I continued to use the DESeq2 framework for differential expression analysis to maintain consistency between the normalization method and the statistical model. DESeq2 models the original counts based on a negative binomial distribution and addresses the inherent excessive dispersion problem in RNA-seq data by estimating the dispersion.

In the differential expression test, [DESeq2](https://pmc.ncbi.nlm.nih.gov/articles/PMC4302049/) used the Benjamini–Hochberg (BH) method to correct the p-values ​​generated by multiple hypothesis testing, and used an adjusted p-value less than 0.01 as the significance threshold. This threshold, while controlling the false positive rate, still identifies a group of differentially expressed genes with stable statistical support. The final results show that the differentially expressed genes screened under this standard have clear expression direction and good statistical significance, which can provide a reliable basis for subsequent biological interpretation and functional analysis.


# Problems Note
- Volcano plot detect many Na value in the DESeq2 results. It because some gene express complete separation(control=0 or diabetes=0), so FC going to inf or -inf. That's normal in calculation and may because the real biological effects so cannot remove them. But for safety I used following code to filter low expression gene to make sure the complete separation is not caused by read depth is too low.  
```{r}
keep <- rowSums(counts_final >= 10) >= 3
```
- The previous problem solved by using filter associated with a designed matrix.  
- The phenotype matrix and the raw count matrix don't have same sample ID so hard to match. Using regex to retrieve information from pheno matrix and set it to same as the raw count by the following code:  
```{r}
pheno <- pheno %>%
  mutate(
    subject_id = str_extract(characteristics_ch1.1, "\\d+$"),
    subject_id = str_pad(subject_id, width = 2, side = "left", pad = "0"),
    timepoint  = str_extract(title, "D\\d+:\\d+"),
    timepoint  = str_replace(timepoint, ":", "_"),
    sample_name = paste0("Rhythm", subject_id, "_", timepoint)
  )
```
- Setting `min.count` and `min.total.count` to 0 in `filterByExpr()` resulted in a large number of genes passing through the filter. It was found that setting `min.total.count` too low would mask the grouping information based on the design matrix. Therefore, only `min.count` was used as additional information, and `filterByExpr()` was used with the default settings for the design matrix.

- The boxplot showed many genes with high expression and many with zero expression. While this didn't affect the volcano plot, it was detrimental to subsequent comparative analysis between genes. Therefore, using the size factor of DESeq2 would also perform some regularization between genes.

- Using a p-value of 0.05 resulted in a large number of significant genes. Later, using an adjp-value and a threshold of 0.01 yielded fewer but more significant genes.