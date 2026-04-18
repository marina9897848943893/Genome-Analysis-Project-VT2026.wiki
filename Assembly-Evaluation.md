# Evaluation of PacBio assembly
This step was performed using Quast software and the following commands:

```bash 
# Quast assembly evaluation on PacBio reads
python /sw/arch/eb/software/QUAST/5.3.0-gfbf-2024a/bin/quast.py /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Canu-assembly-PacBio/E.faeciumE745.contigs.fasta \
	-o /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/PacBio/Quast-evaluation-PacBio
```

### Discussion
Based on the report provided by the Quast software _(see results folder)_, this assembly seems to be remarkably cohesive, as it consists of only 10 total contigs

# Evaluation of Illumina-Nanopore assembly
This step was performed using Quast software and the following commands:

```bash 
# Quast assembly evaluation on Illumina-Nanopore reads
python /sw/arch/eb/software/QUAST/5.3.0-gfbf-2024a/bin/quast.py /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly/Illumina-Nanopore/SPAdes-assembly-Illumina_Nanopore/contigs.fasta \
	-o /home/marinky/Genome-Analysis-Project-VT2026/results/Genome_Assembly//Illumina-Nanopore/Quast-evaluation-Illumina_Nanopore
```

### Discussion
This assembly ..

# Overall conclusions 
