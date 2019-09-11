To install the code in a current directory:

    # Create the directory dm/ containing the code
    $ git clone https://github.com/vbrover/dm.git

    $ DT=$PWD/dm

    # Compile
    $ cd $DT
    # Requires g++
    $ ./make.sh
    # All files are in $DT/

    # Run tests (optional; slow due to extra checks)
    $ cd dm
    $ ./dm_test.sh 1
    # Check that exit code = 0
    $ cd ../phylogeny
    $ ./distTree_test.sh go
    # Check that exit code = 0

