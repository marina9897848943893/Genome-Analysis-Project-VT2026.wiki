# Aim of the project ("big picture")
The purpose of this project is to reproduce the process and the findings of the paper, using the same data: Zhang, X., de Maat, V., Guzmán Prieto, A. M., Prajsnar, T. K., Bayjanov, J. R., de Been, M., Rogers, M. R. C., Bonten, M. J. M., Mesnage, S., Willems, R. J. L., & van Schaik, W. (2017). RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. BMC genomics, 18(1), 893. <br> https://doi.org/10.1186/s12864-017-4299-9.



# Goals of the project (specific steps only for the <u>basic</u> analysis)
Except for the bioinformatics analyses we need to perform in UPPMAX, we also need to do the following: <br>
### Genome Assembly & Analysis
* Check quality of the PacBio sequence files, before the starting the analyses, and once again after trimming to compare
* Trim the files, if needed
* Assemble the genome using the PacBio reads and evaluate it
* Perform structural and functional annotation
* Compare the genome with a closely related one and visualize
### RNA-seq Analysis
* Check quality of the sequence files, before the starting the analyses, and once again after trimming to compare
* Trim the files, if needed
* Align against mapped genome and analyse outcome
* Count the mapped reads
* Perform differential expression analyses and compare gene expression between the rich medium and the heat-inactivated serum

# Extra goals of the project
### Genome Assembly & Analysis
* Check quality of the Illumina and Nanopore sequence files, before the starting the analyses, and once again after trimming to compare
* Trim the files, if needed
* Assemble the genome using the three types of reads and evaluate it further
* Perform also annotation refinement 
* Identify the plasmids 
* Discover antibiotic resistance genes
### RNA-seq Analysis
* Check quality of the Illumina and Nanopore sequence files, before the starting the analyses, and once again after trimming to compare
* Trim the files, if needed
* Assemble the genome using the three types of reads and evaluate it further
* Detect single nucleotide polymorphisms (SNPs)
* Identify important genes for growth in human serum