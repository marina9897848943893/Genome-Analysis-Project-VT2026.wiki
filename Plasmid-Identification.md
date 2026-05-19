# Plasmid identification of _E. faecium_ contigs from PacBio assembly
This step was to be performed in PlasmidFinder online tool, but it didn’t detect any hits using the Enterobacteriales database. However, with the Gram-positive database at 95% identity and 60% coverage, there were also some occurences were no hits were found. Same thing when lowering the threshold for minimum identity and when lowering both the minimum identity and the coverage. <br> I have also tried the Proksee online tool, but still didn't produce the desired outcome of identifying the rest of the contigs in the .contigs.fasta file that I have got from the assembly of PacBio reads. <br> The best way to continue was to separate the contigs into individual FASTA files and exclude the first and longest contig, as it represents the chromosome. Each remaining contig was then analyzed using the BLAST tool to identify the plasmid sequences. For each BLAST result, the top hit (_i.e._, the one with the highest sequence similarity) that also had "Enterococcus faecium strain E745" as its species naeme, was selected to determine the corresponding plasmid using the NCBI GenBank database. This approach is consistent with the methodology described in the original study. <br> The basic code used for this approach is shown below:
```bash
# Split contigs
awk '
/^>/ {
    name = substr($1,2)
    file = name ".fasta"
}
{ print > file }
' ../Canu-assembly-PacBio/E.faeciumE745.contigs.fasta


# Find largest contig to remove
largest=$(for f in *.fasta; do
    len=$(grep -v "^>" "$f" | tr -d '\n' | wc -c)
    echo "$len $f"
done | sort -nr | head -n1 | awk '{print $2}')
rm "$largest"


# BLAST on separate fasta to identify each plasmid
for file in *.fasta
do
    base=$(basename "$file" .fasta)

    blastn \
        -query "$file" \
        -db /sw/data/blast_databases/nt \
        -out "${base}_blast.txt" \
        -outfmt "6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore sscinames stitle" \
        -num_threads 2
done
```

### Discussion
The results for each of the contigs is shown below:
|Contig name|Accession number|Corresponding plasmid|
|-----------|----------------|---------------------|
|tig00000001|-|Chromosome|
|tig00000002|CP014530.1|Enterococcus faecium strain E745 plasmid pl1, complete sequence|
|tig00000003|CP014534.1|Enterococcus faecium strain E745 plasmid pl5, complete sequence|
|tig00000004|CP014530.1|Enterococcus faecium strain E745 plasmid pl1, complete sequence|
|tig00000005|CP014531.1|Enterococcus faecium strain E745 plasmid pl2, complete sequence|
|tig00000006|CP014534.1|Enterococcus faecium strain E745 plasmid pl5, complete sequence|
|tig00000007|CP014533.1|Enterococcus faecium strain E745 plasmid pl4, complete sequence|
|tig00000009|CP014535.1|Enterococcus faecium strain E745 plasmid pl6, complete sequence|
|tig00000010|CP014532.1|Enterococcus faecium strain E745 plasmid pl3, complete sequence|
|tig00000011|CP014532.1|Enterococcus faecium strain E745 plasmid pl3, complete sequence|

Therefore, in the asssembled genome, I managed to identify plasmids 1-6. The plasmids identified in the original paper, are shown in Additional file 1, that I also provide below: <br>
<img width="530" height="250" alt="image" src="https://github.com/user-attachments/assets/b98911e9-9ec3-4b5d-acc8-5415931779d9" />
<br> _Additional file 1. Genome sequencing information of E. faecium E745_
<br> <br> As it can be seen, each of the plasmids identified in the original study are successfully found in my assembly as well. However, some contigs were aligned to the same plasmids, which is an indication of a small fragmentation in the assembly (which also might have impact the difference in the contig number between the original study and what I have found). The reason for this might be that they assembled the genome using PacBio reads and then also using Nanopore and Illumina reads for polishing and detecting certain gaps, while I used PacBio reads alone.