# PCA_FIT basic instructions  

Minimal instructions to compile and use the PCAFitter (loriano /at/ storchi.org)

## How to compile and use the CMSSW PCAfitter

To set up software environment on lxplus:

`cmsrel CMSSW_6_2_0_SLHC27` <br>
`cd CMSSW_6_2_0_SLHC27/src ` <br>
`cmsenv `<br>
`git-cms-addpkg L1Trigger/TrackFindingAM `<br>
`git-pull https://github.com/lstorchi/cmssw L1Tracking_PCA_sviret_070416`<br>
`scramv1 b -j4 `<br>

now you may needed to clone the pca_fit repo to be sure to use the last CMSSW PCAFitter version:

`cd  ../../ ` <br>
`git clone https://github.com/lstorchi/pca_fit `<br>
`cd pca_fit/CMSSW/src/L1Trigger/TrackFindingAM/ `<br>
`cp -rfadv * ../../../../../CMSSW_6_2_0_SLHC27/src/L1Trigger/TrackFindingAM/ `<br>
`cd ../../../../../CMSSW_6_2_0_SLHC27/src/L1Trigger/TrackFindingAM/ `<br>
`scramv1 b -j4 `<br>

to run the TCB and soon after the PCAFIT you can use the two python 
scripts named:  AMTC_test.py and AMPCAFIT_test.py. 

Step 1: From AMPR output (any *_withAMPR.root file produced by Lyon people srm://lyogrid06.in2p3.fr/dpm/in2p3.fr/home/cms/data/store/user/sviret/SLHC/PR/***/ ) to AMTC output:

`cd ./test ` <br>
`cmsRun  AMTC_test.py ` <br>

This script will produce a file containing the TC builder output. The produced AMTC_output.root 
is the input needed to subsequently run the fitting step.

Step 2: From AMTC output to PCA output:

`cmsRun AMPCAFIT_test.py` <br>

this will run the PCAFitter, the output will be: AMFIT_output.root

## Compile the code both PCA constants generator and PCA fitter (non CMSSW) 

Step 1: Download the code 

`git clone https://github.com/lstorchi/pca_fit` <br>
`cd pca_fit` <br>

Step 2: Download and compile the armadillo library from http://arma.sourceforge.net/download.html (or just install the library using your package manger i.e. yum, dnf or apt) 
  
Step 3: Modify config.mk to indicate the correct location of this armadillo library, if needed.
  
Step 4: Set the environment variable LD_LIBRARY_PATH to point to the armadillo library, id needed.

now you shoulkd be able to compile the software:

`cd pca_fit` <br>
`make`<br>

in the bin directory you'll find two executables: generatepca_split, fitpca_split
If you run the both generatepca_split or fitpca_split without any arguments they will 
print some help to the stdout (same as using the -h,--help option).
 
## Produce the PCA constants

I prepared **a script that can be used to produce the whole set of constant for each given Barrel tower**:

`./compute_barrel_tow_const.sh  rootfile towerid etaminvalue` 

the output is a pca_const.txt files containing all the constants, and an output_compute_pca_const.out file contning some details of the computation (i.e. the mean and stdev values for each fitted region ofthe tower). Also all the result files are saved. You will find the script in in the utilities dir. By the way in the following I will try to give some extra details about generate_pca and fit_pca.<br>

To compute PCA constants for the R-Phi plane for Mu+ and 3.0 <= pt <= 7.0: 

`./generatepca_split -D 18 -k --rphi-plane --charge-sign=+ --pt-range="3.0;7.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`

soon after you can fit using the produced constants:  

`./fitpca_split -D 18 -k --rphi-plane --charge-sign=+ --pt-range="3.0;7.0" ./MUBANK_pt2To200_phi11To29_etaM06To04.root`

this will produce a results.txt files containing fitted and input values for each parameter. T
he fipca_split will print to the stdout also mean and stdev values of the differences between 
fitted and input values for each parameter.

Example to compute the constants for both Mu+ and Mu- and for 3.0 <= PT <= 200 GeV you can 
start using the run_rphi.sh script you will find in the utilities directory. (the actual binning 
we are using is {3,7,12,18,25,50,100,200} GeV). To produce the constants for the 5 out of 6 case 
you'll need to use the --fk-five-hits option to specify the layers you want to remove.

To perform the same computation, but in the R-Z, you may instead use the following script, that will
compute the PCA constant and perform the fitting also for the 5 out of 6 layers case:

`export k="-0.6" ` <br>
'export TOWID=18` <br>
`for i in `seq 1 20`;` <br>
`do` <br>
`  export start=$k` <br>
`  k=$(echo "$k + 0.05" | bc | awk '{printf "%f", }')` <br>
`  echo "Eta range: " $start " "  $k` <br>
`  export rage=$start";"$k` <br>
`  ./generatepca_split -D $TOWID -x --rz-plane --eta-range="$rage" -k input.root` <br>
`  ./fitpca_split -D $TOWID -x --rz-plane --eta-range="$rage" -k ./input.root` <br>
`  ./generatepca_split -D $TOWID -x --rz-plane --eta-range="$rage" -k --fk-five-hits=5 input.root` <br>
`  ./fitpca_split -D $TOWID -x --rz-plane --eta-range="$rage" -k --fk-five-hits=5  ./input.root` <br>
`  ./generatepca_split -D $TOWID -x --rz-plane --eta-range="$rage" -k --fk-five-hits=6 ./input.root` <br>
`  ./fitpca_split -D $TOWID -x --rz-plane --eta-range="$rage" -k --fk-five-hits=6  ./input.root` <br>
`  ./generatepca_split -D $TOWID -x --rz-plane --eta-range="$rage" -k --fk-five-hits=7 ./input.root` <br>
`  ./fitpca_split -D $TOWID -x --rz-plane --eta-range="$rage" -k --fk-five-hits=7  ./input.root` <br>
`  mv results.txt results_$i.txt` <br>
`  echo ""` <br>
`done` <br>

## Production of the root files used by both generatepca_split and fitpca_split

While following Sebastien's [tutorial](http://sviret.web.cern.ch/sviret/Welcome.php?n=CMS.HLLHCTuto620), Step 2.0 and Step 2.3, you will need to modify the StubExtractor and StubTranslator as shown in: 

[pca_fit/tree/master/utilities/CMSSW_6_2_0_SLHC23/Extractors/RecoExtractor](https://github.com/lstorchi/pca_fit/tree/master/utilities/CMSSW_6_2_0_SLHC23/Extractors/RecoExtractor)

this is needed in order to store in the BankStubs TChain all the needed track parameters. Important note: you will need to generate samples with a flat distribution of 1/pt, z0, phi and eta.

![Distros](http://www.storchi.org/files/distros.png)