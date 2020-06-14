# Get bacterial genomes

Create a reservoir of bacterial genomes in FASTA format and store them in the subdirectories of the directory `genome/`.<br>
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

# Create files for `request_closest.sh` and `request2dissim.sh`

Find CDSs in the genomes with Prodigal, create files `<asm>.cds`:

    $DT/trav genome  "prodigal  -o /dev/null  -i %d/%f/%f.dna  -d %d/%f/%f.cds"

Create files with CDS hashes `<asm>.hash-CDS`:

    $DT/trav genome "$DT/genetics/fasta2hash %d/%f/%f.cds %d/%f/%f.hash-CDS  -cds  \
        -gene_finder prodigal  -min_prot_len 150"

Create files with protein hashes `<asm>.hash-PRT`:

    $DT/trav genome "$DT/genetics/fasta2hash %d/%f/%f.cds %d/%f/%f.hash-PRT  -cds  \
        -gene_finder prodigal  -min_prot_len 150  -translate"

Create protein FASTA files `<asm>.prot`:

    $DT/trav genome "$DT/genetics/fasta2hash %d/%f/%f.cds %d/%f/%f.hash-PRT1  -cds  \
        -gene_finder prodigal  -translate  -min_prot_len 0  -out_prot %d/%f/%f.prot \
        && rm %d/%f/%f.hash-PRT1"

Find universal proteins using the BUSCO HMMs `bacteria_odb10.LIB` and create files `<asm>.univ` (universal proteins with matching HMMs) and `<asm>.prot-univ` (FASTA files with segments of universal proteins matching HMMs):

    $DT/trav genome "$DT/genetics/prots2hmm_univ.sh %d/%f/%f bacteria_odb10.LIB 1 log"

Create files with Pfam HMM hashes `<asm>.hash-HMM`:

    $DT/trav genome "$DT/genetics/prots2hmm_hash.sh %d/%f/%f.prot Pfam-A.hmm \
        0 %d/%f/%f.HMM %d/%f/%f.hash-HMM log"

(not finished)