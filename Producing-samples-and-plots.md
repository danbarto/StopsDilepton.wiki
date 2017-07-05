Within your Workspace, go to
```
cd YOUR_WORKSPACE/CMGTools/StopsDilepton/cfg/
```

Produce a small sample locally
```
cmsenv
voms-proxy-init -voms cms -valid 100:00
heppy Test stopsDilepton_cfg.py -f -N 10 -o loadSamples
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

You can check the status either via the [web-interface](http://dashb-cms-job.cern.ch/dashboard/templates/task-analysis/#user=default&refresh=0&table=Mains&p=1&records=25&activemenu=2&pattern=&task=&from=&till=&timerange=lastWeek) (sometimes slower) or using
```
crab status -d SAMPLE_DIR/SUBDIR
``` 

When your jobs are finished you need to create an index of your samples that are stored on the T2. You can either edit the paths in the file `heppy_dpm_samples.py` to create your own index (by executing the script), or use the existing one.
```
cd $CMSSW_BASE/src/StopsDilepton/samples/python/
python heppy_dpm_samples.py
```

Now it is time to create an entry for your user and define the default paths for results, plotting and samples.
For this purpose you can use the `newUser` block starting on line 64.
```
vi $CMSSW_BASE/src/StopsDilepton/tools/python/user.py
```

The CMG tuples now need to be post-processed. This can either be done interactively, or on the batch system.
You can check the queue of the batch system with
```
squeue
```
If you want to see how many jobs are running on batch at the moment, and also how many of your jobs are running or in the queue, you can add [this](https://gist.github.com/danbarto/7e48c34d3c7a26f06bee2270ae0944df) nice function to your `.profile`. Using
```
bjobs USERNAME
bjobs hephy
```
you can see the statistics of your jobs and the statistics of the queue of the HEPHY batch system.

To actually start post-processing, follow the commands below. This step should finish within approx. 1h.
```
cd $CMSSW_BASE/src/StopsDilepton/cmgPostProcessing/
submitBatch.py --title "MC_PP" vienna/all_postProcessing_mAODv2_batch.txt
submitBatch.py --title "Data_PP" vienna/all_postProcessing_Data25ns_batch.txt
```

Now you should be ready to make some plots. For now we will use the `slimmedPlots.py` script which is a simplified copy of `analysisPlots.py` in the same directory.
```
cd $CMSSW_BASE/src/StopsDilepton/plots/plotsDaniel/
python slimmedPlots.py --plot_directory analysisPlots_SD --selection onZ
```

You should find the plots in a subdirectory called `analysisPlots_SD` of the `plot_directory` you specified in the user.py file. To quickly plot different selections you can use the `--selection` option of the plotting script, e.g.
```
python slimmedPlots.py --plot_directory analysisPlots_SD --selection relIso0.12-looseLeptonVeto-mll20-onZ-met80
python slimmedPlots.py --plot_directory analysisPlots_SD --selection relIso0.12-looseLeptonVeto-mll20-onZ-met80-mt2ll100
```
You can have a look at the slimmedDown.py script, it shouldn't be too overloaded and is (hopefully) rather easy to digest. Please note that we are working in the `slimmedDown` branch of the repository, and we don't have all the samples available. The main branch `leptonSelectionUpdate_80X` contains sample files with all necessary (background, signal and data) samples.

In very inclusive selections plotting can take quite some time. If you just want to see if the options/changes in the plot script actually work, you can use the `--small` option first. With this option, only one root file per sample is being loaded, therefore normalizations in the plots will be off (this option has the single purpose to check if there are any bugs in the code/selection/options).

You can also use the batch system for plotting, e.g.
```
submitBatch.py --title plot "python slimmedPlots.py --plot_directory analysisPlots_SD --selection relIso0.12-looseLeptonVeto-mll20-onZ-met80"
```