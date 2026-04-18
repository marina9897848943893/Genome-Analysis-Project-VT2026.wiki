# Quality Control
Quality control was performed only on Illumina reads just as a precaution, using the following commads:

```bash
# FastQC on Illumina reads 
fastqc /proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/* \
	--outdir /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/Illumina-Nanopore/QC-Illumina_Nanopore
```

### Discussion
Before doing the genome assembly, the usual process is to also do quality control on all the three types of sequencing reads. While, the Illumina sequences provided for this project are clean, I did quality control on them just in case, using the software FastQC. <br> On the other hand, the long reads require other softwares that were not installed in UPPMAX, one example is LongQC, and had to be run locally. This was not a problem in this case, since some assemblies, like Canu that takes the PacBio sequences, have implemented software that does any necessary preprocessing and the Nanopore sequences provided were also clean, as SPAdes software does expect. 

# Genome assembly using PacBio reads
This step was performed using Canu software and the following commands:

```bash 
# Canu assembly on PacBio reads
canu \
	-p E.faeciumE745 \
	-d /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Canu-assembly-PacBio \ 
	genomeSize=3.2m \
	-raw \
	-pacbio /proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/genomics_data/PacBio/*.fastq.gz \
	useGrid=false \
	bamOutput=false
```
The output was:
```bash
$ grep '>' E.faeciumE745.contigs.fasta | wc -l
10

$ grep '>' E.faeciumE745.contigs.fasta
>tig00000001 len=2775136 reads=12700 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=4950-2769875
>tig00000002 len=218569 reads=697 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-218569
>tig00000003 len=28879 reads=49 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-28879
>tig00000004 len=14734 reads=7 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-14734
>tig00000005 len=40013 reads=154 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=5972-38394
>tig00000006 len=15016 reads=18 class=contig suggestRepeat=no suggestBubble=yes suggestCircular=no trim=0-15016
>tig00000007 len=16122 reads=10 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=2493-13248
>tig00000009 len=24834 reads=30 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-24834
>tig00000010 len=15455 reads=17 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=2295-11613
>tig00000011 len=7042 reads=1 class=contig suggestRepeat=yes suggestBubble=no suggestCircular=no trim=0-7042
```

### Discussion
This approach resulted in 10 contigs, out of which 4 are flagged by the software as circular _("suggestCircular=yes")_. As opposed to the paper which after discarding the ones with low coverage, it resulted in 5 circular plasmid sequences and 5 non-overlapping contigs. This difference is not necessarily a problem because the first contig, which is also the longer one (2,775,136 bp), likely corresponds to the complete chromosome of _E.faecium_, aligning with the genome size stated in the original study _(see References page under NCBI website)_, although some deviations may appear. The rest of the identified contigs are likely plasmids, as also stated in the original paper. <br> A follow up plasmid analysis later on, will provide insights into these detected contigs and categorize them further.

# Genome assembly using Illumina and Nanopore reads (**extra analysis**)
This step was performed using SPAdes software, with the following commands:
```bash
# SPAdes assembly on Illumina and Nanopore reads
spades.py --pe1-1 /home/marinky/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/*_1_clean.fq.gz \
	--pe1-2 /home/marinky/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/*_2_clean.fq.gz \
	--nanopore /home/marinky/Genome_Analysis/1_Zhang_2017/genomics_data/Nanopore/* \
	-o /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/Illumina-Nanopore/SPAdes-assembly-Illumina_Nanopore
```
Which resulted in more contigs:
```bash
$ grep '>' contigs.fasta | wc -l
45

$ grep '>' contigs.fasta
>NODE_1_length_840748_cov_42.698360
>NODE_2_length_557523_cov_53.040277
>NODE_3_length_488217_cov_38.295383
>NODE_4_length_295863_cov_41.167183
>NODE_5_length_215377_cov_44.812332
>NODE_6_length_212759_cov_102.864112
>NODE_7_length_163638_cov_64.937873
>NODE_8_length_140172_cov_37.161829
>NODE_9_length_73637_cov_93.923133
>NODE_10_length_62897_cov_74.026034
>NODE_11_length_35882_cov_232.232618
>NODE_12_length_29580_cov_57.183878
>NODE_13_length_9417_cov_147.340953
>NODE_14_length_5232_cov_70.113772
>NODE_15_length_3276_cov_241.102763
>NODE_16_length_519_cov_37.771552
>NODE_17_length_446_cov_35.685422
>NODE_18_length_387_cov_37.397590
>NODE_19_length_375_cov_31.812500
>NODE_20_length_356_cov_0.481728
>NODE_21_length_352_cov_38.013468
>NODE_22_length_341_cov_35.150350
>NODE_23_length_341_cov_30.041958
>NODE_24_length_332_cov_0.274368
>NODE_25_length_311_cov_39.867188
>NODE_26_length_266_cov_38.578199
>NODE_27_length_249_cov_35.623711
>NODE_28_length_243_cov_32.414894
>NODE_29_length_228_cov_34.907514
>NODE_30_length_224_cov_32.189349
>NODE_31_length_163_cov_30.490741
>NODE_32_length_128_cov_136.301370
>NODE_33_length_126_cov_32.957746
>NODE_34_length_124_cov_131.797101
>NODE_35_length_117_cov_26.435484
>NODE_36_length_113_cov_28.155172
>NODE_37_length_112_cov_52.877193
>NODE_38_length_112_cov_40.964912
>NODE_39_length_95_cov_28.800000
>NODE_40_length_80_cov_144.920000
>NODE_41_length_77_cov_30.727273
>NODE_42_length_62_cov_3.000000
>NODE_43_length_62_cov_1.428571
>NODE_44_length_61_cov_69.833333
>NODE_45_length_56_cov_68.000000
```

### Discussion
This resulted in 45 contigs, some of which are very short and have low coverage (_i.e._ NODE 42, 43 etc.). This foreshadows that this assembly is likely of poor quality. Further evaluation will determine which of the two assemblies is better suited for subsequent analyses.