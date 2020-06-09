These below commands will build an incremental distance tree in a current directory.<br>
The variable ``$DT`` defined in the 
[Installation](https://github.com/vbrover/dm/wiki/Installation)
 section will be used.

    # Create the incremental distance tree directory inc/
    $ $DT/phylogeny/distTree_inc_init.sh inc 10000 "linExp" 0 NAN NAN "" 0

    # "Implement" the requested scripts; all scripts are dummy except request2dissim.sh
    $ sed -i 's/exit 1//1' inc/objects_in_tree.sh  # sed -i'' ... on Mac
    $ sed -i 's/exit 1//1' inc/outlier2db.sh       # sed -i'' ... on Mac
    $ sed 's|DT|'$DT'|g' $DT/phylogeny/inc_test/script/request2dissim.sh \
        > inc/request2dissim.sh
    $ sed 's|DT|'$DT'|g' $DT/phylogeny/inc_test/script/request_closest.sh \
        > inc/request_closest.sh

    # Get the protein hash codes of 120 genomes which are needed to compute dissimilarities
    $ cp $DT/phylogeny/inc_test/hash.tar.gz .
    $ tar -xzf hash.tar.gz 
    $ rm hash.tar.gz

    # Create a random subset of 100 genomes for the initial tree
    $ ls hash | sort -R | head -100 | sort > subset

    # Initial tree of 100 objects
    $ $DT/phylogeny/distTree_inc_complete.sh inc subset 0
    $ rm data.dm

    $ ls hash > all
    $ $DT/setMinus all subset > new
    $ rm all

    ##### Add new objects to the tree #####
    $ $DT/trav new "touch inc/new/%f"

    # Add the objects in inc/new/ to the tree incrementally
    $ $DT/phylogeny/distTree_inc.sh inc 1
    $ rm leaf_errors.*

    # Show the status of the incremental distance tree
    $ $DT/phylogeny/distTree_inc_status.sh inc 5

    # Create the tree in the Newick format
    $ $DT/phylogeny/printDistTree inc/tree -order > tree.nw
  
    # To add more objects, create the list "new" and go to "Add new objects to the tree" above

