# Installation
To compute the taxonomy miscongruence, the NCBI taxonomy must be installed into an SQL Server database:

    $DT/ncbitax/load.sh <Server> <Database> NCBI

Here `$DT` is the installation directory defined in the section Installation.<br>
This command will install the NCBI taxonomy on the server `<Server>`, database `<Database>`, schema `NCBI`.<br>
A user must have DDL permissions in the database, including `create schema`.

# Testing
This SQL command will print the encoded lineage for _Aquabacterium pictum_:

    EXEC NCBI.tax2phen 2315236, 0;


