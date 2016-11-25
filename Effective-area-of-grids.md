
### Overview
The effective area of the grid is determined by transmission properties of the grid itself (substrate and slits) combined with the detector response and any attenuation of the incoming light.

This routine performs the calculation for 1 cm^2 of area. The substrate is assumed to contribute 100% of its total area, while the slits contribute 50% of their total area, since approximately 50% of the incoming light passes through the slits (this fraction can of course be adjusted in the code).

The effective area is calculated as the difference between transmission through the substrate and transmission through the slits, each multiplied by the fraction they are contributing to the total area:

    A_eff =  substrate_area*substrate_transmission - slit_area*slit_transmission

A choice of either a 100 um aluminum or 300 um beryllium attenuator in front of the grid is included. The transmission through this front piece is multiplied by the transmission of the grid+substrate to give the total response. Because there are both a front and rear grid (set of slits etched/deposited onto a substrate) this is multiplied by a factor of 1/2 (should it be squared actually?).

The CdTe detector response is modeled in a similar fashion to the other materials. We remember however that the effectiveness of the detector is based on the number of photons it stops as opposed to the number that get through. Therefore, we take 1-T_CdTe as the detector's response function. 

An additional routine shows the expected number of counts for a typical flare. It uses a X-ray photon spectrum fit with a Maxwell-Boltzmann distribution and power law to the data of the 2002 Feb 20 C7.7-class flare.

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
Calculates the X-ray distribution for the flare of 2002 Feb 20

### Usage
**IMPORTANT**
The data location is hard-coded ... will fix that eventually.

This needs some functions from sswidl to run, so make a shell script to launch sswidl from inside Python:

    #!/bin/csh
    source /Users/username/.cshrc
    sswidl

Then you can do:

    erica@glados: python widget_eff_area.py

launches an interactive widget that will plot both the effective area and number of photons from a medium-sized flare X-ray spectrum vs. energy.

### Output
Plots for selected configurations are stored at: [Google Drive - Solar Public/grids](https://drive.google.com/open?id=0B8WYnNHcD_EQZkZOckZucVVoRm8)

### Versions
* 9.11.16 Basic version. Calculations do not yet include the attenuator or the detector response.
* 14.11.16 Two options of attenuator - 100 um Al or 300 um Be - added. Basic detector response included for 1mm CdTe
* 22.11.16 Response of both a front and rear grids added i.e. factor of 1/2. Plot data for flare counts now saved in a pickle file plotdata.p for access by other programs.
