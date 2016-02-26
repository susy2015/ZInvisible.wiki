#Welcome to the ZInvisible wiki!

## Arc Comments

- [ ] b-tag scale factors + uncertainty
- [ ] top-pt reweighting + uncertainty 
- [ ] add nb >= 2 and nt >=1 loose Data/MC plots

## To do for Friday Jan 29

- [x] Make table of prediction with uncertainties, follow existing format
- [x] Make summary table of systematics
- [x] Add scale syst plot
- [x] Add lines on search bin plots
- [x] investigate met systematic weirdness
- [X] Do tight <-> loose systematic
- [X] Decide how to describe MT2>0 for the shape systematics
- [x] Propagate trigger efficiency to prediction (plot exists)
- [x] Update MC stats for gamma statistics
- [X] Finish documentation

##To Do For Dec 17

- [x] Make slides
 - [x] njet weights: data/mc in mumu, emu (g1b) and resulting DY/Z weight in nice plot
 - [x] nsearchbin plot with final prediction + any systematics we have
 - [x] normalization weight in tight region 
 - [x] MC closure in backup
 - [x] shape variations: HT etc
 - [x] 0b tight control region, data vs mc, nsearchbin

 1. Method
 2. Njet weight systematic 
 3. Nb=0 normalization
 4. shape unc from loose region
 5. Final prediction

- [x] Make signal region BG estimate for comparison plots for Zhenbin (https://gist.github.com/zhenbinwu/ce4e9034971dac4236f1)
- [x] Loose HT plots (200, 300, 400, 500 GeV HT cuts)
- [x] Systematics
 - [x] Tight N(b) = 0 nSearchBin plot for data and MC
  - [x] Apply normalization weight to DY (make new histo file, and run makeplots)
 - [x] After Njet weighting get Data/MC shape factors for 
   - [x] MET: rebin according to signal region bin edges (can be done in fitter)
   - [x] MT2
   - [x] Njet
   - [x] Nb
   - [x] Nt
   - [x] Jet Pt
   - [x] Muon Pt
   - [x] Ht
 - [x] NJet weight uncertainties
 - [x] N(b) normalization scale uncertainties

##To Do Thanksgiving 

- [x] check data vs MC
- [x] Check MC closure in relaxed cut region
- [x] Implement cutflow functionality
- [x] Create plots of Inclusive DY MC 
- [x] Implement lhe HT
- [x] Implement minituples for systematics 
- [x] Implement code to analyse minituples and create systematic outputs 


##To Do List

plots we want to see
- [ ] real b fraction (gen b) of each sample
 - [ ] harder than it sounds, insufficient gen info in NTuples 
- [X] CSV values of faked jets 
- [x] Kinematic properties/n-jet in low vs. high CSV range
- [x] Kinematic n-jet in 0,1,2,3 b bins

Ntuple production
- [x] Run over singlemuon data
- [x] Run over TTZ MC

Code work
- [x] Table dump for cutflows 
- [x] Update samples.cc with latest sample information 
- [x] Make Hongxuan stop using samples2.h
- [ ] Top tagger b-faking improvements - full combinatorics (do later)
- [ ] Implement lepton efficiencies
- [ ] Implement b-tag scale factors
- [ ] Implement trigger efficiencies
- [x] Write small fitter for the shape systematics
- [ ] Improve structuring of makePlots
- [x] Add Plotter functionality to use variable bin widths

Analysis 
- [x] Check photon cleaning around muons
 - [x] Is this really the muon cleaning bug?
- [x] check closure, particularly in high Zpt/MET and N(b) = 0 -> N(b) > 0
- [x] data/MC comparison
 - [x] raw kinematic quantities (ttbar and DY)
 - [x] compare DY->mumu MC to data samples 
 - [x] ttbar selection using emu selection 
- [x] leading/sub-leading jet pt/dR issues 
- [x] recalculate acceptance, and efficiency corrections with Spring15 samples 
- [ ] recalculate gen z-smearing + do it for electrons
- [ ] Check closure of b-faking method in loose region, in particular data
- [x] Decide how to deal with double counting of uncertainties between normalization unc and bin-by-bin data stat unc. 
- [ ] Fix MC closure for electrons
- [ ] Do systematics for loose <-> tight 
- [x] Normalize scale and pdf uncertainty inputs in the 0b region

Documentation 
- [x] do it!!!