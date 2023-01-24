In addition to the instructions in the README of this repository, this page aims to provide an end-to-end tutorial of this tool with concrete commands to test. It is designed to run on CERN lxplus.

# Part 0: Prerequesites

To follow the tutorial below (and use this code) you'll need access to CERN lxplus. Also, the ability to clone this repository from GitHub (so, for example, a ssh key) is required, as well as access to the GRID. For more information on that, please check out the documentation [here](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookStartingGrid).

Note that condor submission does not work from `eos`, I recommend setting this up (for example) somewhere on /afs/, so following `/afs/cern.ch/user/your_names_first_letter/your_user_name/`. You have limited storage there, however the job outputs are expected to be small (order of kb). A version working on `eos` might be added in the future.

# Part 1: Installation

Log in to CERN lxplus, and move to some directory where you want to work. There, clone the repository:

```
git clone git@github.com:finnlabe/B2G_TriggerEfficiencies.git
```

Next, set up the environment that we'll need to run this code.

```
source /cvmfs/sft-nightlies.cern.ch/lcg/views/dev3/latest/x86_64-centos7-gcc11-opt/setup.sh
voms-proxy-init -voms cms -rfc
```

# Part 2: Running locally

The example directory contains the needed files to run some efficiencies on 2022 run C data. Use the following command inside `/path/to/your/directory/B2G_TriggerEfficiencies`:

```
python runTriggerEfficiencies.py -i example/local/inputfiles.txt -r example/local/refTriggers.txt -t example/local/testTriggers.txt -e 22RunD --doJECs --useGoldenJSON
```

This might need a few minutes to run. Afterwards, you'll end up with a new file: `output.root`. To make some plots, you need to create a directory where those will be created, then you can run some example plots:

```
mkdir plots
python plotEfficiencies.py -i output.root -o oneFile -t AK8PFJet500 PFHT1050 -v leading_AK8_pt leading_AK8_eta
```

You should find some plots in your `plots` directory, which you can investigate using your favorite tool, for example `eog`.

# Part 3: Running on condor

To run on condor, first some setup is needed, which might depend on your local setup. For condor jobs to have GRID access, they need to have access to the temporary file created when activating your GRID proxy. You can copy that file to your afs home space using

```
cp /tmp/x509up_u${UID} ~/
```

Here, `${UID}` will make sure that you have the correct file. Then, lets create a larger scale example to run on condor. For this, we need to get a list of input samples, which can by done using the `dasgoclient`, which was wrapped into a small script. Using `createFileList.sh`, the list is created, and add_xrootd_redirector.py adds a redirector (in this case `root://xrootd-cms.infn.it/`, the European one).

```
mkdir workdir
./scripts/createFileList.sh "/Muon/Run2022F-PromptNanoAODv10_v1-v2/NANOAOD" workdir/filelist.txt
python scripts/add_xrootd_redirector.py workdir/filelist.txt "root://xrootd-cms.infn.it/"
cp example/local/*Triggers.txt workdir/
```

Next, the file list needs to be split into multiple smaller ones, one per condor job (in this example, 25 jobs):

```
python scripts/split_filelist.py workdir/filelist.txt 25 workdir/split_file_list/
```

To submit these jobs, a condor submit file, and an executable for that, are needed. These can be automatially created from a workdir containing the files we just created, using

```
python scripts/create_submit_file.py --userID ${UID} -w workdir/ -e 22RunF --useGoldenJSON
```

you'll obtain a `condor.sh` in the `workdir`, and a `log` directory, as well as a file called `condor.sub` in your main directory (the name can be altered using the `--submitFile` option). Now, you are ready to submit your jobs using `condor_submit condor.sub`. Follow the progress using `condor_q`, and once the jobs have finished, you'll find the output files in your `workdir` and some info on the job running in the `wordir/log` folder. You'll want to combine all output files using

```
hadd total_output.root output_*.root
```

and then you'll be able to use the plotting functions as described above.