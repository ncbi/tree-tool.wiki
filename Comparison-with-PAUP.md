PAUP* version used: `Portable version 4.0b10 for Unix`

### Prepare data for PAUP*
    $DT/phylogeny/attr2_2paup $DT/phylogeny/data/Saccharomyces cons map > Saccharomyces.nex

### Run PAUP*
    $ paup Saccharomyces.nex
    paup> Set criterion=distance;
    paup> dset objective=lsfit power=2;
    paup> hsearch
    ...
        Elapsed   Taxa      Rearr.   -- Number of trees --      Best
           time  added      tried    saved    left-to-swap   tree(s)
      --------------------------------------------------------------
        0:01:00      -         247       1          1      3148.9391
        ...
        1:00:07      -       14984       1          1      1334.1309
        ^C

### Run `makeDistTree`
    $DT/phylogeny/makeDistTree -data $DT/phylogeny/data/Saccharomyces -variance sqr -variance_dissim -optimize

Takes 2 min.<br>
Abs. criterion = 6.4861e+02.
