# Human Gene Annotation Dataset: Human Phenotype Ontology (HPO)

## 1. What Sort of Data Is It?

The Human Phenotype Ontology (HPO) is a structured biomedical ontology that provides standardized vocabulary for describing phenotypic abnormalities in human disease.

It offers:

- Standardized phenotype terms
- Hierarchical relationships between phenotype terms
- Gene–phenotype associations
- Disease–phenotype associations
- Evidence codes supporting annotations

This dataset allows researchers to annotate human genes with clinically relevant phenotype information, making it useful for disease gene prioritization, rare disease studies, and variant interpretation.

## 2. Publication Information

The HPO project was first published in:

Köhler et al., American Journal of Human Genetics, 2008.

It has been subsequently updated and described in:

Köhler et al., Nucleic Acids Research, 2021.

The resource is formally published and peer-reviewed.

## 3. Update Status

HPO is actively maintained and regularly updated.

- New phenotype terms are added.
- New gene–phenotype annotations are incorporated.
- New disease associations are included.

Updates are typically released monthly. It is not a static dataset.

## 4. Where to Access the Data

Official website:
https://hpo.jax.org

Download page:
https://hpo.jax.org/app/download/annotation

OBO file (ontology structure):
http://purl.obolibrary.org/obo/hp.obo

Key annotation files include:

- genes_to_phenotype.txt
- phenotype.hpoa

## 5. Data Format and Release Structure

HPO data is available in multiple formats:

- OBO format
- OWL format
- Tab-delimited text files (TSV)
- JSON

Example structure of a gene-to-phenotype annotation file (TSV):

gene_id    gene_symbol    hpo_id    hpo_term    evidence

Example entry:

7157    TP53    HP:0001250    Seizures    IEA

These formats allow easy import into R, Python, or other bioinformatics workflows.

## 6. Identifiers Used

HPO annotations use standardized identifiers:

- HPO IDs (e.g., HP:0001250)
- NCBI Entrez Gene IDs
- HGNC gene symbols
- OMIM disease IDs
- Orphanet disease IDs
- Evidence codes (e.g., IEA, TAS, EXP)

## Summary

Human Phenotype Ontology is a peer-reviewed, continuously updated annotation resource that links human genes to phenotypic abnormalities. It is distributed in standard ontology and tabular formats and uses widely accepted gene and disease identifiers, making it suitable for computational genomics and clinical research.