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

### Create files for `request_closest.sh` and `request2dissim.sh`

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


***
**The below text should be modified**

### Create an incremental distance tree directory `inc/`

    $DT/phylogeny/distTree_inc_init.sh inc 1 "" 0 NAN NAN "" 0

Copy parameter files and scripts into `inc/`:

    cp $DT/phylogeny/inc/GenaBank/bacteria/grid_min          inc/
    cp $DT/phylogeny/inc/GenaBank/bacteria/dissim_boundary   inc/
    cp $DT/phylogeny/inc/GenaBank/bacteria/genogroup_barrier inc/
    cp $DT/phylogeny/inc/GenaBank/bacteria/hybridness_min    inc/
    cp $DT/phylogeny/inc/GenaBank/bacteria/variance          inc/
    cp $DT/phylogeny/inc/GenaBank/bacteria/*.sh              inc/

If the Univa Grid Engine is not available then the 120 example sequences can be processed by disabling the grid engine by this command:

    echo "10000" > inc/grid_min

### Test `inc/request2dissim.sh`
Identifiers from the example data are used.

    echo "NR_024706.1  NR_028658.1" >  req
    echo "NR_024832.1  NR_028765.1" >> req
    inc/request2dissim.sh req out log

The result should be:

    $ echo $?
    0
    $ cat out
    NR_024706.1	NR_028658.1	1.083605e+01
    NR_024832.1	NR_028765.1	5.060750e+00
    $ ls log
    ls: cannot access 'log': No such file or directory

The file `log` does not exist because `inc/request2dissim.sh` has finished successfully.<br>
Otherwise `log` would have contained error messages.

    rm req out

### Build an initial tree
Create a list of objects `start.list` for the initial tree:

    ls seq | sort -R | head -100 | sort > start.list

Backup `inc/` just in case:

    cp -r inc inc1

Build an initial tree for 100 sequences:

    $DT/phylogeny/distTree_inc_complete.sh inc start.list
    # Time: 4 min. for 100 objects

On finishing, a Data Master format file `data.dm` is created.<br>
This file contains a two-way attribute "dissim" - dissimilarity matrix computed by `inc/request2dissim.sh`.

### Test `inc/request_closest.sh`
An identifier from the example data is used.

    inc/request_closest.sh NR_024706.1

A list of 99 identifiers should be printed.

### Build a tree incrementally from the initial tree
Create a list of objects `new.list` to add to the tree incrementally:

    ls seq > seq.list
    $DT/setMinus seq.list start.list > new.list
    rm seq.list

Backup `inc/` just in case:

    rm -rf inc1
    cp -r inc inc1

Transfer the objects in `new.list` to `inc/new/`:

    $DT/trav new.list "touch inc/new/%f"
 
Run on a computer with large memory:

    $DT/phylogeny/distTree_inc.sh inc 1
    # Time: adding ~300 objects/hour

On finishing, a Data Master format file `leaf_errors.dm` is created.<br>
This file contains two attributes defined on objects:
* "leaf_error": normalized object criterion, which theoretically has a standard normal distribution;
* "deformation": relative object deformation, which theoretically has the distribution of a maximum of 100 chi^2 with 1 degree of freedom (if the tree has 100 objects).

Large values of these attributes identify outlier objects.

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

