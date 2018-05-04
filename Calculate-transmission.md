Exercise in calculating the transmission of grids of different materials and varying thicknesses.

### Overview

Assume a uniform material slab of given thickness. The probability that an incoming photon survives its traverse through the material is:

P(d) = exp(-d/lambda) = exp(-rho * a * d)

with thickness d, wavelength lambda, density rho, and mass attenuation coefficient a.

Given a grid composed of a substrate and slats of specified areas, the transmission probability is given by:

A_substrate * P_substrate + A_slat * P_slat

For a grid with a duty cycle of 0.5, expect 50% transmission at energies where the substrate is transparent and the slats are opaque. 

### Data
Energies and mass attenuation coefficients retrieved from NIST: [http://physics.nist.gov/PhysRefData/FFast/html/form.html ](http://physics.nist.gov/PhysRefData/FFast/html/form.html )
The length attenuation coefficient was used for Au80Sn20, since mass attenuation data could not be provided in this case.

Transmission (probability of survival of a photon) calculated for different thicknesses and elements here: [https://docs.google.com/spreadsheets/d/10zP3_I859V7V5-TaRrLy14ZB9QUGHxzL6B2JENNkAuQ/edit#gid=0](https://docs.google.com/spreadsheets/d/10zP3_I859V7V5-TaRrLy14ZB9QUGHxzL6B2JENNkAuQ/edit#gid=0) 

This can be downloaded as a tarfile of .csv's here: [Google Drive - Solar Public](https://drive.google.com/open?id=0B8WYnNHcD_EQamRyV2pZYmVnRTQ)

### Code
transmission.py

imager.py

plot4diego.py

gridwinder_plots.py

### Usage
     erica@glados:~/Path_to_the_data/$ python transmission.py

Example output here: [Google Drive - Solar Public](https://drive.google.com/open?id=0B8WYnNHcD_EQamRyV2pZYmVnRTQ)
### Versions
* 13.10.16 - basic version. Default options are to generate pdf's of plots for all thicknesses and selected elements.
* 07.02.17 - object version. Imager object calculates at any thickness (not just those given in the csv) and contains the plot methods
* 23.11.17 - make the plot for Diego of the uWorks, 'minimal' and 'optimal' configurations
* 04.05.18 - make the gridwinder plot
