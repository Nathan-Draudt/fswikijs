#acl LcnGroup:read,write,delete,revert CmetGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Samseg-Testing.aspx
----
<<BR>>
<<BR>>

= Samseg Parameter Tuning   -  Jan 2018 =

== multiResolutionSpecification(2).estimateBiasField ==

When this is switched off, samseg uses the bias field estimated from downsampled data. The current default is '''on (true)'''.

{{attachment:bias_field.png||height=400}}

== absoluteCostPerVoxelDecreaseStopCriterion ==

This is the overall stopping criterion. Decreasing this value will make the method run longer. The current default was '''0.0001''', but should be updated to '''0.0006'''.

{{attachment:stop_criterion.png||height=400}}

== BFGSMaximumMemoryLength ==

The atlas deformation algorithm is using a so-called limited memory BFGS (quasi-Newton) optimizer. This value should be set between 3 and 20. The current default is '''12'''.

{{attachment:BFGS_max.png||height=400}}

== modelSpecifications.K ==

Determines the stiffness of the deformable atlas. The current default was '''0.1''', but should be updated to '''0.15'''.

{{attachment:stiffness.png||height=400}}

== maximumNumberOfDeformationIterations ==

Instead of running the atlas deformation until full convergence for a given set of mixture and bias field parameters, force the atlas deformation to stop after a bit in order to update those other parameters. The good part of this is that we're never aimlessly working with outdated mixture and bias field parameters; the bad part that the L-BFGS optimization (see below) is restarted (loses its memory). The current default is '''20'''.

{{attachment:max_def_iters.png||height=400}}

== mutliResolutionSpecification(2).maximumNumberOfIterations ==

The current default is '''100'''.

{{attachment:max_iters.png||height=400}}
