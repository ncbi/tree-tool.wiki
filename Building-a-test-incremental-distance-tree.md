The below commands will build an incremental distance tree in a current directory.<br>
The variable ``$DT`` defined in the 
[Installation](https://github.com/vbrover/dm/wiki/Installation)
 section will be used.

### Create the incremental distance tree directory `inc/`

    $ $DT/phylogeny/distTree_inc_init.sh inc 10000 "linExp" 0 NAN NAN "" 0

This command will print the list of scripts in the directory `inc/` which are requested to implement.

### Implement the requested scripts
In this test example all scripts are dummy except `request2dissim.sh`.

    $ sed -i 's/exit 1//1' inc/objects_in_tree.sh  # sed -i'' ... on Mac
    $ sed -i 's/exit 1//1' inc/outlier2db.sh       # sed -i'' ... on Mac
    $ sed 's|DT|'$DT'|g' $DT/phylogeny/inc_test/script/request2dissim.sh \
        > inc/request2dissim.sh
    $ sed 's|DT|'$DT'|g' $DT/phylogeny/inc_test/script/request_closest.sh \
        > inc/request_closest.sh

Get the protein hash codes of 120 genomes which are needed for `inc/request2dissim.sh`:

    $ cp $DT/phylogeny/inc_test/hash.tar.gz .
    $ tar -xzf hash.tar.gz 
    $ rm hash.tar.gz

### Build an initial tree
Create a random subset of 100 genomes for the initial tree, `subset.list`, and create a tree for them.

    $ ls hash | sort -R | head -100 | sort > subset.list
    $ $DT/phylogeny/distTree_inc_complete.sh inc subset.list 0

### Create the list of new objects `new.list`

    $ ls hash > all.list
    $ $DT/setMinus all.list subset.list > new.list
    $ rm all.list

### Add new objects to the tree from the list `new.list` incrementally

    $ $DT/trav new.list "touch inc/new/%f"
    $ $DT/phylogeny/distTree_inc.sh inc 1

To add more objects, create a new list `new.list` and repeat the above commands.

### Show the status of the incremental distance tree
This command can be executed to get the status of tree building.<br>
It can be executed while `distTree_inc.sh` is running.

    $ $DT/phylogeny/distTree_inc_status.sh inc 5

### Create the tree in the Newick format

    $ $DT/phylogeny/printDistTree inc/tree -order > tree.nw
  

