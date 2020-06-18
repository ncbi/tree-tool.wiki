### Get sequence files

Create a directory `seq/` containing prokaryotic 16S rRNA sequences in FASTA format.<br>
The sequences should be filtered for quality.<br>
Each sequence must be in a separate file.<br>
The name of a file must be the same as the identifier of the sequence in a FASTA header.

An example of 120 sequences is provided:

    cp $DT/phylogeny/data/16S.fa .
    mkdir seq
    $DT/genetics/splitFastaDna 16S.fa seq
    rm 16S.fa

### Put sequences into the table `Locus`

    ls seq > seq.list
    $DT/database/bulk.sh <SERVER> <BULK_LOCAL> '<BULK_REMOTE>' seq.list <SCHEMA>..ListC

Run SQL command:

    insert into Locus (id, taxroot, gene)
      select id, 2, '16S'
        from ListC;

### Create an incremental distance tree directory `inc/`

    $DT/phylogeny/distTree_inc_init_stnd.sh inc $DT/phylogeny/inc/rRNA/bacteria \
       <SERVER> <DATABASE> <BULK_LOCAL> '<BULK_REMOTE>'

If the Univa Grid Engine is not available then the 120 example sequences can be processed by disabling the grid engine by this command:

    echo "10000" > inc/grid_min

### Build an initial tree
Create a list of objects `start.list` for the initial tree:

    ls seq | sort -R | head -100 | sort > start.list

Build an initial tree for 100 sequences:

    $DT/phylogeny/distTree_inc_complete.sh inc start.list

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



