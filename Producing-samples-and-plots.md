Within your Workspace, go to
```
cd yourWorkspace/CMGTools/StopsDilepton/cfg/
```

Produce a small sample locally
```
cmsenv

heppy Test stopsDilepton_cfg.py -f -N -o loadSamples
```

This should produce some CMG output in a subdir called Test. You can check out the flat n-tuple with e.g.
```
root -l Test/TTJets_LO/treeProducerSusySingleLepton/tree.root
```

If this works, you can start a larger scale production using CRAB
```
cd $CMSSW_BASE/src/CMGTools/StopsDilepton/crab_with_das/
cmsenv
source /cvmfs/cms.cern.ch/crab3/crab.sh
voms-proxy-init -voms cms -valid 100:00
./launchAll_slimmedDown.sh
```

You can check the status either via the web-interface (sometimes slower) or using
```
crab status -d SAMPLE_DIR/SUBDIR
``` 

When your jobs are finished you need to create an index of your samples that are stored on the T2. You can either edit the paths in the files to create your own index, or use the existing one.
```
cd $CMSSW_BASE/src/StopsDilepton/samples/python/
python heppy_dpm_samples.py
```

Now it is time to create an entry for your user and define the default paths for results, plotting and samples.
TO ADD

You can now use the post-processing scripts to...

You can make plots using...
Use the option --selection to create different selections