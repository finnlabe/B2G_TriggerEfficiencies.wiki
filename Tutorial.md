In addition to the instructions in the README of this repository, this page aims to provide an end-to-end tutorial of this tool with concrete commands to test. It is designed to run on CERN lxplus.

# Part 1: Installation

Log in to CERN lxplus, and move to some directory where you want to work. There, clone the repository:

`git clone git@github.com:finnlabe/B2G_TriggerEfficiencies.git`

Next, set up the environment that we'll need to run this code.

```
source /cvmfs/sft-nightlies.cern.ch/lcg/views/dev3/latest/x86_64-centos7-gcc11-opt/setup.sh
voms-proxy-init -voms cms -rfc
```

# Part 2: Running locally

The example directory contains the needed files to run some efficiencies on 2022 run C data. Use the following command inside `/path/to/your/directory/B2G_TriggerEfficiencies`:

`python runTriggerEfficiencies.py -i example/local/inputfiles.txt -r example/local/refTriggers.txt -t example/local/testTriggers.txt -e 22RunD --doJECs --useGoldenJSON`

This might need a few minutes to run. Afterwards, you'll end up with a new file: `output.root`. To make some plots, you need to create a directory where those will be created, then you can run some example plots:

```
mkdir plots
python plotEfficiencies -i output.root -o oneFile -t AK8PFJet500 PFHT1050 -v leading_AK8_pt leading_AK8_eta
```

You should find some plots in your `plots` directory, which you can investigate using your favorite tool, for example `eog`.

# Part 3: Running on condor

To run on condor, first some setup is needed, which might depend on your local setup. For condor jobs to have GRID access, they need to have access to the temporary file created when activating your GRID proxy. You can copy that file to your afs home space using

```
cd
cp /tmp/x509up_u${UID} .
cd -
```

Here, `${UID}` will make sure that you have the correct file. Then, lets create a larger scale example



TODO continue here