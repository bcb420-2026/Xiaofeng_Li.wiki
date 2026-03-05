# GSEA Preranked Analysis

## 1. Overview

This notebook runs a GSEA preranked analysis comparing Mesenchymal and Immunoreactive ovarian cancer subtypes using the Broad GSEA CLI from within Docker.

Positive scores in the ranked list correspond to Mesenchymal genes.  
Negative scores correspond to Immunoreactive genes.

---
see notebook: [Notebook](https://github.com/bcb420-2026/Xiaofeng_Li/blob/main/in_class_exercises/GSEA/GSEA_practice.Rmd)
## 2. Analysis Parameters

- Analysis name: `GSEA_tes`
- Working directory: `/home/rstudio/projects/Xiaofeng_Li/in_class_exercises/GSEA`
- Output directory: `/home/rstudio/projects/Xiaofeng_Li/in_class_exercises/GSEA/output`
- Ranked file: `MesenvsImmuno_RNASeq_ranks.rnk`
- Gene set database: Baderlab GO Biological Process, no IEA, September 1 2025 release
- Permutations: 1000
- Scoring scheme: weighted
- Minimum gene set size: 15
- Maximum gene set size: 200
- Random seed: 12345
- FDR threshold: 0.01

---

## 3. Load Required Library

```r
tryCatch(expr = { library("RCurl")}, 
         error = function(e) {  
           install.packages("RCurl")}, 
         finally = library("RCurl"))
```

---

## 4. Define GSEA Parameters

```r
gsea_jar <- params$gsea_jar
working_dir <- params$working_dir
output_dir <- params$output_dir
analysis_name <- params$analysis_name
rnk_file <- params$rnk_file
run_gsea <- params$run_gsea
dest_gmt_file = ""
```

---

## 5. Download Baderlab GMT File (GO BP, no IEA)

```r
if(dest_gmt_file == ""){
  gmt_url = "https://download.baderlab.org/EM_Genesets/September_01_2025/Human/symbol/"
  
  filenames = getURL(gmt_url)
  tc = textConnection(filenames)
  contents = readLines(tc)
  close(tc)
  
  rx = gregexpr("(?<=<a href=\")(.*.GOBP_AllPathways_noPFOCR_no_GO_iea.*.)(.gmt)(?=\">)",
                contents, perl = TRUE)
  gmt_file = unlist(regmatches(contents, rx))
  
  dest_gmt_file <- file.path(output_dir,gmt_file )
  
  if(!file.exists(dest_gmt_file)){
    download.file(
      paste(gmt_url,gmt_file,sep=""),
      destfile=dest_gmt_file
    )
  }
}
```

---

## 6. Run GSEA Preranked

```r
if(run_gsea) {
  command <- paste("", "~/GSEA_4.4.0/gsea-cli.sh",
                   "GSEAPreRanked -gmx", dest_gmt_file,
                   "-rnk", file.path(working_dir, rnk_file),
                   "-collapse false -nperm 1000 -scoring_scheme weighted",
                   "-rpt_label ", analysis_name,
                   "-plot_top_x 20 -rnd_seed 12345 -set_max 200",
                   "-set_min 15 -zip_report false",
                   "-out ", output_dir,
                   " > gsea_output.txt", sep = " ")
  system(command)
}
```

---

## 7. Results Interpretation

### Immunoreactive Subtype (Negative NES)

Top gene set:

HALLMARK_INTERFERON_ALPHA_RESPONSE  

- ES ≈ -0.85  
- NES ≈ -2.93  
- FDR q-value = 0.000  
- Gene set size = 82  
- Leading edge ≈ 72% of genes  

Interpretation: Strong enrichment of interferon signaling in the Immunoreactive subtype.

---

### Mesenchymal Subtype (Positive NES)

Top gene set:

HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION  

- ES ≈ 0.86  
- NES ≈ 2.55  
- FDR q-value = 0.000  
- Gene set size = 152  
- Leading edge ≈ 56% of genes  

Interpretation: Strong enrichment of EMT and extracellular matrix pathways in the Mesenchymal subtype.

---

## 8. Biological Conclusion

Mesenchymal tumors show enrichment in extracellular matrix remodeling, collagen formation, and EMT-related pathways.

Immunoreactive tumors show strong interferon alpha and gamma response signatures and antigen presentation pathways.

These findings are consistent with the biological definitions of the two ovarian cancer subtypes.