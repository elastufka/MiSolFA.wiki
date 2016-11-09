
### Overview

### Data
Energies and mass attenuation coefficients retrieved from NIST: [http://physics.nist.gov/PhysRefData/FFast/html/form.html](http://physics.nist.gov/PhysRefData/FFast/html/form.html) The length attenuation coefficient was used for Au80Sn20, since mass attenuation data could not be provided in this case.

Transmission (probability of survival of a photon) calculated for different thicknesses and elements here: [https://docs.google.com/spreadsheets/d/10zP3_I859V7V5-TaRrLy14ZB9QUGHxzL6B2JENNkAuQ/edit#gid=0](https://docs.google.com/spreadsheets/d/10zP3_I859V7V5-TaRrLy14ZB9QUGHxzL6B2JENNkAuQ/edit#gid=0)

This can be downloaded as a tarfile of .csv's here: [Google Drive - Solar Public](https://drive.google.com/open?id=0B8WYnNHcD_EQamRyV2pZYmVnRTQ)

### Code
* widget_eff_area.py 
Wrapper function that creates an interactive widget for choosing configurations

* grid_eff_area.py
Calculates the effective area of the grid configuration

* transmission.py 
Passes methods for reading data, photon/electron distributions

* flare_XR_dist.py
Calculates the X-ray distribution for the flare of 

### Usage
**IMPORTANT**
This needs some functions from sswidl to run, so make a shell script to launch sswidl from inside Python:

    #!/bin/csh
    source /Users/username/.cshrc
    sswidl

Then you can do:

    erica@glados: python widget_eff_area.py

launches an interactive widget that will plot both the effective area and counts from a medium-sized flare X-ray spectrum vs. energy.

### Output
Plots for selected configurations are stored at: [Google Drive - Solar Public](https://drive.google.com/open?id=0B8WYnNHcD_EQamRyV2pZYmVnRTQ)

### Versions
* 9.11.16 Basic version. Calculations do not yet include the attenuator or the detector response.
