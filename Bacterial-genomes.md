# Get bacterial genomes

Create a reservoir of bacterial genomes and store them in the subdirectories of the directory `genome/`.<br>
The name of each subdirectory should be the genome identifier.<br>
For example,

    $ ls genome/ | wc -l
    120
    $ ls genome/ | head -3
    1009688
    10135698
    1046658
    $ ls genome/1009688
    1009688.dna

In this example the genome names are GenBank assembly identifiers.<br>
Remove contigs of length below 1000 bp.

# Prepare for dissimilarity computation

Find CDSs in the genomes with Prodigal, create files `<asm>.cds`:

    $DT/trav genome  "prodigal  -o /dev/null  -i %d/%f/%f.dna  -d %d/%f/%f.cds"

Create files with CDS hashes:

    $DT/trav genome "$DT/dissim/fasta2hash %d/%f/%f.cds %d/%f/%f.hash-CDS  -cds  \
        -gene_finder prodigal  -min_prot_len 150"
