## Supratentorial subcortical segmentation and shape analysis with FIRST

### Segment subcortical structures

    cat IDs.txt | while read ID || [ -n "$ID" ]; do
      run_first_all -i ${ID}_anat -o $ID -s L_Amyg,L_Caud,L_Hipp,R_Amyg,R_Caud,R_Hipp
    done

    cat IDs.txt | while read ID || [ -n "$ID" ]; do
      run_first_all -i ${ID}_anat -o $ID -s L_Thal,R_Thal
    done   

Inputs: 
* T1-weighted anatomicals (not skull-stripped).
* Text file listing IDs to run (one per line).

Main outputs:
* ${ID}-${ROI}_first.bvars
* ${ID}_to_std_sub.nii.gz
* ${ID}_all_fast_firstseg.nii

### Check segmentation

In native space:

`first_roi_slicesdir *_anat.nii.gz *_all_fast_firstseg.nii.gz`

Registration to MNI: 

`slicesdir -p ${FSLDIR}/data/standard/MNI152_T1_1mm.nii.gz *_to_std_sub.nii.gz`

### Concatenate bvars files

Create a single column text file with a list of IDs to concatenate. Then edit & run `bvars_concat_list.sh`

### Run first_utils 

Use FSL's GLM setup tool to create your design.mat file. Run `first_utils.sh`

