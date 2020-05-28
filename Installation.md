Dependencies:
* UNIX
* ``bash``
* ``make``
* ``g++`` of 2014 standard or higher
* UNIX tools: ``sed``, ``awk``, ``bc``, ``sort``, ``date``, ``gzip``, ``top``, ``cut``, ``grep``
* UGE for parallelization in incremental tree building

To install the code in a current directory:

    # Create the directory dm/ containing the code
    $ git clone https://github.com/vbrover/dm.git

    $ DT=$PWD/dm

    # Compile
    $ cd $DT
    $ ./make.sh
    # All files are in $DT/

    # Run tests (optional; slow due to extra checks)
    $ cd dm
    # Time: ~1 min.
    $ ./dm_test.sh 1
    # Check that the last printed line is "SUCCESS!"
    $ cd ../phylogeny
    3 Time: ~30 min. on a 1200 MHz computer
    $ ./distTree_test.sh go
    # Check that the last printed line is "SUCCESS!"

