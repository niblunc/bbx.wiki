# Preprocessing pipeline outline with references

Scan Report: [.tsv](https://docs.google.com/spreadsheets/d/1Gs4Z-Gg46MelI9obc5gUV6I1RLePKF3l4kgGzqU0ilo/edit#gid=574273120)  
Scan Notes:  [.ipynb](https://github.com/niblunc/bbx/blob/master/preprocessing/scan_notes.ipynb)  
## BIDS:  
Renci path: `/projects/niblab/bids_projects/Experiments/bbx/bids`
  1. Heuristic file  [.py](https://github.com/niblunc/bbx/blob/master/preprocessing/bids/bbx_heuristic.py)
  2. Run BIDS conversion [.job](https://github.com/niblunc/bbx/blob/master/preprocessing/bids/bids.job)
  3. Modification for SDC [.ipynb](https://github.com/niblunc/bbx/blob/master/preprocessing/bids/sdc_setup.ipynb)   
  4. QC 
      * bids validator  
      * Report [.ipynb](https://github.com/niblunc/bbx/blob/master/preprocessing/bids/bids_notebook.ipynb) 

## FMRIPREP    
Renci path: `/projects/niblab/bids_projects/Experiments/bbx/bids/derivatives/fmriprep`  

  1. Setup parameters  
  2. Run batch file [.job](https://github.com/niblunc/bbx/blob/master/preprocessing/fmriprep/fmriprep.sh)
  3. QC  
      * [Run fsl motion outliers/ generate *_confound.txt files](https://github.com/niblunc/bbx/blob/master/preprocessing/preprocessing.ipynb)
      * [Confound Plots](https://github.com/niblunc/bbx/blob/master/preprocessing/fmriprep/Confound_Plots.ipynb)   
      * [FD notes](https://github.com/niblunc/bbx/blob/master/preprocessing/fmriprep/fd_check.txt) 
      * [Report](https://github.com/niblunc/bbx/blob/master/preprocessing/fmriprep/fmriprep_notebook.ipynb) 

  4. Pull and write motion parameter files, `_moco[0-6].tsv` [.ipynb](https://github.com/niblunc/bbx/blob/master/preprocessing/preprocessing.ipynb)

## Setup onsets

## Skull strip functionals [.ipynb](https://github.com/niblunc/bbx/blob/master/preprocessing/preprocessing.ipynb)

Preprocessed subject directories used for higher analysis held here:  
`/projects/niblab/bids_projects/Experiments/bbx/bids/derivatives`    

## Feat1  
Renci path( by subject, per run):  
`/projects/niblab/bids_projects/Experiments/bbx/bids/derivatives/sub-001/ses-1/func/Analysis/feat1/training_run-1_fsl.feat`  

1. Generate `design1.fsf` template [.fsf](https://github.com/niblunc/bbx/blob/master/preprocessing/feat1/design.fsf) 
2. Run design1 fsf generator script, by run [.ipynb](https://github.com/niblunc/bbx/blob/master/preprocessing/feat1/skipping_registration.ipynb)   
3. Run batch file [.job](https://github.com/niblunc/bbx/blob/master/preprocessing/feat1/feat1.job)


## Skipping registration modification [.ipynb](https://github.com/niblunc/bbx/blob/master/preprocessing/feat1/skipping_registration.ipynb)  


## Feat2  
Renci path (by subject):  
`/projects/niblab/bids_projects/Experiments/bbx/bids/derivatives/sub-001/ses-1/func/Analysis/feat2/sub-001_fsl.gfeat`  

1. Generate `design2.fsf` template [.fsf](https://github.com/niblunc/bbx/blob/master/preprocessing/feat2/design.fsf)  
2. Run design2 fsf generator script, by subject [.ipynb](https://github.com/niblunc/bbx/blob/master/preprocessing/feat2/feat2.ipynb)  
3. Run batch file [.job](https://github.com/niblunc/bbx/blob/master/preprocessing/feat2/feat2.job)


## Feat3  
Renci path: `/projects/niblab/bids_projects/Experiments/bbx/bids/derivatives/analysis/feat3/ses-1`    

1. Generate `design3.fsf` template [.fsf](https://github.com/niblunc/bbx/blob/master/preprocessing/feat3/design3_129.fsf)
2. Run design3 fsf generator script, by copes [.ipynb](https://github.com/niblunc/bbx/blob/master/preprocessing/feat3/feat3.ipynb)
3. Run batch file [.job](https://github.com/niblunc/bbx/blob/master/preprocessing/feat3/feat3.job)