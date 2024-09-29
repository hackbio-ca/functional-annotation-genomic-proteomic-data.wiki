# Functional Annotation Genomic and Proteomic Data

Exploring pathways to better understand uncharacterized orphan proteins
in order to better investigate causes of tumour cells and diseases

Team 7: Max Sun, Ali Fathi, Andrew Trang, Aurora Tung, Alexander Brechalov

# Motivation

First step to treat diseases: understand protein pathways

Uncharacterized cancer proteins: Lung, Breast, Pancreatic

John McLeod: diabetes -> insulin

<img width="1700" alt="image" src="https://github.com/user-attachments/assets/d11f043b-583c-4b42-b9fb-47b5883c67d3">

# Methodology

Reseach on orpthaned/unannotated proteins

Protein Name -> GO -> diseases pathways

Protein Name -> Uniprot -> Sequence

Sequence -> InterPro -> ID, family & domains

BLAST p -> sequence similarity

categorize UniProt ID

# Project Layout
```mermaid
graph TD;
    Input_protein_seqs-->tumours;
    tumours-->APIs;
    APIs-->InterPro;
    APIs-->UniProt;
    APIs-->Ensemble;
    APIs-->GO;
    InterPro-->query_result;
    Ensemble-->query_result;
    GO-->query_result;
    UnirPot-->query_result;
    query_result-->GO_terms;
```

# Results

# Future work

Improve model

Current: Sequence
Current: Mutation cause & 3D structure

# Rebuttal
Accuracy: check against existing data for partially characterized proteins

Infer functions from protein family and similar protein

Some proteins hard to access

# Notes
Some proteins are not annotated nor characterized:

modify/translate other proteins

evolutionary divergence


Sickle Cell Anemia: hemoglobin

Tumour: p53