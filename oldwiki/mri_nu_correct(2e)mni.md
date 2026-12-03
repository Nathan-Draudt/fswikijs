mri_nu_correct.mni uses float internally instead of uchar. It also rescales the output so that the global mean is 
the same as that of the input. These two changes are linked and can be turned off with --no-float.
