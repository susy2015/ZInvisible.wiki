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

## Step 4: Systematics!

Computing the systematics is done in various steps, which are detailed in the following sections. 

## Step 5: Final plot

```
# Run moneyplot
./moneyplot
```