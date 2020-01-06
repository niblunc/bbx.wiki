# Preprocessing pipeline outline with references

## BIDS:
    1. Heuristic file  (.py)[https://github.com/niblunc/bbx/blob/master/preprocessing/bids/bbx_heuristic.py]
    2. Run BIDS conversion (.job)[https://github.com/niblunc/bbx/blob/master/preprocessing/bids/bids.job]
    3. SDC `.json` modification (.py)[]   
    4. QC 
        * bids validator ()[]  
        * volume and file count report (.ipynb)[https://github.com/niblunc/bbx/blob/master/preprocessing/bids/bids_notebook.ipynb]  

## fMRIPREP:    
1. Setup parameters  
2. Run batch file (.job)[https://github.com/niblunc/bbx/blob/master/preprocessing/fmriprep/fmriprep.sh]

    3. QC  
        * html report generator & visual inspection    
        * file count report  
    4. Pull and write motion parameter files, `_moco[0-6].tsv`
    5. Pull and write confound spike regressor files, `_confound.txt`   

## Write onsets

## Skull strip functionals

## Feat1  
    1. Generate `design1.fsf` template (.fsf)[] 
    2. Run design1 fsf generator script, by run (.py)[] 
    3. Run batch file (.job)[]
    3. QC   
        * 

## Skipping registration modification (.py)[]  


## Feat2
    1. Generate `design2.fsf` template (.fsf)[] 
    2. Run design2 fsf generator script, by subject(.py)[] 
    3. Run batch file (.job)[]


## Feat3
    1. Generate `design3.fsf` template (.fsf)[] 
    2. Run design3 fsf generator script, by copes (.py)[] 
    3. Run batch file (.job)[]