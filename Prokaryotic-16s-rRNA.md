**Dependencies:** NCBI BLAST.

Create a directory `seq/` containing prokaryotic 16S rRNA sequences in FASTA format.<br>
Each sequence must be in a separate file.<br>
The name of a file must be the same as the identifier of the sequence in the FASTA header.

An example of 120 sequences is provided:

    cp $DT/phylogeny/inc/marker/bacteria/seq.fa .
    mkdir seq
    $DT/genetics/splitFastaDna seq.fa seq
    rm seq.fa

Create the incremental distance tree directory `inc/` with empty parameters:

    $DT/phylogeny/distTree_inc_init.sh inc 1000 "" 0 NAN NAN "" 0

Copy the parameters and scripts:

    cp $DT/phylogeny/inc/marker/bacteria/dissim_boundary   inc/
    cp $DT/phylogeny/inc/marker/bacteria/genogroup_barrier inc/
    cp $DT/phylogeny/inc/marker/bacteria/grid_min          inc/
    cp $DT/phylogeny/inc/marker/bacteria/hybridness_min    inc/
    cp $DT/phylogeny/inc/marker/bacteria/variance          inc/
    cp $DT/phylogeny/inc/marker/bacteria/*.sh              inc/

Test `inc/request2dissim.sh`

Create a list of objects for the initial tree: `start.list`

    distTree_inc_complete.sh inc start.list 1
    # Time: 8 min. for 1000 objects

Test `inc/request_closest.sh`

Create a list of objects to add to the tree incrementally: `new.list`

    trav new.list "touch inc/new/%f"
 
Build the tree incrementally from the initial tree.<br>
Use a computer with large memory.

    distTree_inc.sh inc 1
    # Time: adding ~300 objects/hour




