# General examples

### Create a tree using the Data Master file `$DT/phylogeny/data/Saccharomyces.dm`:

    $DT/phylogeny/makeDistTree  -threads 3  -data $DT/phylogeny/data/Saccharomyces \
       -variance linExp  -optimize  -subgraph_iter_max 2 \
       -hybridness_min 1.2  -delete_hybrids Saccharomyces.hybrid  -dissim_boundary 0.675 \
       -output_tree Saccharomyces.tree

### Optimize of an existing tree using a subset of dissimilarities with a change of dissimilarity variance:

    $DT/phylogeny/tree2obj.sh Saccharomyces.tree > Saccharomyces.list
    $DT/dm/dm2subset $DT/phylogeny/data/Saccharomyces Saccharomyces.list > subset.dm
    $DT/phylogeny/makeDistTree  -threads 3  -input_tree Saccharomyces.tree -data subset 
      -variance pow  -variance_power 3  -optimize  -subgraph_iter_max 2 

### Convert a tree from an internal format to Newick adding normalized object criterion to each leaf:

    $DT/phylogeny/printDistTree  -data data/Enterobacteriaceae  -dissim_attr Conservation \
      -variance linExp  Enterobacteriaceae.tree  \
      -order  -decimals 4  -ext_name > Enterobacteriaceae.nw

### Convert a tree from an internal format to Newick without adding normalized object criterion to each leaf:

    $DT/phylogeny/printDistTree  Enterobacteriaceae.tree  -order  -decimals 4 \
       > Enterobacteriaceae.nw

### Remove all objects from a tree `in.tree` which are not in the list `list`:

    $DT/phylogeny/makeDistTree  -input_tree in.tree  -keep list  -output_tree out.tree

# Protein sequences

Example: protein FASTA file of 1041 class A beta-lactamase alleles:

    cp $DT/phylogeny/data/bla-A.fa.gz .
    gunzip bla-A.fa.gz

Compute complete matrix of pairwise dissimilarities and store them in a Data master format file `bla-A.dm`:

    $DT/dissim/fasta2dissim  -aa  -global  -blosum62  -power 0.5  -dataset bla-A  bla-A.fa
    # Time: 10 min.

Make a tree:

    $DT/phylogeny/makeDistTree  -data bla-A  -dissim_attr "cons"  \
      -variance pow  -variance_power 2  -optimize  -output_tree bla-A.tree
    # Time: 8 min.

Use the same dissimilarities  to compute multi-dimensional sclaling:

    $DT/dm/mds  bla-A  -attr "cons"  -attrType 1  -maxClusters 6  > bla-A.mds