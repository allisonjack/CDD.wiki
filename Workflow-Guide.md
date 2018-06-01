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

### Concatenate .bvars files

Inputs:

* $LABEL (a label for your analysis; edit in bvars_concat_list.sh)
* IDs_${LABEL}.txt (a list of the IDs you want to use in the analysis, ordered by group)
* ${ID}-${ROI}_first.bvars

Use `bvars_concat_list.sh` to concatenate the .bvars files for your participants (these contain the mode parameters and the model used for a particular structure).

Main output:

* ${ROI}_${LABEL}.bvars

### Run first_utils 

Inputs

* design_${LABEL}.mat (Design matrix created using FSL's GLM setup tool)


Use FSL's GLM setup tool to create your design.mat file. Run `first_utils.sh`

