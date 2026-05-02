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
### 3. How many contigs do you expect? How many do you obtain? 
### 4. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?
### 5. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer? 
### 6. Some assemblers can include a read-correction step before doing the assembly. What is this step doing? 


# Assembly evaluation 
### 1. How does your assembly compare with the reference assembly? What could have caused the differences?
### 2. Do you think your assembly is better/worse than the public one? 


# Annotation
### 1. What types of features are detected by the software? Would you trust the prediction of some features over others and why? 
### 2. How can you evaluate the quality of the obtained functional annotation? 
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
