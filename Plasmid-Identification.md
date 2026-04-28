# Plasmid identification of _E. faecium contigs_ from PacBio assembly
This step was to be performed in PlasmidFinder online tool, but it didn’t detect any hits using the Enterobacteriales database. However, with the Gram-positive database at 95% identity and 60% coverage, there were also some occurences were no hits were found. Same thing when lowering the threshold for minimum identity and when lowering both the minimum identity and the coverage. <br> I have also tried the Proksee online tool, but still didn't produce the desired outcome of identifying the rest of the contigs in the .contigs.fasta file that I have got from the assembly of PacBio reads. <br> The best way to continue was to separate the contigs into individual FASTA files and exclude the first and longest contig, as it represents the chromosome. Each remaining contig was then analyzed using the BLAST tool to identify the plasmid sequences. For each BLAST result, the top hit (_i.e._, the one with the highest sequence similarity) was selected to determine the corresponding plasmid using the NCBI GenBank database. This approach is consistent with the methodology described in the original study. <br> The basic code used for this approach is shown below:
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
|tig00000002|CP014530.1|Enterococcus faecium strain E745 plasmid pl1|
|tig00000003|CP014534.1|Enterococcus faecium strain E745 plasmid pl5|
|tig00000004|||
|tig00000005|||
|tig00000006|||
|tig00000007|||
|tig00000009|||
|tig00000010|||
|tig00000011|||