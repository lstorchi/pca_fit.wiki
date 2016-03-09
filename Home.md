# PCA_FIT basic instructions  

minimal instructions to compile and use the PCAFitter 

## How to compile and use the CMSSW PCAfitter

To set up software environment on lxplus:

`$ cmsrel CMSSW_6_2_0_SLHC27` <br>
`$ cd CMSSW_6_2_0_SLHC27/src ` <br>
`$ cmsenv `<br>
`$ git-cms-addpkg L1Trigger/TrackFindingAM `<br>
`$ git-pull https://github.com/sviret/cmssw L1Tracking_PCA_sviret_040316 `<br>

now clone the pca_fit repo to use the last CMSSW PCAFitter version:

`cd  ../../ ` <br>
`git clone https://github.com/lstorchi/pca_fit `<br>
`cd pca_fit/CMSSW/src/L1Trigger/TrackFindingAM/ `<br>
`cp -rfadv * ../../../../../CMSSW_6_2_0_SLHC27/src/L1Trigger/TrackFindingAM/ `<br>
`cd ../../../../../CMSSW_6_2_0_SLHC27/src/L1Trigger/TrackFindingAM/ `<br>
`scramv1 b -j4 `<br>

to run the TCB and soon after the PCAFIT you can use the two python 
scripts named:  AMTC_test.py and AMFIT_test.py. 

Step 1: From AMPR output (any *_withAMPR.root file produced by Lyon people srm://lyogrid06.in2p3.fr/dpm/in2p3.fr/home/cms/data/store/user/sviret/SLHC/PR/***/ ) to AMTC output:

`$ cd ./test ` <br>
`$ cmsRun  AMTC_test.py ` <br>

This script will produce a file containing the TC builder output. The produced AMTC_output.root 
is the input needed to subsequently run the fitting step.

Step 2: From AMTC output to PCA output:

`$ cmsRun AMFIT_test.py` <br>

this will run the PCAFitter, the output will be: AMFIT_output.root

## Compile the code PCA constants generator and fitter (non CMSSW) 

Step 1: Download the code 

`$ git clone https://github.com/lstorchi/pca_fit` <br>
`$ cd pca_fit` <br>

Step 2: Download and compile the armadillo library from http://arma.sourceforge.net/download.html (or just install the library using your package manger i.e. yum, dnf or apt) 
  
Step 3: Modify config.mk to indicate the correct location of this armadillo library, if needed.
  
Step 4: Set the environment variable LD_LIBRARY_PATH to point to the armadillo library, id needed.

now you shoulkd be able to compile the software:

`$ cd pca_fit` <br>
`$ make`<br>

in the bin directory you'll find two executables: generatepca_split, fitpca_split
If you run the both generatepca_split or fitpca_split without any arguments they will 
print some help to the stdout (same as using the -h,--help option).
 
## Produce the PCA constants


 