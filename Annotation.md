# Structural and functional genome annotation of PacBio assembly
This step was performed using Prokka software (default is the bacterial annotation) and the following commads:
```bash
# Prokka annotation on PacBio reads
prokka /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Canu-assembly-PacBio/E.faeciumE745.contigs.fasta \
       --outdir /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Prokka-annotation-PacBio/Prokka_PacBio \
       --prefix Annotation_PacBio \
       --genus Enterococcus \
       --species faecium \
       --strain E745 
```

### Discussion
As it can be seen from the results _(see results folder)_, the genome annotation of the _E. faecium_ assembled genome identified 3,122 protein coding-sequences, which is consistent with expectation for bacterial genomes of this size _(see References page)_. In addition, 85 tRNA genes and a single tmRNA gene were detected. <br> Overall these findings suggest that the assembled genome is also biologically meaningful. <br> In order to visualize the annotation, I used the Artemis Comparison tool (ACT), which is used for the visualisation of comparisons between complete genome sequences and associated annotation. Furthermore, Artemis is especially useful in analysing the compact genomes of bacteria, and will cope with sequences of any size from small genes to whole genomes _(see References page)_. <br> <br> The annotation as can be seen in ACT is shown below:
<img width="962" height="442" alt="artemis_annotation" src="https://github.com/user-attachments/assets/2f8e940d-110e-46f1-bbfd-adc1921d6555" />
<br> _Figure 1. Artemis visualization of the annotation as obtained by Prokka software_

# Orthology-based functional genome annotation of PacBio assembly
This step was performed using the EggNOGmapper software and the following commads:
```bash
# EggNOGmapper annotation on PacBio reads
emapper.py \
	--data_dir /home/marinky/Genome-Analysis-Project-VT2026/code/resources/eggnog-mapper/rackham \
	--itype genome \
	--genepred prodigal \
	-i /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Canu-assembly-PacBio/E.faeciumE745.contigs.fasta \
	--output_dir /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/EggNOGmapper-annotation-PacBio \
	-o EggNOGmapper_PacBio \
	--cpu 2
```

### Discussion
The resulting .annotations file assigns functional category to each annotated gene, based on orthologous groups. To identify the main categories I used the following command:

```bash
$ grep -v "^#" EggNOGmapper_PacBio.emapper.annotations | cut -f7 | sort | uniq -c
```
And the output is:
```bash
$ 
336 -
70 C
1 CG
4 CH
4 CO
1 CP
45 D
1 DJ
121 E
1 EF
13 EGP
4 EH
1 EJ
1 EM
4 EP
2 EQ
3 ET
94 F
1 FG
1 FK
259 G
6 GK
8 GM
3 GT
42 H
1 HP
53 I
10 IQ
1 IU
163 J
1 JKL
243 K
2 KL
1 KLT
1 KOT
4 KT
362 L
1 LU
2 LV
157 M
4 MNU
1 MO
1 MU
1 NOT
1 NOU
14 NU
48 O
3 OU
94 P
14 Q
1 QT
610 S
54 T
72 U
1 UW
61 V
```
Each letter corresponds to one functional category. A large proportion of the annotated genes were assigned to the unknown function category (S). Among the characterized genes, the most abundant functional groups included those involved in replication, recombination and repair (L), transcription (K), and translation (J). Additionally, a significant number of genes were associated with metabolic processes, particularly carbohydrate (G), amino acid (E), and nucleotide metabolism (F). Furthermore, the vast majority of the genes annotated are multi-function genes _(for each corresponding category see the References page)_.
