We are very excited to share this release of ISOFIT with the community\!

The routines and utilities in this codebase fit surface, atmosphere and
instrument models to imaging spectrometer data using an Optimal
Estimation (OE) approach. This method can be used to perform atmospheric
correction given a measured calibrated radiance file, either as a single
spectra text file or as an imaging spectrometer data cube.

The project is undergoing rapid development, and we are providing an
early release with the understanding that there will be many changes and
improvements in the near future.

## Version History

**1.4.0** (2020-01-07)

* Closes PR #55:
  * Predicts high-resolution reflectance uncertainty based on the RSS of per-spectrum instrument noise and radiometric calibration uncertainty
* Closes PR #49:
  * Adds global jit_enabled flag (defaults to False) to conditionally enable jit compilation.
  * Adds global warnings_enabled flag
  * Corrects the ISOFIT cli command so that it imports isofit.core.isofit and runs within a try-except, rather than defining it separately
* Tweaks to example code to remove calls to "run()".

**1.3.0** (2019-11-20)

* Closes PR #53, addresses issues #48 and #50

NOTE: This release is not backwards compatible - imports have shifted with the code restructure. Please see examples.

**1.2.1** (2019-11-04)

* Includes the following updates from PR [#46](https://github.com/isofit/isofit/pull/46):
  * Adds carbon & sulfate signature aerosol model.
  * Modifies MODTRAN-relevant observer azimuth params.
  * Enables different mixture choices per source
  * Minor fixes

**1.2.0** (2019-10-25)

* Includes the following updates from PR [#43](https://github.com/isofit/isofit/pull/43): 
  * House cleaning of the import order so that local files are imported after
  * Internalizing of package utilities into utils.py file/submodule.
  * Merging of all tests to internal test submodule. All tests must pass for CI to pass.
  * Addition of Isofit and Sunposition classes for non-CLI use, useful for example in creating cross-platform example scripts; the former has a run() method for separating out initialization. The nice thing is that these objects store the model inputs and outputs for subsequent analysis.
  * Addition of cross-platform Python example scripts
  * Removal of unused imports - more likely remain
  * Removal of the utils and tests folder in the base directory
* Adds scikit-image requirement
* Updates docs with new install and release steps
* Removes autodeploy to Pypi from .travis.yml

**1.1.6** (2019-10-18)

 - Addition of distributable archive and updates to conda recipe source field

**1.1.5** (2019-10-18)

 - Fixes import issues in the CLI scripts by moving programs to the bin directory. Utilities are still available separately in their respective directory for infrequent use. ([#43](https://github.com/isofit/isofit/pull/43))

**1.1.4** (2019-10-14)

 - Fix module import issues that require modifying PYTHONPATH ([#40](https://github.com/isofit/isofit/pull/40))

**1.1.3** (2019-10-09)

 - Update to sequential inversion method (used for initial guesses, etc.) ([#38](https://github.com/isofit/isofit/pull/38))

**1.1.2** (2019-10-08)

 - Fast segmentation + empirical line analysis for full images ([#37](https://github.com/isofit/isofit/pull/37))

**1.1.1** (2019-09-25)

 - New utilities, inclusion of MODTRAN LUT cache for examples, JIT bugfix ([#35](https://github.com/isofit/isofit/pull/35))

**1.1.0** (2019-09-10)

 - New 6SV radiative transfer option ([#34](https://github.com/isofit/isofit/pull/34))
 - Add __init__.py to tests directory such that tests can be run by appv…

**1.0.6** (2019-07-10)

 - Stability improvements for multicomponent surface model ([#30](https://github.com/isofit/isofit/pull/30))

**1.0.5** (2019-07-10)

 - Heuristic water vapor first guess fix ([#31](https://github.com/isofit/isofit/pull/31))

**1.0.4** (2019-05-06)

- Updated aerosol model asymmetry factors
- Bug fixes for use on binary cubes
- Other minor bug fixes and formatting updates

**1.0.3** (2019-03-04)

- Minor bug fixes
- Restoration of MCMC capability
- New syntax to satisfy test_pep8
- 6S extensibility

**1.0.2** (2019-02-16)

- Bug fix in radiometry correction file error check


**1.0.1** (2019-02-01)

- Better file input/output and "transup" fixes

**1.0.0** (2019-01-07)

- Support for instrument parameters in the state vector. This enables:
  - using the inversion for instrument parameter calibration (both radiometric and spectral)
  - forward simulation of different instrument (mis-) calibrations.
  - a more unified and consistent treatment of the three model components
- Allowing wavelength grids to differ for surface, instrument, and radiative transfer components. This permits e.g., radiative transfer modeling at very high spectral resolution. It removes an arbitrary configuration dependence between the model components that are in principle distinct.
- Improvements in the readability and generality of the Input and Output routines, via a major refactoring that partitions both activities into the new IO object.
- Support for forward simulation of full image cubes
- Permit configuration updates to be fed in via input files. This enables fun things like spatially-dependent priors in image cubes.

**0.5.2** (2018-12-05)

- Updates for Caltech ESE156 class
- Removed unused PARM1 from geometry object and LUT overrides
- Reverted parameter deletion as a quick bugfix

**0.5.1** (2018-10-08)

- New parameterization of aerosol model w/ asymmetry

**0.5.0** (2018-09-26)

- Cressie 2018 alternative definition of S_hat
- New aerosol parameterization
- Permit synthetic mixtures of 2 library spectra
- Minor enhancements ported in from NN branch
- Aerosol model modifications and 5-D LUTs
- Updates to relative azimuth fields, LUT dimensions
- Bugfix in mixture generation arithmetic
- Moving sphinx documentation to web wiki

**0.4.2** (2018-09-14)

- Includes a fix for the Travis build to skip deployments on cron jobs

**0.4.1** (2018-09-12)

- Travis auto-deploys to Pypi when master branch is updated ([#15](https://github.com/isofit/isofit/issues/15))

**0.4.0** (2018-08-29)

- Significant speed improvements thanks to matrix decompositions, just-in-time compilation, and some hashing.

**0.3.1** (2018-08-14)

- PEP8 compliance
- Calculate probability densities in log space
- Stable inversion of near-singular matrices via SVD
- Handle near-singular covariances & state bounds

**0.3.0** (2018-08-04)

- Release includes a Markov Chain Monte Carlo (MCMC) inversion method to sample directly from the posterior.  This functionality should be considered highly experimental! 
- Better aerosol parameterization 
- PEP8 style compliance unit tests
- Better PEP8 compliance overall

**0.2.0** (2018-07-23)

- Enables radiance correction override in text mode
- Bug fixes and documentation changes

**0.1.0** (2018-07-08)

- Initial commit

## Examples

We have included examples of retrievals running on individual radiance
spectra in text format. These spectra were acquired by JPL's Airborne
Visible/Infrared Imaging Spectrometer Next Generation (AVIRIS-NG)
instrument over Pasadena on 8 November 2017. Measured radiance files can
found in the "examples/20171108\_Pasadena/remote" folder and the full
configuration files for running the retrieval can be found in the
"examples/20171108\_Pasadena/configs" folder.

## Supported Radiative Transfer Codes

We designed he ISOFIT code for flexibility and modularity. It allows for
different implementations of radiative transfer codes including
open-source options. Currently two interfaces are supported: MODTRAN 6.0
(preferred) and the open source package
[LibRadTran](http://www.libradtran.org/doku.php).

## Roadmap

We are developing the following upgrades for the near future:

  - Add additional radiative transfer model interfaces
  - Optimize code execution speed for improved performance
  - Remove dependency on "spectral" package
  - Improve unit test coverage
  - Augment documentation

## Known Issues

Issues will be added as they are discovered. See the [issue
tracker](https://github.com/isofit/isofit/issues) for more
details.