## Supratentorial subcortical segmentation and shape analysis with FIRST

### Segment subcortical structures

Inputs: 
* ${ID}_anat.nii.gz (non-skull-stripped T1-weighted anatomicals)
* IDs.txt (Text file listing IDs to run, one per line)

Make sure to have all T1-weighted images you intend to run in the same directory, then run:

    cat IDs.txt | while read ID || [ -n "$ID" ]; do
      run_first_all -i ${ID}_anat -o $ID -s L_Amyg,L_Caud,L_Hipp,R_Amyg,R_Caud,R_Hipp
      run_first_all -i ${ID}_anat -o $ID -s L_Thal,R_Thal
    done   

Main outputs:
* ${ID}-${ROI}_first.bvars
* ${ID}_to_std_sub.nii.gz
* ${ID}_all_fast_firstseg.nii.gz (for non-thalamic)
* ${ID}_all_none_firstseg.nii.gz (for thalamic)

### Check segmentation

In native space:

`first_roi_slicesdir *_anat.nii.gz *_all_fast_firstseg.nii.gz`

`first_roi_slicesdir *_anat.nii.gz *_all_none_firstseg.nii.gz`

Registration to MNI: 

`slicesdir -p ${FSLDIR}/data/standard/MNI152_T1_1mm.nii.gz *_to_std_sub.nii.gz`

To view output:

* slicesdir/index.html


### Create design files

Create a table correctly formatted for input into FSL using R, e.g.: 

    library(tidyverse)

    df <- read_csv("your_data.csv")

    df.ms <- df %>%
      mutate(mprage     = ifelse(scan == "mprage", 1,0),
        scan.type  = scale(mprage, center = TRUE, scale = FALSE),
        CDD        = ifelse(regress.grp == "CDD", 1, 0),
        ASDR       = ifelse(regress.grp == "ASDR", 1, 0),
        ASDcon     = ifelse(regress.grp == "ASDcon" | regress.grp == "LFASD", 1, 0),
        TDcon      = ifelse(regress.grp == "TDcon", 1, 0),
        age.ctr    = scale(scan.age.mos, center = TRUE, scale = FALSE),
        IQ.ctr     = scale(DAS.GCA.SS, center = TRUE, scale = FALSE)) %>%
      select(ID, CDD, ASDR, ASDcon, TDcon, scan.type, age.ctr, IQ.ctr) %>%
      write_csv("design_your_label.csv")

    df.ms %>%
      select(ID) %>%
      write_tsv("IDs_your_label.txt", col_names = FALSE)

Use this table in FSL's GLM setup tool to create design files for your analysis.

Main outputs:

* design_${LABEL}.mat, .grp, .con, & .fts
* IDs_${LABEL}.txt

### Concatenate .bvars files

Inputs:

* $LABEL (a label for your analysis; edit in bvars_concat_list.sh)
* IDs_${LABEL}.txt (a list of the IDs you want to use in the analysis, in same order as design matrix)
* ${ID}-${ROI}_first.bvars

Use `bvars_concat_list.sh` to concatenate the .bvars files for your participants (these contain the mode parameters and the model used for a particular structure).

Main output:

* ${ROI}_${LABEL}.bvars

### Run first_utils 

Inputs:

* design_${LABEL}.mat (Design matrix created using FSL's GLM setup tool)
* ${ROI}_${LABEL}.bvars

Run `first_utils.sh`

Main outputs:

* ${ROI}_${LABEL}_MNI.nii.gz
* ${ROI}_${LABEL}_MNI_mask.nii.gz

### Run randomise

Inputs on server:

* first_randomise.sh
* 