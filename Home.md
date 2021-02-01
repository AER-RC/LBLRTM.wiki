| | |
| :---: | :---: |
| ![(a) IASI spectrum in equivalent brightness temperature for JAIVEx campaign (b) spectral variability and noise for the four IASI pixels being averaged (c) observed - LBLRTM_v11.6 using the radiosonde as input into the calculation (d) observed - LBLRTM_v11.6 using the retrieved atmospheric profile, and (e) the inital guess (a priori) and retrieved surface emissivity (plot from [Shephard et al., 2009])](http://rtweb.aer.com/sgp_full_range_resid.jpg "(a) IASI spectrum in equivalent brightness temperature for JAIVEx campaign (b) spectral variability and noise for the four IASI pixels being averaged (c) observed - LBLRTM_v11.6 using the radiosonde as input into the calculation (d) observed - LBLRTM_v11.6 using the retrieved atmospheric profile, and (e) the inital guess (a priori) and retrieved surface emissivity (plot from [Shephard et al., 2009])") | ![Clough, S.A., and M.J. Iacono, Line-by-line calculations of atmospheric fluxes and cooling rates II:  Application to carbon dioxide, ozone, methane, nitrous oxide, and the halocarbons. J. Geophys. Res., 100, 16,519-16,535, 1995.](http://rtweb.aer.com/rc_kcp.gif) |

LBLRTM (Line-By-Line Radiative Transfer Model) is an accurate line-by-line model that is efficient and highly flexible. LBLRTM attributes provide spectral radiance calculations with accuracies consistent with the measurements against which they are validated and with computational times that greatly facilitate the application of the line-by-line approach to current radiative transfer applications.  LBLRTM's heritage is in FASCODE [Clough *et al.*, 1981, 1992].

LBLRTM inputs are obtained by running the [LNFL](https://github.com/AER-RC/LNFL) program with a [line file database](https://zenodo.org/record/4019086) for the spectral lines and cross sections for the heavy molecules.  LBLRTM solar inputs are obtained by running the [solar source function](https://github.com/AER-RC/solar-source-function/wiki) program.

## Important LBLRTM Attributes

* The Voigt line shape, computed with an algorithm based on a linear combination of approximating functions, is calculated at all atmospheric levels and provides the foundation for the LBLRTM line shape
* Modifications to the Voigt are implemented as needed (e.g. line coupling, continuum) based on analyses of laboratory and atmospheric spectra
* Extensively validated against atmospheric radiance spectra from the ultra-violet to the sub-millimeter
* The self- and foreign-broadened water vapor continuum model, MT_CKD, as well as continua for carbon dioxide; among the other continua included in MT_CKD are the collision induced bands of oxygen at 1600 cm<sup>-1</sup> and nitrogen at 2350 cm<sup>-1</sup>
* HITRAN line database parameters are used including the pressure shift coefficient, the halfwidth temperature dependence and the coefficient for the self-broadening of water vapor
* A Total Internal Partition Function (TIPS) program is used for the temperature dependence of the line intensities
* CO<sub>2</sub> line coupling is treated as first order with the coefficients for carbon dioxide generated from the code of Niro _et al._ (2005) and Lamouroux _et al._ (2010); CH<sub>4</sub> line parameters include line coupling parameters for the _v<sub>3</sub>_ (3000 cm<sup>-1</sup>) and _v<sub>4</sub>_ (1300 cm<sup>-1</sup>) bands of the main isotopologue
* Temperature dependent cross section data such as those available with the HITRAN database may be used to treat the absorption due to heavy molecules, e.g. the halocarbons
* aA algorithm is implemented for the treatment of the variation of the Planck function within a vertically inhomogeneous layer as discussed in Clough _et al._ (1992)
* Algorithmic accuracy of LBLRTM is approximately 0.5% and the errors associated with the computational procedures are of the order of five times less than those associated with the line parameters so that the limiting error is that attributable to the line parameters and the line shape
* Computational efficiency mitigates the computational burden of the line-by-line flux and cooling rate calculation [Clough _et al._, 1992], for example linear algebraic operations are used extensively in the computationally intensive parts of LBLRTM so that vectorization is particularly effective with a typical vectorized acceleration of 20
* FFT instrument function with a choice of 9 apodization functions
* Includes a realistic spectral sea surface emissivity model in the infrared [Masuda, _et. al._, 1988, Wu and Smith, 1997]
* Input atmospheric profiles in either altitude or pressure coordinates
* Interfaces with other radiative transfer models (like [https://github.com/AER-RC/RRTM_LW/wiki](RRTM)), and as the forward model for inversion algorithms (e.g. [Tropospheric Emission Spectrometer (TES)](http://tes.jpl.nasa.gov/) and [Infrared Atmospheric Sounding Interferometer (IASI)](http://smsc.cnes.fr/IASI/))
