# Reads quality control 
### 1. How is the quality of your data?
### 2. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?


# Reads preprocessing 
### 1. How many reads have been discarded after trimming? 
### 2. How can this affect your future analyses and results? 
### 3. How is the quality of your data after trimming? 
### 4. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?


# Genome and Metagenome Assembly 
### 1. What information can you get from the plots and reports given by the assembler (if you get any)? 
Canu assembly (used on PacBio reads) gives an output file called .report _(included in the results folder)_, which includes a few histograms, namely that of raw reads, corrected reads and corrected-trimmed reads. It also includes information like Correction/Mers, Correction/Layout, Trimming/Reads, Trimming/Mers, Trimming/Trimming, Trimming/Splitting, Untigging/Reads, Untigging/Mers, Untigging/Overlaps, Untigging/Error rates, Untigging/Contigs, Untigging/Consensus.

### 2. What intermediate steps generate informative output about the assembly?
Canu assembler generates extensive intermediate files, organized by its three main steps, read correction, trimming, and unitigging. Correction subdirectory contains the corrected reads and overlaps generated during the correction step. The trimming one contains the trimmed, corrected reads that are ready for final assembly, while the unitigging directory contains intermediate overlap files and layout information for building contigs. There is also one other subdirectory that is not included in the main steps of this assembler, called canu-scripts and it contains the shell scripts used to run parallel jobs on a cluster, along with their output logs. <br> While not intermediate, these are the final assembly files found in the output directory:
* .contigs.fasta: Primary assembly contigs
* .unitigs.fasta: Unitigs (primary assembly split at alternate paths)
* unassembled.fasta: Reads not included in contigs
* .report: A detailed summary of the assembly
<br> _(all infomartion regarding this are taken from the software's manual - see References page)_

### 3. How many contigs do you expect? How many do you obtain? 
While in the study they originally found 15 contigs including one contig covering the entire 2.77 Mbp chromosome, and after discarding the ones with low-coverage, they were left with 10 contigs, I obtained 10 contigs including the large one that covers almost the entire chromosome. <br> However; ????

### 4. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?
Different assemblers lead to different results, possibly due to different algorithms. For example, during this project I have also used the SPAdes assembler, which lead to different results compared to Canu assembler, including the number of the contigs, their length and coverage, as well as different values of the assembly metrics. This is possibly because Canu uses the Overlap-Layout-Consensus (OLC) algorithm, which is optimized for long reads, whereas SPAdes uses multi-k-mer De Bruijn graph.

### 5. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?
K-mer is a substring of length k extracted from a longer DNA or RNA sequence and it represents a trade-off between specificity and sensitivity. <br> Small K-mers (_e.g._, 15–25 bp) have high coverage (fewer sequences are "missing" from the data), are better for identifying short motifs, and more robust to sequencing errors. However, they have low specificity, thus many k-mers will appear multiple times in the genome. They are best used for detecting low-abundance species (metagenomics), error correction, and smaller genomes. <br> On the other side, large K-mers (_e.g._, 30–100+ bp) are characterised by high uniqueness (lower likelihood of appearing by chance), which helps resolve complex repetitive regions in genome assembly and improves mapping precision. But they have higher memory usage and lower coverage. They are used for large, complex genome assembly (e.g., eukaryotes), taxonomic identification using long-read data, and reducing noise. _(see References page)_

### 6. Some assemblers can include a read-correction step before doing the assembly. What is this step doing? 
Some assemblers, including Canu, implement a correction phase, which aims in improving the accuracy of bases in reads. _(see References page - Canu manual)_


# Assembly evaluation 
### 1. How does your assembly compare with the reference assembly? What could have caused the differences?
??

### 2. Do you think your assembly is better/worse than the public one? 
Based on the quality metrics shown on the report that is included in the _Results_ folder, my assembly can be considered good. While I successfully identified the plasmids shown in the original paper, as well as the largest contig that covers the majority of the chromosome, there were some differences in plasmid contig lengths between my assembly and in the original study. This might be because some contigs align to the same plasmids and some contigs were aligned to the same plasmids, which is an indication of a small fragmentation in the assembly.

# Annotation
### 1. What types of features are detected by the software? Would you trust the prediction of some features over others and why? 
Prokka software detected the following:
```bash
organism: Enterococcus faecium E745 
contigs: 10
bases: 3155800
CDS: 3122
tRNA: 85
tmRNA: 1
```

Generally, predictions for tRNA and tmRNA (bifunctional RNA) tend to be very reliable because these regions are highly conserved and have distinct sequence patterns. <br> Normally I would assume that I should also get a result for the rRNAs that are present in this genome, which are also highly conserved regions. <br> 
Prokka uses Prodigal as its default gene prediction tool, which applies an ab initio gene model. Prodigal predicts protein-coding genes by identifying open reading frames and translation initiation sites, which are annotated as CDS, thus the prediction might be more variable. <br>
_(reference from Genome Analysis course's lectures, and also see References page)_


### 2. How can you evaluate the quality of the obtained functional annotation? 
We can evaluate the annotation by comparing results with  databases like UniProt or Pfam.

### 3. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?

### 4. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem? 


# Mapping 
### 1. What percentage of your reads map back to your contigs? Why do you think that is? 
### 2. What do you interpret from your read coverage differences across the genome? 
### 3. Do you see big differences between replicates?


# Read counting
### 1. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?


# Expression analyses  
### 1. If your expression results differ from those in the published article, why could it be? 
### 2. How do the different samples and replicates cluster together? 
### 3. How did you sort your differential expression results? Why?
### 4. Do you need a normalization step? What would you normalize against? Does DESeq do it?
### 5. What would you do to increase the statistical power of your expression analysis?
