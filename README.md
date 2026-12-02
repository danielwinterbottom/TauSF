# TauSF
a repository for fitting the tau ID SFs using ZTT events

## Setup

setup CMSSW:

```bash
cmsrel CMSSW_14_1_0_pre4
cd CMSSW_14_1_0_pre4/src
cmsenv
```

### Clone combine and combine harvester:

```bash
git clone https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit.git HiggsAnalysis/CombinedLimit
# IMPORTANT: Checkout the recommended tag on the link above
git clone https://github.com/cms-analysis/CombineHarvester.git CombineHarvester
cd CombineHarvester
git checkout v3.0.0
scram b
```

### Clone tauSF repository:

```bash
git clone --branch PNet_SFs_2024 git@github.com:danielwinterbottom/TauSF.git TauSF
```

The scripts import `CombineHarvester.TauSF`, so the checkout must be (or be linked as) `CombineHarvester/TauSF`.

compile:

```bash
cd TauSF/
scram b clean
scram b -j8
```

### Copy datacards to datacards directory

Add instructions to retrieve these from a repository
```bash
mkdir datacards
cp -r directory_with_datacards/ datacards/
```

### Copy mm datacards over to shapes directory

```bash
mkdir shapes
cp -r datacards/your_mm_path/year/datacard_name.root shapes/ztt.datacard.m_vis.mm.year.root
```

### hadd mt datacards placing them in shapes directory (vsEle is set to VVLoose in this case)

```bash
hadd -f shapes/ztt.datacard.pt_2_vs_m_vis.mt.Run3_2022.vsJetVTight.vsEleVVLoose.root /vols/cms/ks1021/TauSF/CMSSW_14_1_0_pre4/src/CombineHarvester/TauSF/datacards/Run3_2022/sf_calculation/mt/*.root
```

## Converting datacards

If you are starting from 2D histograms in bins of pT vs m_vis these must first be split into
1D histograms in bins of m_vis
Run this script to split the datacards:

```bash
python3 scripts/convertDatacards.py -f shapes/ztt.datacard.pt_2_vs_m_vis.mt.your_datacard_suffixes.root
```

## Fitting the SFs (PNet, DM-binned)

The fit driver makes the datacards, the workspace, the fits and the SF graphs. For 2024 (PNet VTight, VVLoose vs e,
inputs `shapes/ztt.datacard.m_vis.mt.Run3_2024.vsJetVTight.vsEleVVLoose.root` and
`shapes/ztt.datacard.m_vis.mm.Run3_2024.root`):

```bash
ulimit -s unlimited
python3 scripts/run_all_by_dm_externalTES_floatTES.py -o Run3_2024_PNet_VTight -e Run3_2024 --wp VTight --met-recoil --step harvest,ws,fit,plot
```

- `--step` takes any of `harvest`, `ws`, `fit`, `plot` (or `all`); outputs go to `outputs/<name>/cmb/`.
- `--met-recoil`: MET recoil response and resolution uncertainties (`CMS_htt_scale_met_<era>`, `CMS_htt_res_met_<era>` on
  ZTT, ZL, ZJ and W) instead of the jet energy scale and resolution. Use it when the templates have no JES/JER variations.
- `--qcd-extrap-by-dm`: one 20% QCD extrapolation uncertainty per decay mode (`CMS_QCD_extrap_DM<dm>`) instead of one
  for all mu+tauh bins.
- `--tightVsEle`: Tight instead of VVLoose vs electron.
- `--add-higgs`: add the SM H->tautau processes (ggH, qqH, WH, ZH) to the mu+tauh channel. They scale with the tau
  SFs and TES like TTT and VVT, with a 20% cross-section uncertainty (`CMS_htt_higgsXsec`, approximate, from the
  H->tautau measurements).
- `--no-cp`: categories split by PNet decay mode only, without the CP selections, read from
  `shapes/ztt.datacard.m_vis.mt.<era>.vsJet<WP>.vsEle<WP>.noCP.root`.
- `Run3_2024` has one mu->tauh energy scale variation for DM 1 and 2 together (`CMS_scale_mu_1prong1pizero_Run3_2024`)
  and a 1.5% tau energy scale variation for all decay modes, including DM 11.

The SFs and their decomposed uncertainties end up in `outputs/<name>/cmb/` (`tau_sf_DM*_<era>.pdf`,
`tau_SF_strings_dm_binned_*.json`, `split_uncertainties_dmbins*.root`), and the fitted TES in `TauES_dm_*.root`.

## Prefit and postfit plots

From a CMSSW environment (the batch jobs reuse its `CMSSW_BASE`), after the fit step:

```bash
python3 scripts/run_fitplots_condor.py --fit_dir outputs/Run3_2024_PNet_VTight --era Run3_2024
python3 scripts/run_fitplots_condor.py --fit_dir outputs/Run3_2024_PNet_VTight --era Run3_2024 --postfit
```

This submits one job per bin (mt bins 101-519 and mm 0) running `scripts/PostFitShapesCombEras.py` and
`scripts/postFitPlots.py`; the shapes and plots go to `outputs/<name>/prefit/` and `outputs/<name>/postfit/`. Postfit
uses the nominal fit result `cmb/multidimfit.ztt.bestfit.singles.postfit.root`. To plot a single bin locally:

```bash
F=outputs/Run3_2024_PNet_VTight
python3 scripts/PostFitShapesCombEras.py -f $F/cmb/multidimfit.ztt.bestfit.singles.postfit.root:fit_mdf -w $F/cmb/ws.root -d $F/cmb/combined.txt.cmb --output $F/postfit/ztt_mt_303_Run3_2024_postfit.root -b ztt_mt_303_Run3_2024 --postfit
python3 scripts/postFitPlots.py --file $F/postfit/ztt_mt_303_Run3_2024_postfit.root --file_dir ztt_mt_303_Run3_2024 --ratio --ratio_range 0.5,1.5 --mode postfit
```

(drop `--postfit` and use `--mode prefit` for prefit). When all jobs are done, collect the prefit and postfit plots side by
side in one PDF (`outputs/<name>/pre_post_plots.pdf`):

```bash
python3 scripts/postfit_to_latex.py --fit_dir outputs/Run3_2024_PNet_VTight --pnet
```

`--pnet` labels the bins with the PNet decay modes (1xx-5xx = DM 0, 1, 2, 10, 11); without it the HPS numbering
(1xx-4xx = DM 0, 1, 10, 11) is used. Bins xx = 01-09 are the mT < 65 signal region and 11-19 the mT > 70 W control
region, in pT bins 20-25, 25-30, 30-35, 35-40, 40-50, 50-60, 60-80, 80-100, 100-200 GeV.
