Dependencies:
* UNIX
* `bash`
* `make`
* `g++` of 2014 standard
* UNIX tools: `sed`, `awk`, `bc`, `sort`, `date`, `gzip`, `cut`, `grep`, `dirname`, `unix2dos`
* UGE ver. 8.6.7 - Univa Grid Engine for parallelization of `request_closest.sh` and `request2dissim.sh` 
* NCBI BLAST ver. 2.6.0+ - for `request_closest.sh` for sequences
* SQL Server ver. 17.9.1 - for `request_closest.sh` for genomes and for taxonomy miscongruence
  * Database on a server
  * `sqsh-ms` on client
* Prodigal ver. 2.6.3 - to prepare data for `request2dissim.sh` for prokaryotic genomes
* GeneMark-ES ver. 4.39 - to prepare data for `request2dissim.sh` for eukaryotic genomes
* HMMER ver. 3.1b2 - to prepare data for `request2dissim.sh` for genomes
* BUSCO ver. 10 - HMM library to prepare data for `request2dissim.sh` for genomes
* Pfam - HMM library to prepare data for `request_closest.sh` for genomes

