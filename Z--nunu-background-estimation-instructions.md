On this page we can collect the recipe for the Z->nunu background estimation. 

# 2015 style 

This is the default recipe, using the method used for the 2015 analysis and the ICHEP analysis. It is based on a dilepton control region and uses MC that is corrected using Data/MC shape comparisons. 


## Step 1: Run makeplots to get basic Data/MC plots

```
Someone to put exact instructions here
```

The output of this step will be referred to as myrootfile in the next steps.

## Step 2: Extract the Njets weights

Many things are done using various options of the `makeReweightingHisto.py` script. Probably we should streamline it a bit more, but for now this is how it goes. Remember that you can run `python makeReweightingHisto.py -h` to get a list of all the command line options. 

To extract the Njets weights from the loose control region, run the following: 

```
python makeReweightingHisto.py --njet -f <myrootfile>
```

This now also computes the overall normalization weight in the tight region. 
If successful, it will have created a new `dataMCweights.root` file containing the njets weights, and it will have updated the `ScaleFactors.h` (and `ScaleFactors.cc`) file with the new normalization weight. 
Don't forget to commit them once they are ready to be used by others!

Check that the Njet weights and normalization weight make sense before proceeding to the next step. 

## Step 3: Rerun makeplots to get weighted histograms

makeplots automatically picks up the Njets weights that are in your area, so when you rerun, the histograms named `DataMCw...`,  `DataMCwtt...`, and `DataMCww...` should all make sense now that the weights are updated. 

The output of this step will be called mynewrootfile in the following.

## Step 4: Systematics!

Computing the systematics is done in various steps, which are detailed in the following sections. 

### Shape systematics

```
python makeReweightingHisto.py --shape -f <mynewrootfile>
```

The output of this step is a file called `syst_shape.root`, which will be needed for subsequent steps, and some plots `shapeSyst_*`. 

### PDF and scale systematics

```
python makeReweightingHisto.py --systScale -f <mynewrootfile>
```

The output is a file called `syst_scalePDF.root`. 

### Aggregrate all systematics

Make sure you have executed all the previous steps, and have the following files in your area: 
- systematics.root
- syst_nJetWgt.root
- syst_scalePDF.root

Then run: 

```
python makeReweightingHisto.py --systHarvest -f <mynewrootfile>
```

This will compute some of the simpler uncertainties (e.g. JEC, trigger, btag) and will aggregrate everything.
The output is a file called `syst_all.root`. It will also print the datacard to the screen. 

## Step 5: Final plot

```
# Run moneyplot
./moneyplot
```