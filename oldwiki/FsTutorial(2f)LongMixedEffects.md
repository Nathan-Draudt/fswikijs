[[FsTutorial|top]] | [[FsTutorial/LongitudinalTutorial|Longitudinal Tutorial]]

== Longitudinal Tutorial Mixed Effects Model ==

Our powerfull tools for [[LinearMixedEffectsModels]] allow ROI analysis as well as advanced longitudinal analysis for cortical maps. Here we only discuss how to prepare your data for that analysis. The analysis itself is performed in matlab.

Similar to regular (cross sectional) processing, ROI stats data is contained in stats files (cf. the ROI tutorial). You could, e.g., open the stats text files in each {{{tpN.long.templateID/stats/}}} dir, containing statistics such as volume of subcortical structures or thickness averages for cortical regions. These statistics can be fed into any external statistical packages to run whatever analysis you are interested in. Helpful commands to grab the data from all subjects and time points and create a single table are {{{asegstats2table}}} and {{{aparcstats2table}}}.

For example to create a table with subcoritical ROI's from all subjects and all time points you would run this :

{{{
asegstats2table --qdec-long long.qdec.table.dat --stats aseg.stats --tablefile aseg.table.txt
}}}

This will automatically grab the stats from the longitudinal directories ({{{tpN.long.templateID/stats/}}}) and create a table (rows: subject/time points, columns: structures). Similarly you can use {{{aparcstats2table}}} for surface ROI analysis.

To run [[LinearMixedEffectsModels]] on surface maps, you need to map all the data to a template (usually fsaverage) and smooth the data:
{{{
mris_preproc --qdec-long long.qdec.table.dat --target fsaverage --hemi lh --meas thickness --out lh.thickness.stack.mgh
mri_surf2surf --hemi lh --s fsaverage --sval lh.thickness.stack.mgh --tval lh.thickness.stack.fwhm10.mgh --fwhm-trg 10 --cortex --noreshape
}}}

More details on the following analysis can be found [[LinearMixedEffectsModels|here]].
