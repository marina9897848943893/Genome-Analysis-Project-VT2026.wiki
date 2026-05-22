# Essential genes for growth in human serum - Extra analysis
The first step, as stated in the methods of the original paper, was to remove the adapter sequences in each sample, and then trim the first 6 nucleotides, namely the barcodes. Then keep only the reads that have more than 16 nucleotides. All done using the Cutadapt software and the following commands:
```bash
for f in /home/marinky/Genome_Analysis/1_Zhang_2017/transcriptomics_data/Tn-Seq_*/*.fastq.gz
do
    base=$(basename $f .fastq.gz)


    # Trim the 30‑bp transposon end
    cutadapt \
        -g AACAGGTTGGATGATAAGTCCCCGGTCTTC \
        -O 10 \
        -o $OUT/${base}_trimmed.fastq.gz \
        $f

    #Trim the first 6 nt
    cutadapt \
        -u 6 \
        -o $OUT/${base}_trimmed6.fastq.gz \
        $OUT/${base}_trimmed.fastq.gz

    #Keep only reads ≥ 16 nt
    cutadapt \
        -m 16 \
        -o $OUT/${base}_final.fastq.gz \
        $OUT/${base}_trimmed6.fastq.gz
```

Then continue the analysis with mapping to the reference genome, using BWA software, then read counting using HTSeq and last but not least, differential expression analysis using DESeq2 once again, to identify the essential genes that contribute to growth in the human serum.

### Discussion
However, something might have gone wrong when doing the preprocessing of the sequences, because the genes I get are not at all similar to the ones identified in the original paper. <br> This may be due to the fact that the reads are still too long, even after removing the 6 nucleotides at 3’ and the transposon in 5’ of the sequence. Also the BAM files do not map well to the genome (BHI samples 58.67%, 66.32% and 70.21% & HSerum 81.56%, 80.43% and 78.16%). Probably the first part of this analysis didn't go as planned and there is an error there that impacts the results.  <br> Nevertheless, the results are shown below: <br>

|GeneID | baseMean | log2FoldChange | lfcSE | stat | pvalue | padj | ftype | length_bp | gene | EC_number | COG | product|
|-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --|
  | PHJJKLOP_00928 | 86.7968927249038 | -9.88952489334632 | 2.85736338374887 | -3.46106657262865 | 0.000538039741257854 | 0.0407565104002824 | CDS | 789 | agaC_1 |   | COG3715 | N-acetylgalactosamine permease IIC component 1|
  | PHJJKLOP_01048 | 13.6339908038162 | -21.7908883596746 | 3.53113344093674 | -6.17107473397943 | 6.7827350610967e-10 | 8.2206748940492e-08 | CDS | 1260 | lysA | 4.1.1.20 | COG0019 | Diaminopimelate decarboxylase|
  | PHJJKLOP_01718 | 37.5075356587519 | -22.5678167200668 | 3.5519039652796 | -6.3537237888948 | 2.10164065470196e-10 | 3.18398559187347e-08 | CDS | 1140 | dapE | 3.5.1.18 |   | putative succinyl-diaminopimelate desuccinylase|
  | PHJJKLOP_02940 | 32.4081698382025 | -22.5320430542176 | 3.53668978030753 | -6.370941319105 | 1.8787151932517e-10 | 3.18398559187347e-08 | CDS | 1044 |   |   |   | hypothetical protein|


After some careful consideration I decided to not continue with this analysis, due to time constraints.