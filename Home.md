#Contents
* Calculate transmission

## Calculate transmission
Exercise in calculating the transmission of grids of different materials and varying thicknesses.

### Overview

Assume a uniform material slab of given thickness. The probability that an incoming photon survives its traverse through the material is:

P(d) = exp(-d/lambda) = exp(-rho*a*d)

with thickness d, wavelength lambda, density rho, and mass attenuation coefficient a.

The Planck distribution was used to calculate the solar radiation for the given energy range (assuming the Sun is a blackbody of temperature T=5700K).

![](https://lh3.googleusercontent.com/-skJ7_yrP4H8/WAC-NEq9JLI/AAAAAAAA-tM/UAVEb-HZzmUgdZGEnrhx-rRFDu0hUoS0QCL0B/h1982/724272857972446952%253Faccount_id%253D1)

Dividing this intensity by the photon energy gives the number of incoming photons (per second per m^2 per energy). A plot of the distribution is included in the output. 

### Data
Energies and mass attenuation coefficients retrieved from NIST: [http://physics.nist.gov/PhysRefData/FFast/html/form.html ](http://physics.nist.gov/PhysRefData/FFast/html/form.html )
The length attenuation coefficient was used for Au80Sn20, since mass attenuation data could not be provided in this case.

Transmission (probability of survival of a photon) calculated for different thicknesses and elements here: [https://docs.google.com/spreadsheets/d/10zP3_I859V7V5-TaRrLy14ZB9QUGHxzL6B2JENNkAuQ/edit#gid=0](https://docs.google.com/spreadsheets/d/10zP3_I859V7V5-TaRrLy14ZB9QUGHxzL6B2JENNkAuQ/edit#gid=0) 

This can be downloaded as a tarfile of .csv's here: [Google Drive - Solar Public](https://lh3.googleusercontent.com/-skJ7_yrP4H8/WAC-NEq9JLI/AAAAAAAA-tM/UAVEb-HZzmUgdZGEnrhx-rRFDu0hUoS0QCL0B/h1982/724272857972446952%253Faccount_id%253D1)

### Code
transmission.py

### Usage
     erica@glados:~/Path_to_the_data/$ python transmission.py

### Output
Two .pdf files, compare_elements.pdf and compare_thickness.pdf

Example output here: [Google Drive - Solar Public](https://lh3.googleusercontent.com/-skJ7_yrP4H8/WAC-NEq9JLI/AAAAAAAA-tM/UAVEb-HZzmUgdZGEnrhx-rRFDu0hUoS0QCL0B/h1982/724272857972446952%253Faccount_id%253D1)

### Versions
* 13.10.16 - basic version. Default options are to generate pdf's of plots for all thicknesses and selected elements.
