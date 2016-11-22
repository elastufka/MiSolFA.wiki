### Overview
We estimate the number of counts the MiSolFA detectors can be expected to gather for an average flare (20 Feb 2002). We assume a 30s integration time, 12 detectors, front and rear grids of varying configurations, a 100 um Al attenuator, and a 1mm CdTe detector. Binning is done both linearly and logarithmically (above 1 keV width) for 32 bins between 0 and 250 keV.

### Data
* plotdata.p contains the latest flare counts and grid effective area from grid_eff_area.py. This will be used to create the histograms.

### Code
* bin_flare_counts.py : Bins the energy and calculates the counts per bin before plotting histograms and associated error (as long as error < 10^2 for clarity). It also prints the ratio of nonthermal to thermal counts.

### Usage
    >>> execfile('bin_flare_counts.py')

or

    $ python bin_flare_counts.py

will output plots of the last data stored in plotdata.p in histograms binned both linearly and logarithmically. Thermal and non-thermal counts are overplotted.

### Output

### Versions
* 
