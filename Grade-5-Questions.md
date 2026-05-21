# Genome assembly with Nanopore and Illumina reads
### 1. Which assembly is more suitable for downstream analyses? Why?
While both Illumina-Nanopore and PacBio assemblies produce genome sizes within the expected range and show no signs of contamination based on GC content distribution, their levels of contiguity and completeness differ substantially. <br>
The Illumina–Nanopore assembly is more fragmented, as indicated by its higher number of contigs, lower N50 value, and uneven coverage, which may affect the reliability of further downstream analyses. <br>
In contrast, the PacBio assembly demonstrates superior performance across all important assembly metrics, including contiguity and completeness, indicating a near-complete genome assembly. <br>
All in all, the PacBio assembly is the most reliable and highest-quality assembly. Therefore, all subsequent analyses will be performed exclusively using PacBio sequence reads.

### 2. What is the size of the largest contig of each assembly?
As can be seen in the reports, the largest contig of the Illumina-Nanopore assembly consists of 840748 bp, while the PacBio one of 2775136 bp.

### 3. Which assembly do you think is more accurate?
As mentioned above, the PacBio assembly is the most reliable and highest-quality assembly, which is why all subsequent analyses were performed exclusively using PacBio sequence reads.

### 4. Compare total assembly length to known/expected genome size. 


# Assembly evaluation extra methods (BUSCO and Mummerplot/ACT)
### 1. Which BUSCO dataset did you use in your analysis and why?
### 2. Identify one BUSCO gene marked as “Fragmented”. Why do you think it was marked as fragmented?
### 3. Identify one BUSCO gene marked as “Multi-copy.” How many copies are present, and what is the function of this gene?
### 4. How did you filter the alignments for your synteny plot?
### 5. What type of rearrangements can you see in your synteny plot?


# Annotation refinement
### 1. Pick one protein annotated by EggNOG and further investigate its predicted function. Use the available information such as the orthologous group (OG) assignment, associated KEGG pathways and KEGG reactions to better understand its possible biological role. Pick a few of the IDs, explain what they represent and if they contribute in some way to the functional classification of the protein.
### 2. The strain of E. faecium that is studied in this paper is predicted to be resistant to vancomycin. How many of the genes that belong to the operon that confers resistance to vancomycin can be found in the annotation provided by eggnog? If you could not find all of them, which other resources could you use to do it?
### 3. Use KEGG Mapper to evaluate the completeness of relevant metabolic pathways, focus on one that seems to be partially incomplete (missing one or a few genes) and see if the gene/genes missing can be found by other methods (blast…). Do you think the pathway could still be functional? Has this absence been reported in closely related strains or species?


# Plasmid identification
### 1. Based on your BLAST results, how many total plasmids did you identify in your E. faecium (canu) assembly? Assemblers sometimes break a single true plasmid into multiple smaller contigs. Did you find evidence of a single plasmid being fragmented across multiple contigs in your assembly? If yes: Choose one specific case study. State the exact tig numbers involved, and explain the analyses that you performed to prove these separate contigs actually belong to the same plasmid. Provide screenshots of your results to support your explanation.
### 2. Based on your (canu) assembly output, which specific contigs did you identify as circular plasmids? Please list their exact tig numbers and provide a screenshot of your terminal showing the circularity evidence.
### 3. Select one of the circular contigs that you identified as a plasmid in Q2a. Run a BLAST search against Enterococcus faecium using the sequence from that specific contig. In your top 10 hits, is the E745 strain present? Provide a screenshot of your BLAST results showing the top hits and clearly state which tig number you chose to search.
### 4. Looking at the E745 strain hit from the BLAST search you just performed, what is the exact Accession Number and the Percentage Identity? Provide a screenshot that displays both of these values for your specific hit.


# SNP calling
### 1. Explain the structure of a VCF file.
### 2. How did you filter the VCF table? 
### 3. Which substitution type is the most common in your dataset?
### 4. What is the transition/transversion ratio of your dataset?
### 5. What does the SNP distribution look like across the reference genome? Do some regions have more SNPs than others? Why do you think that is?


# Evaluating antibiotic resistance potential
### 1. How many antibiotics is the strain predicted to be resistant to? And sensitive?
### 2. Which mutation in the gene gyrA confers resistance to nalidixic acid and ciprofloxacin? And in the gene parC?
### 3. Which mapping method uses ResFinder?
### 4. Why is it important to evaluate the antibiotic resistance potential of a bacterial strain?


# Identify essential genes for growth in human serum based on the Tn-Seq data analysis.
### 1. How did the authors get the data from the Tn-Seq analysis? What type of data is it?
### 2. What is the goal of the Tn-Seq analysis?
### 3. Which genes seem to be important for E. faecium to grow in human serum? Attach a plot that supports your conclusion, analyze it and explain briefly your workflow.