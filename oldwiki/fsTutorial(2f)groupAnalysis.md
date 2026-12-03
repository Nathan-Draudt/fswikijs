[wiki:Self:fsTutorial top] | [wiki:Self:fsTutorial/morphAndRecon previous] | [wiki:Self:fsTutorial/visualization next]


== FreeSurfer Tutorial: Group Analysis (15 minutes of exercises) ==
Assuming that all surface reconstruction has been completed for all subjects in the study, FreeSurfer's mris_glm command can be used to perform inter-subject / group averaging and inference on the cortical surface. Mris_glm models the data as a linear combination of effects related to variables of interest, confounds and errors, and permits statistical inferences to be made about effects of interest in relation to error variance. For group analysis, this technique fits a general linear model (GLM) at each surface vertex to explain the data from all subjects in the study. In this section, a brief overview of linear modeling is presented and [https://surfer.nmr.mgh.harvard.edu/fswiki/mris_5fglm mris_glm] is described for estimating a linear model and testing hypotheses. The modeling overview can be skipped if this material is already familiar. Other software packages have similar types of programs (e.g., FSL's GFEAT).

=== 1.0 Preparing for Group Analysis ===
For group analysis, create an average subject from the surfaces of all the participants in the study. This average will be used as the target surface for group analysis on which the results can be output and viewed. To create this average, use ''make_average_surface'':
{{{
make_average_surface --subjects <subj1> <subj2> ...
}}}

the default behavior of this script is to create a subject in the $SUBJECTS_DIR named 'average'. This behavior can be modified on the command line.  An example of an average surface has been created for you and is saved in:

{{{
$FREESURFER_HOME/subjects/buckner_public_distribution/FsTutorialDataSet/group_analysis_tutorial
}}}

This average subject was created using the subjects found in:

{{{
$FREESURFER_HOME/subjects/buckner_public_distribution/sample_group_study
}}}

=== 2.0 Linear Modeling overview ===
Linear modeling describes the observed data as a linear combination of explanatory factors plus noise, and determines how well that description explains the data being analyzed. 

For group morphometric analysis, the observed data is comprised of a set of surface measures (such as cortical thickness) at each vertex in a surface model, for each subject in the group. This data can be organized as a set of vectors, each associated with a different vertex in the surface model, and containing a surface measurement for every subject in the group at the corresponding vertex. 

First, a linear model must be designed to include all explanatory variables (EVs) that may account for each vector's values. A  simple linear model is given by '''''y'''=a'''*x'''+b+'''e''''', where the observed data '''''y''''' is a one-dimensional vector of surface measures  -- one measurement per subject at a vertex; '''''x''''' is a one-dimensional vector containing a variable, such as age, describing each subject; ''a'' is the parameter estimate (PE) for '''''x''''', for instance the value that a subject's age must be multiplied by to fit the data in '''''y'''''; ''b'' is a constant, and in this example, would correspond to the baseline measurement present in the data; and '''''e''''' is the error in the model fitting. If an additional explanatory variable is added to explain the observed data, the model would be given as '''''y'''=a1*'''x1'''+a2*'''x2'''+b+'''e''''', containing two different model waveforms, ''a1*'''x1''''' and ''a2*'''x2''''', corresponding to two variables, such as age and gender, describing all subjects in the study.  

'''2.1 Estimation overview''' [[BR]]
Once the model is specified, an estimation step follows, in which the model is fit to each vertex's vector separately; no interactions between vertices are taken into account in the examples presented here. This step generates the estimate of the "goodness of fit" of each of the explanatory variables to each vector of surface measurements. Thus if a particular vertex responds strongly to the explanatory variable '''''x1''''', a large value for ''a1'' will be produced by model-fitting; if the data appears unrelated to  '''''x2''''' then ''a2'' will have a very small value.

This kind of linear modeling is commonly expressed in matrix notation, where the the matrix '''''X''''' contains all the explanatory variables (designed effects and confounds) in the model, and the matrix '''''A''''' contains all the PEs. The matrix '''''X''''' is also commonly called the ''design matrix'' and it can be user-specified in FreeSurfer in the form of an FSGD (FreeSurfer Group Descriptor) file, as the exercises below illustrate. Each column of '''''X''''' corresponds to a different explanatory variable (also called a regressor or a covariate). As typically formulated and solved, the estimation step produces a set of estimates of the PEs, which in turn are used in hypothesis testing.

'''2.2 Inference overview''' [[BR]]
Estimates of the PEs can be converted into statistical parametric maps, which are commonly visualized as a color-coded surface overlay. The overlay assigns each vertex a value based on the likelihood that the null hypothesis is false at that vertex. A linear combination of estimates of PEs is used to encode the particular hypothesis of interest. This encoding is accomplished with a user-specified ''contrast vector'', which assigns a contrast weight to each column of the design matrix. A simplest example of a contrast vector that tests the null hypothesis for the explanatory variable associated with the first design matrix column would be[ 1 0 0 0...]. To compute this particular contrast at each vertex, the PE value associated with the first design matrix column at that vertex is divided by the error in its estimate, yielding a t-value. The t-value provides a good measure confidence in the estimate of the PE value, and can be converted into a probability (P) or Z statistic at that vertex via a standard statistical transformation. T, P and Z values all convey the same information about how significantly the observed data is related to a given explanatory variable. 

A t-value map can be produced for each explanatory variable of interest. Each map indicates how strongly vertices on the surface are related to one explanatory variable. Parameter estimates can also be compared to see if one explanatory variable is more strongly related to the data than another. To encode this kind of hypothesis, one PE is subtracted from another using a "contrast" vector such as [1 -1 0 0 ...], a combined standard error is computed, and a new t-map is generated. In a similar fashion, to test for a more complicated collection of effects, a matrix of contrast weights can be specified. A more rigorous description of single and multiple linear regression and GLM, types of analyses, estimation and hypothesis testing is available at [http://www.statsoft.com/textbook/stglm.html http://www.statsoft.com/textbook/stglm.html].

=== 3.0 Using mris_glm for estimating the linear model and hypothesis testing ===

As stated earlier, mris_glm performs inter-subject/group averaging and inference on the surface by fitting a linear model at each vertex. The model consists of subject parameters ('''e.g.''', age, gender, etc). The model is the same across all vertices, though the fit will probably be different at each vertex. To specify the model, a design matrix that represents the GLM must be created. While estimation and inference can be performed in a single call to mris_glm, the tasks can also be separated, which can be much more convenient. 

'''3.1 Using the FreeSurfer Group Descriptor file to create a design matrix''' [[BR]]
The FreeSurfer Group Descriptor File (FSGDF) Format (Version 1) provides a way to describe a group of subjects and their accompanying data. This can include class membership and other continuous variables, for example gender or age. When it exists, the FSGDF is used by mris_glm, tksurfer and tkmedit. The FSGDF is more than just a way to specify the design matrix. It also keeps track of group membership and covariate definitions. This information is then used to help visualize the results. This is not possible when only a design matrix is used.

The design matrix is created from the class and variable information in the FSGD file and from the type of design specified when running mris_glm (''i.e.'', DODS: different offset different slope; or DOSS: different offset same slope). The design matrix will consist of regressors for intercepts and regressors for slopes. Each class will have an intercept regressor. The intercept regressor is a vector  with a 1 for each subject that is a member of the class and 0 otherwise. The slope regressors are handled differently depending upon whether DODS or DOSS is used. For DODS, each class will have a slope regressor for each variable. Like the intercept regressor, the slope regressor for a class will be 0 for subjects not in the class. For subjects in the class, the slope regressor will be the value of the variable. Each
variable will have its own set of regressors. For DOSS, each variable will have a single regressor which will be independent of class. This regressor will just be a vector of the variable values listed in the
FSGD file. For DODS, the total number of regressors will be (Nc+1)*Nv, where Nc is the number of classes and Nv is the number of variables. The first Nc regressors will be the intercepts for each class. The next Nc regressors will be the slopes for each class for the first variable, etc. For DODS, the total number of regressors will be Nc+Nv. The first Nc regressors will be the intercepts for each class. The next Nv regressors will be the slopes for each variable.

'''3.1.1 Formatting the FSGDF and using it with mris_glm''' [[BR]]
The FSGDF format uses tags to identify information, as shown below:

{{{
  Example of a legal file:
  ------------------------- cut here ------------------
  GroupDescriptorFile 1
  Title MyTitle
  Class Class1 plus blue 
  CLASS Class2 circle green
  SomeTag
  Variables             Age  Weight   IQ
  Input subjid1 Class1   10    100   1000		
  Input subjid2 Class2   20    200   2000
  #Input subjid3 Class2   20    200   2000
  DefaultVariable Age
  ------------------------- cut here ------------------
}}}

The FSGDF is specified in the command-line for mris_glm with the following option:
{{{
--fsgd fname <gd2mtx>
}}}
where ''gd2mtx'' is the method by which the group description is converted into a design matrix. Legal values for ''gd2mtx'' are:

 * ''doss'' (different offset, same slope): this will create a design matrix in which each class has its own offset but forces all classes to have the same slope.

 * ''dods'' (different offset, different slope): this value models each class with its own offset and slope.

 * ''none'': this value is used if neither of the previous models work for your particular analysis. Using this value requires that you specify the design matrix manually. 

Notes: 

 * The first line of the file must be "Group``Descriptor``File 1".
 * ''Title'' is not necessary. This will be used for display.
 * ''Class'' only needs the class name, the next two items, if present, will be used in the display.
 * The third input will be treated as a comment, due to the ''#'' at the beginning of the line.
 * ''Default``Variable'' is the default variable for display.
 * ''Some``Tag'' is not a valid tag, so it will be ignored.

General Rules:

 * Tags are NOT case sensitive.
 * Labels are case sensitive.
 * When multiple items appear on a line, they can be separated by any white space (i.e., blank or tab).
 * Any line where # appears as the first non-white space character is treated as a comment (ignored).
 * The ''Variables'' line should appear before the first Input line.
 * All Class lines should appear before the first Input line.
 * Variable label replications are not allowed.
 * Class label replications are not allowed.
 * Subject Id replications are not allowed.
 * If a class label is not used, a warning is printed out.
 * ''Default``Variable'' must be a member of the Variable list.
 * No error is generated if a tag does not match.
 * Empty lines are OK.
 * A class label can optionally be followed by a class marker.
 * A class marker can optionally be followed by a class color.

'''3.1.2 An example FSGDF and design matrices for DODS and DOSS''' [[BR]]
This similar FSGD file has two classes (Nc=2) and three variables (Nv=3):

{{{
------------------------- cut here ------------------
  GroupDescriptorFile 1
  Class Class1
  CLASS Class2
  Variables             Age  Weight   IQ
  Input subjid1a Class1   10    100   1000
  Input subjid1b Class1   15    150   1500
  Input subjid2a Class2   20    200   2000
  Input subjid2b Class2   25    250   2500
  DefaultVariable Age
------------------------- cut here ------------------

}}}

For DODS, the number of regressors is (Nc+1)*Nv=9, and the design
matrix would be:
{{{
1  0  10  0   100   0   1000    0 
1  0  15  0   150   0   1500    0 
0  1  0   20   0   200   0    2000 
0  1  0   25   0   250   0    2500 
}}}

For DOSS, the number of regressors is Nc+Nv=5, and the design
matrix would be:
{{{
1  0  10  100  1000 
1  0  15  150  1500 
0  1  20  200  2000 
0  1  25  250  2500 
}}}


'''3.2 Estimation exercises''' [[BR]]
Consider the following table as an example of a small demographic dataset describing 42 subjects; the table lists subject Id, Age and Gender for each. In the following exercises, an FSGD file will be created to specify a design matrix that examines the relationship between a subject's age and cortical thickness for this dataset; the mris_glm command-line will be constructed to perform the estimation; and the output created from the estimation step will be noted.

attachment:demoTable2.jpg

 * [wiki:Self:fsTutorial/CreateFSGDfile Exercise A. Create an FSGD file using the table above]
 * [wiki:Self:fsTutorial/PerformEstimation Exercise B. Construct command line for mris_glm to perform the estimation] 

'''3.3 Inference exercises''' [[BR]]
Once parameter estimates have been generated, they can be used to determine how significantly any given explanatory variable is related to the data; they can also be compared to see if one explanatory variable is more strongly related to the data than another. The framework for testing specific hypotheses is specified in the form of a contrast vector. For instance, a contrast vector such as [1 0 0 0 ...] is used to examine the strength of the observed effect from the EV in the first design matrix column. Another contrast vector, such as [1 -1 0 0 ...], is used to compare the effects between the first two EVs in the design matrix. In the following examples, specific contrast vectors are formed, and used with mris_glm to compute the corresponding statistical results.
 * [wiki:Self:fsTutorial/CreateContrastVectors Exercise C. Specify contrast vectors to test hypotheses]
 * [wiki:Self:fsTutorial/ComputeContrast Exercise D. Construct command line for mris_glm to compute the contrast]
