# PCA_FIT basic instructions  

Follow some initial instruction to compile and use the PCAFitter 

## # How to compile and use the CMSSW PCAfitter

To set up software environment on lxplus:

$ cmsrel CMSSW_6_2_0_SLHC27
$ cd CMSSW_6_2_0_SLHC27/src
$ cmsenv
$ git-cms-addpkg L1Trigger/TrackFindingAM
$ git-pull https://github.com/sviret/cmssw L1Tracking_PCA_sviret_040316

now clone the pca_fit repo to use the last CMSSW PCAFitter version:

cd  ../../
git clone https://github.com/lstorchi/pca_fit
cd pca_fit/CMSSW/src/L1Trigger/TrackFindingAM/
git checkout intbitewise
cp -rfadv * ../../../../../CMSSW_6_2_0_SLHC27/src/L1Trigger/TrackFindingAM/
cd ../../../../../CMSSW_6_2_0_SLHC27/src/L1Trigger/TrackFindingAM/
scramv1 b -j4

to run the TCB and soon after the PCAFIT you can use the two python 
config files named:  AMTC_test.py and AMFIT_test.py

cd ./test 
