# Stops-dilepton + CMG in 80X

Set up CMSSW
```
cmsrel CMSSW_8_0_26_patch1
cd CMSSW_8_0_26_patch1/src
cmsenv
git cms-init
```

Add the StopsDilepton analysis repository
```
git clone https://github.com/GhentAnalysis/StopsDilepton
```

Add some code for limit setting, as well as RootTools for plotting and sample handling
``` 
eval `scram runtime -sh`
cd $CMSSW_BASE/src
git clone git@github.com:GhentAnalysis/PlotsSMS StopsDilepton/PlotsSMS
git clone git@github.com:GhentAnalysis/RootTools
scram b -j9
```

Set up CMG
```
git remote add cmg-central https://github.com/CERN-PH-CMG/cmg-cmssw.git -f -t heppy_80X
cp $CMSSW_BASE/src/StopsDilepton/.sparse-checkout $CMSSW_BASE/src/.git/info/sparse-checkout
git checkout -b heppy_80X cmg-central/heppy_80X
git remote add origin git@github.com:GhentAnalysis/cmg-cmssw.git
```

Get the CMGTools subsystem from the cmgtools-lite repository
```
git clone -o cmg-central https://github.com/CERN-PH-CMG/cmgtools-lite.git -b 80X CMGTools
cd CMGTools 
git remote add origin git@github.com:GhentAnalysis/cmgtools-lite.git 
git fetch origin
git checkout -b 80X_StopsDilepton origin/80X_StopsDilepton
```

Compile
```
cd $CMSSW_BASE/src && scram b -j 8 
```

Add the branch containing some scripts for slimmed down processing/plotting
```
git remote add danielSD git@github.com:danbarto/cmgtools-lite.git
git checkout -b slimmedDown danielSD/slimmedDown
```
