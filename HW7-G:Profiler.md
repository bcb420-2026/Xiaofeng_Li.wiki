# g:Profiler Enrichment Analysis Results

## Parameters
- Organism: Homo sapiens
- Data sources: GO Biological Process, Reactome, WikiPathways
- Multiple testing correction: Benjamini–Hochberg (FDR)

---

## 1. Top Term Returned in Each Data Source

### GO: Biological Process
- **immune system process (GO:0002376)**
- Adjusted p-value: 6.417 × 10^-149

### Reactome
- **Immune System (R-HSA-168256)**
- Adjusted p-value: 1.926 × 10^-75

### WikiPathways
- **TYROBP causal network in microglia (WP:WP3945)**
- Adjusted p-value: 1.259 × 10^-21

---

## 2. Number of Genes in Each Top Geneset

### GO: immune system process
- Term size: 2646
- Query size: 57
- Intersection size: 44

### Reactome: Immune System
- Term size: 1995
- Query size: 57
- Intersection size: 39

### WikiPathways: TYROBP causal network in microglia
- Term size: 60
- Query size: 57
- Intersection size: 18

---

## 3. How Many Query Genes Are Found in These Genesets?

- GO: 44 / 57 genes
- Reactome: 39 / 57 genes
- WikiPathways: 18 / 57 genes

The majority of query genes are involved in immune-related pathways.

---

## 4. Effect of Restricting Geneset Size (5–200)

When limiting genesets to size between 5 and 200:

- Large parent categories such as “immune system process” and “Immune System” are removed.
- More specific immune pathways become top-ranked (e.g., T cell activation, cytokine signaling, interferon signaling).

Result: **Yes, the results change.**

---

## 5. Likely Ovarian Cancer Subtype

The enrichment profile is dominated by:

- Immune response
- T cell activation
- Cytokine signaling
- Interferon signaling
- Leukocyte activation

This strongly suggests the **Immunoreactive subtype** of ovarian cancer.

---

## 6. Bonus: TFEC

TFEC is present in the enriched gene intersections.

It is associated with immune-related pathways including:

- Immune system process
- Immune response
- Leukocyte activation
- Cytokine signaling

Conclusion: **TFEC is annotated in multiple enriched immune pathways.**