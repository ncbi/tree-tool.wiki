# Get the input assemblies

Suppose `genome.list` is a list of Metazoan assembly ids.<br>
Let the files `genome/<asm>/<asm>.prot` be the protein FASTA files for each assembly `<asm>` in this list of assemblies.

# Create the library of universal HMMs `hmm-univ.LIB`

Download https://busco-data.ezlab.org/v5/data/lineages/metazoa_odb10.2021-02-24.tar.gz and unpack into the directory `metazoa_odb10/`.<br>

    cat metazoa_odb10/hmms/* > hmms
    $DT/genetics/hmmAddCutoff hmms metazoa_odb10/scores_cutoff GA hmm-univ.LIB
    rm hmms

# Find universal proteins in assemblies
    
    mkdir log
    $DT/trav genome "touch log/%f" -threads 10

For each assembly `<asm>` run

    $DT/genetics/prots2hmm_univ.sh genome/<asm>/<asm> hmm-univ.LIB 1 log/<asm>

which will create files

    genome/<asm>/<asm>.univ
    genome/<asm>/<asm>.prot-univ

Then

    rmdir log
