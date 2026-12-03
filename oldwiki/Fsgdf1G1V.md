[[FsgdExamples|Back to FSGD Examples]]

~+'''One Group, One Covariate'''+~

This models the input as a single line (ie, an intercept and a slope).
factor (eg, Age). Because there is only one group, this will be the
same for both DODS and DOSS.

<<TableOfContents>>

= FSGD File (g1v1.fsgd) =
{{{
GroupDescriptorFile 1
Title OSGM
Class Main
Contrast intercept 1 0
Contrast slope     0 1
Variables Age
Input subject1 Main 30
Input subject2 Main 40
}}}

Nclasses = 1 <<BR>>
Nvariables = 1 <<BR>>

= Regressors =

NregressorsDODS = Nclasses*(Nvariables+1) = 1*(1+1) = 2 <<BR>>
NregressorsDOSS = Nclassesd + Nvariables = 1+1 = 2 <<BR>>
Regressor1: All ones. Codes intercept/mean for Main <<BR>>
Regressor2: age for each subject. Codes age slope for Group 1 <<BR>>

= Contrasts =

The number of columns in each contrast matrix must be the same as the
number of regressors (Nregressors). If there is only one row in the
contrast matrix, then the result will be a t-test and will have a
sign. Reversing the signs in the contrast matrix will only change the
sign of the output, not its magnitude.  If there is more than one row,
the result will be an F-test and will be unsigned.

= mri_glmfit command =

This is an example invocation of mri_glmfit. Depending upon your
application, you may have other options as well.

{{{
mri_glmfit \
  --glmdir g1v1 \
  --y y.mgh \
  --fsgd g1v1.fsgd \
}}}

Above, contrasts were embedded in the FSGD, which is convenient. You can also create contrast files as below.
Note if contrasts are specified in the FSGD file, then you cannot pass them on the command line. It is either 
one or the other

== Contrast 1 (intercept.mtx) ==
Null Hypothesis: is the intercept equal to 0?

{{{
1 0
}}}

This is a t-test with the intercept>0 being positive (red/yellow).

== Contrast 2 (slope.mtx) ==

Null Hypothesis: is the slope equal to 0?

{{{
0 1
}}}

This is a t-test with the slope>0 being positive (red/yellow).

= mri_glmfit command =

This is an example invocation of mri_glmfit. Depending upon your
application, you may have other options as well.

{{{
mri_glmfit \
  --glmdir g1v1 \
  --y y.mgh \
  --fsgd g1v1.fsgd \
  --C intercept.mtx \
  --C slope.mtx
}}}
