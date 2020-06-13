All incremental distance tree scripts start with `distTree_inc`.<br>
The first parameter of these scripts is an incremental distance tree directory.<br>
These tools use [distance tree](https://github.com/vbrover/dm/wiki/Distance-tree) tools.

### `$DT/phylogeny/distTree_inc_init.sh`
Create an incremental distance tree directory with constant parameter files and empty scripts.

### `$DT/phylogeny/distTree_inc_complete.sh`
For an incremental distance tree directory and a list of objects 
compute a complete pairwise dissimilarity matrix, store it in a Data Master file `data.dm` 
and build a distance tree.

### `$DT/phylogeny/calibrateDissims.sh`
Test specific variance or dissimilarity parameters on a pairwise dissimilarity matrix stored in a Data Master file, 
e.g., `data.dm` produced by `$DT/phylogeny/distTree_inc_complete.sh`.

### `$DT/phylogeny/distTree_inc.sh`
Incremental distance tree building.<br>

### `$DT/phylogeny/distTree_inc_delete.sh`
Delete a list of objects from the tree in an incremental distance tree directory.

### `$DT/phylogeny/distTree_inc_optimize.sh`
Test specific variance or dissimilarity parameters on an existing incremental distance tree directory without changing it.

### `$DT/phylogeny/distTree_inc_status.sh`
Print the status of an incremental distance tree directory: version, the number of objects in the tree, etc.

