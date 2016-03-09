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

To compute PCA constants for the R-Phi plane for Mu+ and 3.0 <= pt <= 7.0: 

`$ ./generatepca_split -k --rphi-plane --charge-sign=+ --pt-range="3.0;7.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`

soon after you can fit using the produced constants:  

`$ ./fitpca_split -k --rphi-plane --charge-sign=+ --pt-range="3.0;7.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`

this will produce a results.txt files containing fitted and input values for each parameter. T
he fipca_split will print to the stdout also mean adn stdev values of the differences between 
fitted and input values for each parameter.

Example to compute the constants for all the PT range:

`echo "3 7 Gev"`<br>
`./generatepca_split -k --rphi-plane --charge-sign=+ --pt-range="3.0;7.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`<br>
`./fitpca_split -k --rphi-plane --charge-sign=+ --pt-range="3.0;7.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`<br>
`mv results.txt results_3_7.txt`<br>
`echo ""`<br>
`echo "7 12 Gev"`<br>
`./generatepca_split -k --rphi-plane --charge-sign=+ --pt-range="7.0;12.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`<br>
`./fitpca_split -k --rphi-plane --charge-sign=+ --pt-range="7.0;12.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`<br>
`mv results.txt results_7_12.txt`<br>
`echo ""`<br>
`echo "12 18 Gev"`<br>
`./generatepca_split -k --rphi-plane --charge-sign=+ --pt-range="12.0;18.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`<br>
`./fitpca_split -k --rphi-plane --charge-sign=+ --pt-range="12.0;18.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`
`mv results.txt results_12_18.txt`<br>
`echo ""`<br>
`echo "18 25 Gev"`<br>
`./generatepca_split -k --rphi-plane --charge-sign=+ --pt-range="18.0;25.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`<br>
`./fitpca_split -k --rphi-plane --charge-sign=+ --pt-range="18.0;25.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`
`mv results.txt results_18_25.txt`<br>
`echo ""`<br>
`echo "25 50 Gev"`<br>
`./generatepca_split -k --rphi-plane --charge-sign=+ --pt-range="25.0;50.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`<br>
`./fitpca_split -k --rphi-plane --charge-sign=+ --pt-range="25.0;50.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`<br>
`mv results.txt results_25_50.txt`<br>
`echo ""`<br>
`echo "50 100 Gev"`<br>
`./generatepca_split -k --rphi-plane --charge-sign=+ --pt-range="50.0;100.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`<br>
`./fitpca_split -k --rphi-plane --charge-sign=+ --pt-range="50.0;100.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`<br>
`mv results.txt results_50_100.txt`<br>
`echo ""`<br>
`echo "100 200 Gev"`<br>
`./generatepca_split -k --rphi-plane --charge-sign=+ --pt-range="100.0;200.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`<br>
`./fitpca_split -k --rphi-plane --charge-sign=+ --pt-range="100.0;200.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`<br>
`mv results.txt results_100_200.txt`<br>
`echo ""`<br>


 

 