# Data Selection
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

## GSE104674
- The diurnal rhythm of adipose tissue gene expression is reduced in obese patients with type 2 diabetes
This dataset investigates the diurnal rhythm variations of gene expression in human subcutaneous adipose tissue, directly linked to metabolic regulation and the physiological mechanisms of type 2 diabetes. It utilizes bulk RNA-seq data from human adipose tissue, ensuring high biological relevance.  
- The dataset clearly categorizes the control and experimental groups: the control group consists of healthy individuals, while the experimental group comprises obese diabetic patients. The dataset contains 48 samples from 12 patients, including 6 obese diabetic patients and 6 age-matched lean healthy individuals.

# Problems Note
- Volcano plot detect many Na value in the DESeq2 results. It because some gene express complete separation(control=0 or diabetes=0), so FC going to inf or -inf. That's normal in calculation and may because the real biological effects so cannot remove them. But for safety I used following code to filter low expression gene to make sure the complete separation is not caused by read depth is too low.  
```{r}
keep <- rowSums(counts_final >= 10) >= 3
```