### Get bacterial genomes

Create a reservoir of bacterial genomes in FASTA format and store them in the subdirectories of the directory `genome/` grouped by `file2hash`.<br>
The name of each subdirectory should be the genome identifier.<br>
For example,

    $ ls -d genome/*/* | wc -l
    120
    $ ls -d genome/*/* | head -3
    genome/106/2568628
    genome/11/5064078
    genome/110/5687818
    $ ls genome/106/2568628/
    2568628.dna

In this example the genome names are GenBank assembly identifiers.<br>
Remove contigs of length below 1000 bp.

### Prepare data for `request_closest.sh` and `request2dissim.sh`

Find CDSs in the genomes with Prodigal, create files `<asm>.cds`:

    $DT/trav genome  "prodigal  -o /dev/null  -i %d/%h/%f/%f.dna  -d %d/%h/%f/%f.cds"

Create files with CDS hashes `<asm>.hash-CDS`:

    $DT/trav genome "$DT/genetics/fasta2hash %d/%h/%f/%f.cds %d/%h/%f/%f.hash-CDS  -cds \
        -gene_finder prodigal  -min_prot_len 150"

Create files with protein hashes `<asm>.hash-PRT`:

    $DT/trav genome "$DT/genetics/fasta2hash %d/%h/%f/%f.cds %d/%h/%f/%f.hash-PRT  -cds \
        -gene_finder prodigal  -min_prot_len 150  -translate"

Create protein FASTA files `<asm>.prot`:

    $DT/trav genome "$DT/genetics/fasta2hash %d/%h/%f/%f.cds %d/%h/%f/%f.hash-PRT1  -cds \
        -gene_finder prodigal  -translate  -min_prot_len 0  -out_prot %d/%h/%f/%f.prot \
        && rm %d/%h/%f/%f.hash-PRT1"

Find universal proteins using the BUSCO HMMs `bacteria_odb10.LIB` and create FASTA files `<asm>.prot-univ` with segments of universal proteins matching HMMs:

    $DT/trav genome "$DT/genetics/prots2hmm_univ.sh %d/%h/%f/%f bacteria_odb10.LIB 1 log"

Create files with Pfam HMM hashes `<asm>.hash-HMM`:

    $DT/trav genome "$DT/genetics/prots2hmm_hash.sh %d/%h/%f/%f.prot Pfam-A.hmm \
        0 %d/%h/%f/%f.HMM %d/%h/%f/%f.hash-HMM log"


### Create an incremental distance tree directory `inc/`

    $DT/phylogeny/distTree_inc_init.sh inc 1 "" 0 NAN NAN "" 0


### Update the table `FreqHash`

    select GenomeHash.[type], GenomeHash.[hash]   -- PAR
      into #T
      from      GenomeHash (nolock)
           join Genome (nolock) on Genome.id = GenomeHash.genome
      where Genome.tax_root = 2  -- PAR ??
      group by GenomeHash.[hash], GenomeHash.[type]
      having count(*) > 5000  -- PAR  -- k; log^x(n) can be used !??
      option (hash join);
    truncate table FreqHash;
    insert into FreqHash (tax_root, [type], [hash])
      select                     2, [type], [hash]
        from #T;

