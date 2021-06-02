# Input assemblies

Suppose `genome.list` is a list of Metazoan assembly ids.<br>
Let the files `genome/<assembly id>/<assembly id>.prot` be the protein FASTA files of this list of assemblies.

## Create the library of universal HMMs `hmm-univ.LIB`

Download https://busco-data.ezlab.org/v5/data/lineages/metazoa_odb10.2021-02-24.tar.gz and unpack into the directory `metazoa_odb10/`.<br>

    cat metazoa_odb10/hmms/* > hmms
    $DT/genetics/hmmAddCutoff hmms metazoa_odb10/scores_cutoff GA hmm-univ.LIB
    