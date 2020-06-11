### Dependencies
NCBI BLAST - commands `blastn`, `makeblastdb` should run.

### Getting sequences

Create a directory `seq/` containing prokaryotic 16S rRNA sequences in FASTA format.<br>
Each sequence must be in a separate file.<br>
The name of a file must be the same as the identifier of the sequence in the FASTA header.

An example of 120 sequences is provided:

    cp $DT/phylogeny/inc/marker/bacteria/seq.fa .
    mkdir seq
    $DT/genetics/splitFastaDna seq.fa seq
    rm seq.fa

### Create the incremental distance tree directory `inc/` with empty parameters

    $DT/phylogeny/distTree_inc_init.sh inc 10000 "" 0 NAN NAN "" 0

The 2nd parameter, 10000, disables the grid engine for this test.

### Copy the parameters and scripts into `inc/`

    cp $DT/phylogeny/inc/marker/bacteria/dissim_boundary   inc/
    cp $DT/phylogeny/inc/marker/bacteria/genogroup_barrier inc/
    cp $DT/phylogeny/inc/marker/bacteria/hybridness_min    inc/
    cp $DT/phylogeny/inc/marker/bacteria/variance          inc/
    cp $DT/phylogeny/inc/marker/bacteria/*.sh              inc/

### Test `inc/request2dissim.sh`

    echo "NG_042882.1  NR_029336.2" >  req
    echo "NR_024765.1  NR_029339.1" >> req
    inc/request2dissim.sh req out log

The result should be:

    $ echo $?
    0
    $ cat out
    NG_042882.1	NR_029336.2	1.228220e+01
    NR_024765.1	NR_029339.1	6.421650e+00
    $ ls log
    ls: cannot access 'log': No such file or directory

The file `log` does not exist because `inc/request2dissim.sh` finished successfully.<br>
Otherwise `log` would have contained error messages.

### Build initial tree
Create a list of objects for the initial tree: `start.list`:

    ls seq | sort -R | head -100 | sort > start.list

Save `inc/` just in case:

    cp -r inc inc1

Build the initial tree for 100 sequences:

    $DT/phylogeny/distTree_inc_complete.sh inc start.list

### Test `inc/request_closest.sh`

    inc/request_closest.sh NG_042882.1 

Should print a list of 99 identifiers.

### Create a list of objects to add to the tree incrementally: `new.list`

    trav new.list "touch inc/new/%f"
 
Build the tree incrementally from the initial tree.<br>
Use a computer with large memory.

    distTree_inc.sh inc 1
    # Time: adding ~300 objects/hour




