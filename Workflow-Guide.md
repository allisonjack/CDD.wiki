### Supratentorial subcortical segmentation and shape analysis with FIRST

1. run_first_all

`cat IDs.txt | while read ID [ -n "$ID" ]; do run_first_all -i ${ID}_anat -o $ID; done`

    cat IDs.txt | while read ID [ -n "$ID" ]; do
      run_first_all -i ${ID}_anat -o $ID -s L_Amyg,L_Caud,L_Hipp,L_Thal,R_Amyg,R_Caud,R_Hipp,R_Thal
    done

2. 

