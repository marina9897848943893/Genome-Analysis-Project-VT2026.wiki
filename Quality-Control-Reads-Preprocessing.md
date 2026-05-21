# Quality control
Quality control was performed on each sequence (both read1 and read2) on both the raw reads and the already trimmed ones for the rich medium (BH) and the serum conditions, using the following commads:

```bash
# FastQC on raw BH reads 
fastqc /home/marinky/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/raw/* \
	--outdir /home/marinky/Genome-Analysis-Project-VT2026/results/RNA-seq/QC_BH_raw

# FastQC on raw serum reads
fastqc /home/marinky/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/raw/* \
        --outdir /home/marinky/Genome-Analysis-Project-VT2026/results/RNA-seq/QC_Serum_raw

# FastQC on trimmed BH reads
fastqc /home/marinky/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trimmed/* \
        --outdir /home/marinky/Genome-Analysis-Project-VT2026/results/RNA-seq/QC_BH_trimmed

# FastQC on trimmed serum reads
fastqc /home/marinky/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trimmed/* \
        --outdir /home/marinky/Genome-Analysis-Project-VT2026/results/RNA-seq/QC_Serum_trimmed
```

### Discussion
The quality reports of the already trimmed paired-end samples (both read 1 and read 2 for each sequence) show that the overall sequence quality is high and no further trimming is required. <br> More specifically, all samples showed the per-base sequence quality high across the full read length, as well as, succeeded on basic statistics and adapter sequences metric. The most important metric to look out for is the per-base sequence quality, as it provides the distribution of quality scores across all bases at each position in the reads. <br> Although some other metrics, such as overrepresented sequences and sequence duplication levels, showed warnings, these are expected in RNA-seq datasets and do not necessarily indicate poor sequencing quality. <br> Generally, reads are often trimmed to remove low-quality bases or adapter sequences. Therefore, these samples on both rich medium (BH) and serum conditions, do not any affect downstream analyses and so the trimmed reads are suitable for further processing. <br> _(see references in References page)_
<br>
<img width="739" height="553" alt="image" src="https://github.com/user-attachments/assets/ab953dc5-6dac-4c19-b00a-cd57fa9f11b3" />
<br>
_Figure 1. Example of a good per-base sequence quality metric, from sample ERR1797969 read 1. The backgroud y-axis represent the quality based on the colors. Very good quality is denoted with green, reasonable quality with orange and poor quality with red._
<br>
<img width="740" height="558" alt="image" src="https://github.com/user-attachments/assets/d8f5a84c-4dad-4236-aa3d-a951c18f4f57" />
<br>
_Figure 2. Example of a good adapter content metric, from sample ERR1797969 read 1. It displays a cumulative plot of the percentage of reads which the sequence library has seen each of the adapter sequences at each position._

# Trimming of raw sequences
Since trimming was considered in the basic analyses of this project, the trimming of the raw sequences of both rich medium (BH) and serum conditions was done with the Trimmomatic software and the following parameters:
```bash
  trimmomatic PE -threads 1 -phred33 \
    "$READ1" "$READ2" \
    "$OUT_P1" "$OUT_U1" \
    "$OUT_P2" "$OUT_U2" \
    ILLUMINACLIP:/sw/arch/eb/software/Trimmomatic/0.39-Java-17/adapters/TruSeq3-PE.fa:2:30:10 \
    SLIDINGWINDOW:4:15 \
    MINLEN:36
```

### Discussion
After examining the report of the raw sequences for both conditions, the main thing that needed to be removed were the adapters. This is one is done using the ```ILLUMINACLIP``` function and specifically the adapter paired-end file ```TruSeq3-PE.fa```, which was obtained directly from the Trimmomatic installation on the UPPMAX environment, using the following commands:
```bash
$ module load Trimmomatic
$ dirname $(which trimmomatic)
/sw/arch/eb/software/Trimmomatic/0.39-Java-17/bin
$ cd /sw/arch/eb/software/Trimmomatic/0.39-Java-17
$ ls
adapters  bin  easybuild  LICENSE  trimmomatic-0.39.jar
$ cd adapters
$ ls
NexteraPE-PE.fa  TruSeq2-PE.fa  TruSeq2-SE.fa  TruSeq3-PE-2.fa  TruSeq3-PE.fa  TruSeq3-SE.fa
```
The ```TruSeq3-PE.fa``` adapter set was used since the sequences were paired-end, hence PE. Also, TruSeq2 adapters correspond to previous versions of machines, while Nextera adapters are specialized in DNA sequences used in DNA tagmentation, both of which do not apply in this case. TruSeq3‑PE‑2.fa was not used, as it contains additional adapters sequences and is intended for cases where the standard on does not fully remove the adapters. <br>
The ```SLIDINGWINDOW:4:15``` option, this sliding‑window approach removes low-quality bases, while preserving high-quality sequence. <br>
As for the minimum read length threshold ```MINLEN:36```, it was used to discard very short reads. <br>
The ```phred33``` option is also known as the standard Sanger format, while the other option ```phred64``` is an older Illumina format and no longer used very often. <br> _(see References page)_ <br> <br>
After trimming, only the paired reads (*.trim.paired.fq.gz) were checked for their quality using the FastQC software, with the same commands as stated above. <br>
Same as the already trimmed sequences, these also showed certain warnings. <br>
However, all following downstream analyses were performed using the already trimmed ones.