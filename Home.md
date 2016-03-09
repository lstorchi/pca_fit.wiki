# PCA_FIT basic instructions  

Follow some initial instruction to compile and use the PCAFitter 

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
`git checkout intbitewise `<br>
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
 