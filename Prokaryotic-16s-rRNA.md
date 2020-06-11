Create a directory `seq/` containing prokaryotic 16S rRNA sequences in FASTA format.<br>
Each sequence must be in a separate file.<br>
The name of the file must be the same as the identifier of the sequence in the FASTA header.

Create the incremental distance tree directory `inc/` with empty parameters:

    distTree_inc_init.sh inc 0 "" 0 NAN NAN "" 0

Copy the parameters and scripts:

    cp $DT/phylogeny/inc/marker/bacteria/dissim_boundary   inc/
    cp $DT/phylogeny/inc/marker/bacteria/genogroup_barrier inc/
    cp $DT/phylogeny/inc/marker/bacteria/grid_min          inc/
    cp $DT/phylogeny/inc/marker/bacteria/hybridness_min    inc/
    cp $DT/phylogeny/inc/marker/bacteria/variance          inc/
    cp $DT/phylogeny/inc/marker/bacteria/*.sh              inc/





