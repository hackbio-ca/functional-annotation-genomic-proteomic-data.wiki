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

Reseach on orphaned/unannotated proteins

Protein Name -> GO -> diseases pathways

Protein Name -> Uniprot -> Sequence

Sequence -> InterPro -> ID, family & domains

BLAST -> sequence similarity

# Project Layout
```mermaid
graph TD;
    Input_protein_seqs-->APIs;
    APIs-->InterPro;
    APIs-->UniProt;
    APIs-->Ensemble;
    InterPro-->query_result;
    Ensemble-->query_result;
    UniProt-->query_result;
    query_result-->GO_terms;
```

# Model
Dataset: Human proteome ~20k of reviewed proteins (UniProt)

Model: multiple Logistic Regressions (PyTorch)

Input: 15k of InterPro domains (0/1 vector)

Output: 20k of GO terms

# Results

Training the model
![training_process](https://github.com/user-attachments/assets/c2cf2380-4c1f-4086-a048-aa27d63e102c)

Example:

![Screenshot from 2024-09-29 13-52-09](https://github.com/user-attachments/assets/c4862359-4239-4b73-953d-08beb7789a42)

# Future work

Improve model

Reproducible: dependencies & containerization

Current: Sequence

Future: Mutation cause & 3D structure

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


1. **Protein Name -> GO (Gene Ontology) -> Diseases Pathways**:
   - **Step**: Start with the protein name and search for its Gene Ontology (GO) annotations.
   - **Tools**: Use resources like the [[Gene Ontology Consortium](https://www.geneontology.org/)](https://www.geneontology.org/) or [[UniProt](https://www.uniprot.org/help/gene_ontology)](https://www.uniprot.org/help/gene_ontology) to find GO terms related to the protein.
   - **Outcome**: Identify the biological processes, molecular functions, and cellular components associated with the protein. [This can help link the protein to specific disease pathways](https://www.geneontology.org/)⁹.

2. **Protein Name -> UniProt -> Sequence**:
   - **Step**: Use the protein name to find its sequence in the UniProt database.
   - **Tools**: Search [UniProt](https://www.uniprot.org/) using the protein name.
   - **Outcome**: Obtain the protein sequence and other relevant information such as functional annotations and known interactions¹⁷.

3. **Sequence -> InterPro -> ID, Family & Domains**:
   - **Step**: Input the protein sequence into InterPro to identify protein families, domains, and important sites.
   - **Tools**: Use [InterPro](https://www.ebi.ac.uk/interpro/) for functional analysis and classification of proteins.
   - **Outcome**: Get detailed information about the protein's family, domains, and functional sites⁴⁵.

4. **BLAST -> Sequence Similarity**:
   - **Step**: Perform a BLAST search to find sequences similar to your protein.
   - **Tools**: Use the [NCBI BLAST](https://blast.ncbi.nlm.nih.gov/) tool.
   - **Outcome**: Identify homologous sequences and infer functional and evolutionary relationships¹³¹⁴.
