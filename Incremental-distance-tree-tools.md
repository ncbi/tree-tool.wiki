All incremental distance tree scripts start with `distTree_inc`.<br>
The first parameter of these scripts is an incremental distance tree directory.<br>
These tools use general distance tree tools.

For parallel computing the UGE 8.5.5 grid engine is used invoked by the `QSUB_5` shell variable defined in `$DT/bash_common.sh`.
The scripts have been used with UGE version 8.5.5.
However, the [test](https://github.com/vbrover/dm/wiki/Building-a-test-incremental-distance-tree) does not use UGE.

### `$DT/phylogeny/distTree_inc_init.sh`
Create an incremental distance tree directory with constant parameter files and empty scripts.

### `$DT/phylogeny/distTree_inc_complete.sh`
For an incremental distance tree directory and a list of objects 
compute a complete pairwise dissimilarity matrix, store it in a Data Master file `data.dm` 
and build a distance tree by the algorithm of Section~\ref{sec:init}.

### `$DT/phylogeny/calibrateDissims.sh`
Test specific variance or dissimilarity parameters on a pairwise dissimilarity matrix stored in a Data Master file, 
e.g., `data.dm` produced by `$DT/phylogeny/distTree_inc_complete.sh`.

### `$DT/phylogeny/distTree_inc.sh`
Incremental distance tree building, Section~\ref{sec:inc}.<br>
The second parameter:
* 0: skip adding new objects and do only the final optimization, i.e. only step~\ref{alg:finalOpt};
* 1: leave at most $0.015 \ |S|$ objects unprocessed;
* 2: process $\mathfrak S$ completely using the stopping condition  $\mathfrak S \ne \emptyset$ instead of  
$|\mathfrak S| \ge 0.015 \ |S|$ in step~\ref{alg:iter}.

### `$DT/phylogeny/distTree_inc_delete.sh`
Delete a list of objects from the tree in an incremental distance tree directory.

### `$DT/phylogeny/distTree_inc_optimize.sh`
Test specific variance or dissimilarity parameters on an existing incremental distance tree directory without changing it.

### `$DT/phylogeny/distTree_inc_status.sh`
Print the status of an incremental distance tree directory: version, the number of objects in the tree, etc.

