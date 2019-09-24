PAUP* version used: `Portable version 4.0b10 for Unix`

### Prepare data for PAUP*
    $DT/phylogeny/attr2_2paup $DT/phylogeny/data/Saccharomyces cons map > Saccharomyces.nex

### Run PAUP*
    $ paup Saccharomyces.nex
    paup> Set criterion=distance;
    paup> dset objective=lsfit power=2;
    paup> hsearch

### Run `makeDistTree`
    $DT/phylogeny/makeDistTree -data $DT/phylogeny/data//Saccharomyces -variance sqr -optimize

Takes 2 min.<br>
Abs. criterion = 5.5770e+02.
