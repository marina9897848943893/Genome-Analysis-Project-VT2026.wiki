
|Date|Notes|
|:--:|-----|
|**25/03**|Read the paper and made sure to understand it for the upcoming seminar on the 27th|
|**28/03 -29/03**|Constructed a draft for the project plan|
|**06/04 -10/04**|Worked on the GitHub wiki until the deadline|
|**14/04**|Trying to find a software similar to FastQC but that works on long-read data for using on Nanopore and PacBio <br> _(student manual says that it works on short read data, <u>but</u> Babraham FastQC manual states that from Version 0.9.0 it can accomodate PacBio long-reads, and from Version 0.11.3 Nanopore long-reads)_|
||Using command _"module spider fastqc"_, I can see the available versions, which are FastQC/0.12.1-Java-11 and FastQC/0.12.1-Java-17, thus newer than 0.11.3 and can accomodate both PacBio and Nanopore reads <br> _(for software manual see References section)_|
||Decided on using LongQC instead for Nanopore and PacBio long-reads (doesn't exist in UPPMAX, so i'll have to ask the TAs in tommorow's lab if I can download it|
||So for now I'll continue on FastQC for Illumina reads|
||I came to the conclusion that everytime I create a new .sh file code (using the command _"nano <name>.sh"_), I then have to type the following commands: <br> - git add <name>.sh <br> - git commit -m "corresponding message" <br> - git push <br> - sbatch <name>.sh|
||For some reason FastQC fails, because it cannot read the files - I'll have to check it again (although I think that the problem is that it cannot read the soft link and I'll have to just put the original working directory)|
|**15/04**|Fixed it and now works fine for Illumina reads|
||No need to do quality control or trimming for PacBio, so I will start on the genome assembly step with Canu (which takes 2-2.5h)|
||Fixed some problems in the Canu batch script with the help of the TA|
||Continued with doing quality control using FastQC on just cleaned Illumina fastq files and then transfered them to my local folder to be able to open them, using the command _"scp marinky@pelle.uppmax.uu.se:/home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/Illumina-Nanopore/QC-Illumina_Nanopore/* ."_|
||Everything looks fine on cleaned FastQC sequences, so I will continue with creating a bash script for Illumina and Nanopore reads, to do genome assembly using the software SPAdes|
||In the SPAdes sciprt I have to include both files for Illumina reads with the command _"--pe1-1 1_left.fastq --pe1-2 1_right.fastq"_ and then I have to explicitly include the _"--nanopore"_ option for the Nanopore reads _(for software manual see the References section)_|
||Since I still have a bit of time left, and the Canu assembly for PacBio reads has finished, I will continue with the evaluation of that using Quast (which, as stated in the manual takes the contigs.fa file that was created from Canu assembly)|
||And now I'll continue with Quast evaluation on the assembly created using Illumina and Nanopore|
||Until tommorow's lab I'll continue with analyzing which assembly is the best, in order to do the rest of the analyses with that one, and with writing the descriptions of each step I have done today|
|**16/04**|Had the meeting with the TA about the genome assembly today and fixed some problems I had about the local GitHub not connecting properly to the remote one|
||Uploaded some important results in the corresponding GitHub folder and continued with writing the descriptions of each step I had already done|
|**19/04**|After concluding that the best assembly is the one with the PacBio reads, I did BUSCO extra analysis on that assembly|
|**20/04**|I will do now the structural and functional annotation of PacBio reads using Prokka|
||Prokka gave as a result 12 files but I think that the most important one is the .txt one (which I uploaded in results folder)|
||There is also a big .err file that I have to ask the TAs about it|
||Since I also want to do EggNOGmapper annotation along with the Prokka one, I changed the names of the resulted Prokka files using the command _"for f in Annotation_PacBio*; do mv "$f" "Prokka__ _$f"; done"_, just to be more clear which is which on the results folder in GitHub|
||I start by running the script for EggNOGmapper and while that is running I'll do the visualization for Prokka annotation, the plasmid identification and the antibiotic resistance, that do not require running in UPPMAX and can be done online|
||Based on the EggNOGmapper manual _(see References page)_ I used the code to run search and annotation for assembled contigs, using MMseqs2 "blastx" hits for gene prediction|
||This did not work so I used Diamond and also the option _"--genepred prodigal"_, but then I get the same error as before that the specific dmnd is not present|
||I have also tried using the online version of EggNOGmapper but for some reason there is a 504 Gateway error|
||I decided to skip EggNOGmapper annotation all together, since I plan on doing more extra analyses than the ones it was asked for|
||Later on, I have to interpret the ACT visualization of Prokka annotation .gbk file|
||I continued with uploading the fasta contigs file of _E.faecium_ to PlasmidFinder but it resulted in some no-hits, so I re-did it with lower threshold for similarity and for coverage|
||Since I have also used another web-based tool, called Proksee, and it also resulted in no-hits, I'll continue with a different approach, using NCBI Genbank database like they also used in the original paper|
||There was an error about not connecting to BLAST because I used _"db -remote"_ so I changed _"db nt"_ to _"db /sw/data/blast_databases/nt"_ and also removed _"db -remote"_ |
||While that is running, I will do the antibiotic resistance analysis in ResFinder online|
|**21/04**|With the help of the TA we managed to get EggNOGmapper working so I will also do that|
||Now I will continue with writing the wiki and the interpretations for all of the analysis I did yesterday|
||I will also plan on doing MUMmerplot or BLAST-ACT for synteny comparison between _E. faecium_ and _E. faecalis_|
||I downloaded the _E. faecalis_ reference genome from this website: https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/393/015/GCF_000393015.1_Ente_faec_T5_V1/|
|**24/04**|I tried to get Artemis (ACT) open the BLAST synteny results but no format seems to be working (I tried txt, xml, tsv, gff), so I will just do MUMmerplot|
|**25/04**|MuMmerplot worked fine so now, until the mandatory session on 28/04, I'll continue with writing the descriptions and discussions for each of the analyses I've done this past week|
|**28/04**|With the help of the TA we added a command in my BLAST script to identify each of the contigs and now I'll continue with writing the descriptions and discussions for each of the analyses, as well as answering grade 4 and 5 questions|
|**10/05**|I have started doing the quality control on the RNA-seq reads for BH and serum on both raw and trimmed files to check which is the best one to continue the downstream analyses|
||Quality control on trimmed sequences shows some warnings and I don't know if I am supposed to trim more, so I'll ask the TA tommorow on the mandatory session|
|**11/05**|Trimmed sequences are fine to work with and I'll use paired as they also did in the paper|
||We also discussed with the TA some questions I had about the grade 4 questions we have to answer, and we came to the conclusion that after I finish the RNA-seq analyses I havr to also do MUMmerplot on the assembled genome and the one they did in the original paper|
|**12/05**|I will do now the mapping for BH and serum and also the post mapping analyses that include converting the SAM file to BAM, then sorting and indexing it|
||For some reason it stopped prematurely but with no errors, so I'll have to ask the TAs how to fix it|
|**13/05**|We managed to fix the problem that was in the loop, by doing the sorting and indexing of the bam files in another slurm job in _"/proj/uppmax2026-1-61/nobackup/Marina2/SAM_files"_|
||Then with the _"cp"_ commands I copied the sorted BAM files and their indexes at the corresponding folders in my results folder (ERR1797969, ERR1797970 and ERR1797971 to BAM-BH folder and ERR1797972, ERR1797973 and ERR1797974 to BAM-Serum folder)|
||Then I continued with counting the features using HTseq software but there was an error for the .gff annotation file, because Prokka works by adding at the end of the file the FASTA file|
||To overcome that error I needed to manually delete that part of the .gff file and then use _"scp"_ command to save it into my uppmax folder|
||Then for the script to be able to work I needed to rename the new .gff.txt file to .gff using the command _"mv"_|
||Finished with the counting features as well|
|**14/05**|Started doing the differential expression analysis using DESeq2 in UPPMAX, but there was an error _"Error in DESeqDataSet(se, design = design, ignoreRank) : all samples have 0 counts for all genes. check the counting script"_|
||With the help of an AI tool, I think the problem was that I used the option _"-t gene"_ in my HTSeq code, when I should have used _"-t CDS"_|
||The DESeq2 worked fine now|
|**15/05**|I continued with doing further interpretation on the DESeq2 results, namely keep only the significant genes (padj < 0.05) and classify them as serum-upregulated genes (>1) and BH-upregulated genes (<-1) and then assign names to the genes|
|**16/05**|I tried to identify the genes that are essential for growth in human serum for extra analysis, using a similar pipeline as the one I did before with the RNA-seq data|
||I didn't find the same genes as they identified in the original paper, so I'll have to ask the TAs at the next mandatory session if that analysis is enough|
||Now I'll continue with the interpretation of the RNA-seq steps and writing the wiki|
|**19/05**|Had to remove adapters and cut sequences from the tn-seq data before doing the analysis|
||Also trimming needs to be done because it's included in the basic analyses|
||To be able to find the adapters, I needed to run _"module load Trimmomatic"_, then _"dirname $(which trimmomatic)"_ and the given directory was _"/sw/arch/eb/software/Trimmomatic/0.39-Java-17/bin"_, so the adapters are located under: _"/sw/arch/eb/software/Trimmomatic/0.39-Java-17/adapters"_|
|**20/05**|I still get different results from the ones on the paper|
||This was probably because I still have reads with high length|
||So, I decided to finish with the wiki and answering the questions, and if I have time before the deadline I'll get back to that extra analysis|