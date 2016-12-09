### Overview
First, we check the algorithm described in _Bar-ziv 1985_ equation 8. This describes an infinite Ronchi grid illuminated by an infinite light source. An integer value of R* should give a square wave. Next, we check theoretical the Moire image resulting from two infinite grids in the course-grain approach (equation 12). Integer values of R* should produce triangular waves.

Some care should be taken when reading the text. Section 3A states that "the same transmission pattern of the grid is obtained for all R_m(delta)". This is true for constant $m$, the number of the Fourier plane, when using equations 32-34 to calculate R_m. Changing the integer value of _m_ itself will result in a sign change in equation 12 due to the cosine function. Also, in figure 4B, the Moire image contrast is plotted for the absolute value of the function described in equation 35, though the author fails to clarify that.

To study the effect of the separation of the grids on MiSolFA imaging capabilities, we apply this second algorithm directly to the imager parameters. We wish to see the energy-dependent effects of diffraction for each possible grid pitch and separation between the front and rear assemblies. The method plot_energy_intensity() produces these plots.

We see that intensity increases with the pitch of the grid. Comparing the plots where the pitch is 0.03 mm, we see that the separation between the grids makes very little difference for the range in question. One might be tempted to call the plot with R=154.7 mm less noisy, but the scarcity of data points at high energies makes this plot misleading. (note: I should make the energy vector uniform instead of the wavelength vector perhaps). 

Generally, diffraction effects are significant under 5 keV. For the finest pitch grids, these effects continue to mar the performance up to 15 keV. These grids also suffer in a x% reduction in transmission compared to their larger counterparts.

### Data
The grid parameters are listed in the spreadsheet in the MiSolFA Google drive. 

### Code
diffraction_test.py

### Usage
    >>>execfile('diffraction_test.py')
    >>>plot_energy_intensity()
or plotting function of your choice.

### Output

### Versions
* 9.12.16 basic version