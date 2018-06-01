### Supratentorial subcortical segmentation and shape analysis with FIRST

1. run_first_all

Inputs: 
* T1-weighted anatomicals (not skull-stripped).
* Text file listing IDs to run (one per line).

`cat IDs.txt | while read ID || [ -n "$ID" ]; do run_first_all -i ${ID}_anat -o $ID; done`

    cat IDs.txt | while read ID || [ -n "$ID" ]; do
      run_first_all -i ${ID}_anat -o $ID -s L_Amyg,L_Caud,L_Hipp,L_Thal,R_Amyg,R_Caud,R_Hipp,R_Thal
    done

Main outputs:
* ${ID}-${ROI}_first.bvars
* ${ID}_to_std_sub.nii.gz
* ${ID}_all_fast_firstseg.nii

2. Check native space segmentation

`first_roi_slicesdir *_anat.nii.gz *_all_fast_firstseg.nii.gz`

3. Check MNI registration

`slicesdir -p ${FSLDIR}/data/standard/MNI152_T1_1mm.nii.gz *_to_std_sub.nii.gz`

4. Concatenate bvars files

Create a single column text file with a list of IDs to concatenate. Then edit & run `bvars_concat_list.sh`

5. Run first_utils 

Use FSL's GLM setup tool to create your design.mat file. Run `first_utils.sh`

