These instructions will set up the same software as is used by NCBI to build the prokaryotic 16S rRNA phylogenetic tree _with 2 caveats_:
- the software will use the grid engine if the number of objects in the tree is large;
- at NCBI an SQL Server database is used to reflect the status of each object: in tree, not yet in tree, outlier type.

### Dependencies
NCBI BLAST - commands `blastn`, `makeblastdb` should run.

### Get sequences

Create a directory `seq/` containing prokaryotic 16S rRNA sequences in FASTA format.<br>
The sequences should be filtered for quality.<br>
Each sequence must be in a separate file.<br>
The name of a file must be the same as the identifier of the sequence in the FASTA header.

An example of 120 sequences is provided:

    cp $DT/phylogeny/data/16S.fa .
    mkdir seq
    $DT/genetics/splitFastaDna 16S.fa seq
    rm 16S.fa

### Create an incremental distance tree directory `inc/`

    $DT/phylogeny/distTree_inc_init.sh inc 10000 "" 0 NAN NAN "" 0

The 2nd parameter, 10000, disables the grid engine for the example 120 sequences.

Copy parameter files and scripts into `inc/`:

    cp $DT/phylogeny/inc/marker/bacteria/dissim_boundary   inc/
    cp $DT/phylogeny/inc/marker/bacteria/genogroup_barrier inc/
    cp $DT/phylogeny/inc/marker/bacteria/hybridness_min    inc/
    cp $DT/phylogeny/inc/marker/bacteria/variance          inc/
    cp $DT/phylogeny/inc/marker/bacteria/*.sh              inc/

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

A list of 100 identifiers should be printed.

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

