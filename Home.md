# **Welcome to the Genome Analysis Project (VT2026) wiki!**

## Short summary of paper 1 - RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum:

_Enterococcus faecium_ is a commensal bacterium in the human gut that is associated with opportunistic bloodstream infections in immunocompromised hospitalized patients. Moreover, it has recently acquired resistance to multiple antibiotics, which represents a big public health concern. However, the growth and survival mechanisms of this opportunistic pathogen in the bloodstream have not been characterized. In this study you will identify what genes allow _E. faecium_ to grow in human blood by different profiling techniques based on RNA-Seq and TnSeq. 
<br> _(source: Genome Analysis course's student manual)_


## Paper-specific Questions
### 1. Why was _Enterococcus faecium_ selected for this study? What aspect of it did the authors focus on?
_Enterococcus faecium_ (also _E. faecalis_), is a common cause of nosocomial infections of immunocompromised patients, in hospitals, specifically over the last two decades. These infections are particularly caused by a specific sub-population, clade A-1. Moreover, this enterococcal species, developed resistance to multiple antibiotics, such as β-lactams, which is _currently_ not treatable. To be able to cause bloodstream infections, _E. faecium_, needs to be able to survive and multiply in blood, thus the researchers of this study focused on identifying genes that are essential for survival and growth in serum and in virulence.

### 2. What different kinds of sequencing data were used for the genome assembly? Why did they use more than one technique?
For genome assembly the authors of this study used both short (Illumina) and long reads (PacBio and Nanopore). This resulted in the assembly of a closed-complete chromosomal sequence and 6 complete plasmid sequences (that wasn't possible to be identified with just one sequence technology).

### 3. How was the assembly curated and annotated? Can you think of other ways of doing this?
_E. faecium_ E745 was sequenced using a combination of the short and long reads technology mentioned above in the previous question. Corrected PacBio reads were assembled using the <u>Celera</u> assembler and then corrected by aligning Illumina reads using <u>BWA</u>. After excluding contigs with low-coverage, the remaining 5 contigs were aligned against the <u>NCBI Genbank database</u>. Later on, the order of the contigs was determined and confirmed, but a gap between two of them remained and could not be closed with PCR. Therefore Illumina reads together with Nanopore ones were assembled using the <u>SPAdes</u> assembler, which resulted in a complete assembly of this plasmid. Additionally, errors were corrected with <u>SAMtools</u> and the corrected sequences were annotated using <u>Prokka</u>. <br>
Alternative approaches could include different softwares for assembly, like Canu, or for annotation, like EggNOGmapper.

### 4. What is read trimming and why is it useful?
Read trimming is the process of cleaning the sequences from adapters and low quality base-calls from the reads. This step is important for improving the quality of the assembly.

### 5. What is differential expression analysis and what was it used for in this study?
Differential expression analysis is done to compare gene expression between samples, in order to determine the differences between them (_i.e._ up or down regulated). <br> In this study, it was used to discover the responsible genes for the growth and survival of _E. faecium_ in human serum, by comparing the expression levels for human serum and a rich lab-medium (then a transposon mutant library was used to identify the up-regulated genes in _E.faecium_ upon growth in serum, namely the ones that are specifically required for its growth in human serum.

### 6. Why do they compare the gene expression of E. faecium growing in human serum versus a rich medium?
This step aimed for the discovery of the genes responsible for the growth and survival of _E. faecium_ in human serum. 

### 7. What is a transposon and how does its incorporation affect a gene (is the gene function turned on or off)?
A transposon (transposable element) is a DNA sequence that can move between locations within a genome, by an enzyme-driven process, called transposition, affecting genetic diversity and regulation. Their movement occurs in two ways, either by excision of the element from its original location and insertion in a new location, or by duplication of the element and insertion of the copy in a new location. Transposable elements can create mutations by insertion into wildtype alleles of genes, which leads to nonfunctional gene products (this is known as the mutagenic effect of transposition). Alternatively, it can be inserted into the genes and result in alternative splicing of the gene, changing its expression pattern.
 <br> _(source: Molecular Evolution course VT2026, lecture material given by Jennifer James)_.

### 8. What genes did they find to be important for pathogenicity in humans, how did they come to this conclusion?
AFter determining the genes that are differentially expressed in the two conditions mentioned above, and identifying the up-regulated ones, using transposon mutant libraries, they came to the conclusion that genes involved in de novo nucleotide biosynthesis (including pyrK_2, pyrF, purD, purH) and in carbohydrate metabolism (manY_2) were contributing to _E. faecium_ growth in human serum.

### 9. What do they hope these genes will be used for?
For the design of novel drugs that can be used for treatment in cases of infection, like the one studied here.

### 10. What were the main results and conclusions of this study?
The researchers proposed that nucleotide biosynthesis and carbohydrate metabolism are critical pathways for the growth and survival of _E. faecium_ in the blood of hospitalized patients, and can contribute to the pathogenesis of this organism. 


# Project Plan
### Analyses plan
[Project plan](Project-plan)
### Aims and goals of the project
[Aims and Goals](Aims-Goals)
### Data management plan
[Data Management](Data-management)
### Time frame of the project
[Time Frame](Time-Frame)


# Analyses
## Genome Assembly & Analysis
* [Quality Control](Quality-Control)
* [Reads Preprocessing](Reads-Preprocessing)
* [DNA Assembly](DNA-Assembly)
* [Assembly Evaluation](Assembly-Evaluation)
* [Annotation](Annotation)
* [Plasmid Identification](Plasmid-Identification)
* [Antibiotic Resistance Analysis](Antibiotic-resistance)
* [Genome Comparison](Genome-Comparison)
* [Visualization](Visualization)

## RNA-seq Analysis
* [Quality Control](Quality-Control)
* [Reads Preprocessing](Reads-Preprocessing)
* [Mapping](Mapping)
* [Post Mapping Analyses](Post-mapping)
* [Read Counting](Read-Counting)
* [Differential Expression Analysis](Differential-expression)
* [Single Nucleotide Polymorphisms Calling](SNP-Calling)
* [Essential Genes for Growth in Human Serum](Essential-Genes)


### Daily Log
[Daily Log](Daily-Log)

# Extra Questions
### For grade 4
[Grade 4 Questions](Grade-4-Questions)
### For grade 5
[Grade 5 Questions](Grade-5-Questions)

# References
[References](References)