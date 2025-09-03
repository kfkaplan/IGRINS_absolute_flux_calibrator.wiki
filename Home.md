Welcome to the IGRINS Absolute Flux Calibrator wiki!

# The IGRINS Absolute Flux Calibrator

The IGRINS Absolute Flux Calibrator is a script designed to be run on [IGRINS](https://igrinscontact.github.io/about/) and [IGRINS-2](https://www.gemini.edu/instrumentation/igrins-2) data reduced by the [IGRINS Pipeline Package (PLP)](https://github.com/igrins/plp) to empirically absolute flux calibrate and telluric correct targets using their associated standard stars that were observed at similar airmass.

Find a bug or have an issue?  [Raise an issue](https://github.com/kfkaplan/IGRINS_absolute_flux_calibrator/issues) on this git repo 
or contact Kyle Kaplan (kyle.kaplan@austin.utexas.edu).

## Python Requirements

The various python requirements below are handled when setting up the anaconda environment with the environment.yaml file (see under Installation below).  They are shown here for reference.

* python (v3.11)
* [muler](https://github.com/OttoStruve/muler) (>=v0.5) 
* [gollum](https://github.com/BrownDwarf/gollum)
* [tynt](https://tynt.readthedocs.io/en/latest/)
* [specutils](https://specutils.readthedocs.io/en/stable/) (>=v2.1)
* numpy (v1.26.4)
* scipy
* astropy
* matplotlib
* [astroquery](https://astroquery.readthedocs.io/en/latest/)

## Install

The IGRINS Absolute Flux Calibrator is meant to be installed and run from a custom anaconda environment to ensure ease of installation and compatibility between the various python package requirements.

[Install anaconda or miniconda](https://www.anaconda.com/download) if you have not yet done so.

Go to the directory you want to put the repo:
```
cd /path/to/where/you/want/to/store/this/software
```
Clone the repository:
```
git clone https://github.com/kfkaplan/IGRINS_absolute_flux_calibrator.git
```
or [download a zip file](https://github.com/kfkaplan/IGRINS_absolute_flux_calibrator/archive/refs/heads/master.zip) and expand it where you want the software to be on your machine.

Create the anaconda environment for running the IGRINS Absolute Flux Calibrator.  Here we give the environment the name `IGRINS_absolute_flux_calibrator` but you can give it any name you like.

First go to the repository directory:
```
cd /path/to/where/you/want/to/store/this/software/IGRINS_absolute_flux_calibrator
```
Create the environment:
```
conda env create --name IGRINS_absolute_flux_calibrator --file=environment.yaml
```
Anaconda will take a few minutes to create the new environment and install the necessary python packages.  Before you run the IGRINS Absolute Flux Calibrator, you will need to activate this environment.

There are two scripts.  One for IGRINS and one for IGRINS-2 called `absolute_flux_calibrate_igrins.py` and `absolute_flux_calibrate_igrins2.py` respectively.  You will need to set the paths for one or both scripts that you intend to run.  If you open one of the scripts in a text editor, you will see near the top the following:
```
#USER MODIFY THESE PATHS
plp_path = '/Users/kk25239/Desktop/plp-igrins2' #Path to the to IGRINS-2 Pipeline
outdata_path = plp_path + '/outdata/'+date #Path to the outdata directory
#plots_path =  plp_path + '/test_std_star_fitting_diagnostic_plots' #Path where diagnostic plots are saved 
plots_path = outdata_path #For simplicity can just be the same as outdata_path
recipe_log_path = plp_path + '/recipe_logs/'+date+'.recipes' #Path to recipe_logs files used by the PLP
```
You need to set `plp_path` to the directory where you have installed the IGRINS PLP for IGRINS or IGRINS-2.  The rest of the paths are automatically set based on `plp_path` but it is possible to modify them if desired.

## Running the IGRINS Absolute Flux Calibrator

Running the IGRINS Absolute Flux Calibrator is very simple.  After your data has been reduced using the IGRINS PLP, you will activate the custom environment and then run the IGRINS or IGRINS-2 script using the date of the reduced night as a command line argument.

For example, to run the IGRINS-2 script on the night of 20250701...

Go to the directory of the repository:
```
cd /path/to/where/you/want/to/store/this/software/IGRINS_absolute_flux_calibrator
```
Activate the environment:
```
conda activate IGRINS_absolute_flux_calibrator
```
Run the script for the night (here we use 20250701 as an example):
```
python absolute_flux_calibrate_igrins2.py 20250701
```

The script should then automatically process the entire night.

## Running the IGRINS Absolute Flux Calibrator automatically as part of the IGRINS PLP data reduction

The IGRINS Absolute Flux Calibrator can easily be run as part of a shell script.

If you are reducing your own data with the [IGRINS PLP](https://github.com/igrins/plp), you can add the following to the end of your shell script `run.sh` used to run the PLP to automatically run the IGRINS Absolute Flux Calibrator after the data are reduced:
```
conda activate IGRINS_absolute_flux_calibrator
python /path/to/where/you/want/to/store/this/software/IGRINS_absolute_flux_calibrator/absolute_flux_calibrate_igrins2.py $UTDATE
conda deactivate
```

# Description of Methods

## Absolute Flux Calibration


Absolute flux calibration is converting astronomical data taken with an instrument at the telescope into physical units (e.g. erg s-1 cm-2 ster-1).

Why absolute flux calibrate your data?
* Compare data directly to data from other observations, instruments, and facilities
* Compare data to physical models
* Measure the column density of a species in the upper level of a transition of an emission line
* Absolute intensity can be useful for diagnostics (e.g. counting UV ionizing photons)
* Provides information on variable sources
* Standard candles

The IGRINS Absolute Flux Calibrator uses observations of a standard star taken at similar airmass and observation conditions as the science target to empirically telluric correct and absolute flux calibrated reduced IGRINS and IGRINS-2 data.  It does this by estimating the fraction of light through the slit for the science target and standard star, and estimating the intrinsic spectrum of the standard star using a grid of stellar atmosphere models.

## Previous method done with the IGRINS PLP - the .spec_a0v.fits files

The [IGRINS PLP](https://github.com/igrins/plp) does a simple "quick look" telluric correction and relative flux calibration by dividing the science target spectrum by the standard star spectrum and then multiplying by a [R. Kuruz model synthetic spectrum of Vega](http://kurucz.harvard.edu/stars.html).  This is the final step in the data reduction process and the PLP outputs the result as multi-extension fits files called .spec_a0v.fits.  Details on the .spec_a0v.fits extensions can be found for [IGRINS here](https://github.com/igrins/plp/wiki/PLP-Data-Reduction-Products) and [IGRINS-2 here](https://github.com/igrins/plp/wiki/IGRINS%E2%80%902-Pipeline-Data-Reduction-Products).

This method has the following limitations:
* It assumes every standard star is spectral type A0V with an intrinsic spectrum matching Vega, not allowing for variation in spectral  stellar parameters, spectral type, or H I line profiles.  Vega is viewed from Earth nearly pole on so its H I line profiles are narrow without any significant rotational broadening.  Many standard stars are fast rotators so their H I line profiles are significantly broader than the H I lines in the synthetic Vega spectrum.
* It does not account for the loss of light from stellar sources (both target and standard) on the edges of the slit.
* The brightness of the standard star and exposure times for target and standard are not accounted for.

