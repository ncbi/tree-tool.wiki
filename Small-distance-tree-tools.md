All distance tree tools are in the directory `$DT/` or its subdirectories, see [Installation](https://github.com/vbrover/dm/wiki/Installation).

### `$DT/phylogeny/makeDistTree`
Optimize an existing distance tree or create a distance tree.

Main parameters:
* `-input_tree` _tree_: tree file which has been produced by the `-output_tree` parameter;
* dissimilarity data:
  * `-data` _data_: data file in Data Master format, see [Data Master format](https://github.com/vbrover/dm/wiki/Data-Master-format), or an incremental distance tree directory ending with `/`;
  * `-dissim_attr` _dissim_attr_: dissimilarity attribute in the _data_ file;
* dissimilarity transformations:
  * `-dissim_coeff` _c_: dissimilarities are multiplied by _c_;
  * `-dissim_power` _p_: dissimilarities are raised to the power of _p_;
* dissimilarity variance:
  * `-variance` { lin | sqr | pow | exp | linExp }:  
  * `-variance_power` _p_: non-negative power for `-variance pow`;
  * `-variance_dissim`: flag indicating that variance function is applied to dissimilarities rather than to tree distances;
  * `-variance_min` _m_: minimum dissimilarity variance to be added to the computed dissimilarity variance;
* deletion of objects:
  * `-delete` _obj_list_: list of objects to delete from the tree;
  * `-keep` _obj_list_: list of objects to keep in the tree and delete all the other objects;
* optimization:
  * `-optimize`: flag indicating that tree must be optimized;
  * `-subgraph_iter_max` _i_: maximum number of iterations of subgraph optimizations;
  * `-skip_len`: flag indicating that arc length optimization should be skipped;
  * `-reinsert`: flag indicating the usage of optimization by reinsertion;
* fitness outliers:
  * `-delete_criterion_outliers` _criterion_outlier_list_: output file to save the list of criterion outliers;
  * `-criterion_outlier_num_max` _n_: maximum length of _criterion_outlier_list_;
  * `-delete_deformation_outliers` _deformation_outlier_list_: output file to save the list of deformation outliers;
  * `-deformation_outlier_num_max` _n_: maximum length of _deformation_outlier_list_;
* hybrid outliers:
  * `-hybridness_min` _hybridness_min_: minimum hybridness of hybrid triangles;
  * `dissim_boundary` _b_: dissimilarity threshold at which two different dissimilarities are merged causing discontinuity.<br> Hybrid triangles are not identified for dissimilarities close to this value;
  * `-delete_hybrids` _hybrid_triangles_: output file with hybrid triangles;
* `-reroot_at` _obj1:obj2_: make the middle of the arc of the least common ancestor of the objects named _obj1_ and _obj2_ the root of the tree;
* `-output_tree` _tree_: create a tree file in internal format;
* `-threads` _n_: use _n_ processor threads.


### `$DT/phylogeny/printDistTree`
Main parameters:
* `-input_tree`: Input tree file
* `-name_match` _name_match_: File with lines: `<name_old> <tab> <name_new>`, to replace leaf names;
* `-decimals` _decimals_: Number of decimals in arc lengths, default = 6;
* `-format` { newick | itree (makeDistTree output) | ASNT (textual ASN.1) } : default = `newick`;
* `-ext_name`: Extended leaf names for `newick`;
* `-order`: Order subtrees by the number of leaves descending,

### `$DT/phylogeny/tree2genogroup`
Find genogroups in a tere given a distance threshold.<br>
Main parameters:
* _input_tree_: Input tree file;
* _genogroup_dist_: Max. distance between objects of the same genogroup;
* `-genogroup_table` _table_: Output file with lines: `<object> <genogroup leader>`;
* `-genogroups` _genogroups_: Output file with the names of the interior nodes which are genogroup roots;
* `-genogroup_under_genogroup` _table_: Output file with lines: `<node1 LCA name> <node2 LCA name>`, where nodes belong to different genogroups, but node1 is a child of node2.

### `$DT/phylogeny/newick2tree`
Convert a newick tree to the `makeDistTree` tree format.<br>
Parameter: Input newick tree.

### `$DT/phylogeny/tree2obj.sh`
Print the list of objects of a distance tree.<br>
Parameter: Input distance tree made by `makeDistTree`.

### `$DT/phylogeny/hybrid2list.sh`
Extract the list of hybrid objects from the file _hybrid_triangles_ made by `makeDistTree` and print it.<br>
Parameter: file _hybrid_triangles_.

### `$DT/dm/dm2subset`
Print a subset of a .dm-file.
Parameters:
* _file_: Input .dm-file;
* _objNameFName_: Input file with object names defining the subset;
* `-exclude`: Exclude the list of objects _objNameFName_, otherwise include.
