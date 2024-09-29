# Functional Annotation Genomic and Proteomic Data
>member names<

# Problem
Some proteins are not annotated nor characterized:

modify/translate other proteins

evolutionary divergence

# Goals

Better understanding

Example benefits:

Diabetes: insulin

Sickle Cell Anemia: hemoglobin

Tumor: p53

# Methodology

orphaned proteins

# Project Layout
```mermaid
graph TD;
    Input_protein_seqs-->tumors;
    tumors-->APIs;
    APIs-->Interpro;
    APIs-->Ensemble;
    APIs-->GO;
    APIs-->KEGG;
    Interpro-->query_result;
    Ensemble-->query_result;
    GO-->query_result;
    KEGG-->query_result;
    query_result-->GO_terms;
```