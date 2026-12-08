Demographics for subjects in the [[FsTutorial/GroupAnalysis|Group Analysis Tutorial]]. 

<<TableOfContents>>

#  Demographics 

Note that the FreeSurfer subject name is a 3-digit, 0-padded number (eg the name of the 2nd subject is '049').

{{{
No Subject Gender Age
 1  140   Female   18
 2  049   Male     19
 3  141   Female   20
 4  084   Male     21
 5  021   Male     22
 6  093   Female   22
 7  080   Male     23
 8  091   Female   23
 9  040   Female   24
10  017   Male     25
11  138   Female   26
12  106   Male     27
13  108   Male     28
14  092   Male     29
15  124   Female   30
16  129   Female   65
17  103   Female   66
18  130   Male     68
19  039   Female   69
20  123   Female   69
21  095   Female   70
22  067   Male     71
23  004   Male     72
24  133   Female   73
25  097   Male     74
26  073   Male     77
27  149   Male     77
28  045   Female   78
29  136   Female   78
30  144   Male     78
31  032   Male     79
32  131   Female   80
33  145   Male     80
34  111   Female   81
35  102   Female   82
36  074   Male     85
37  114   Female   87
38  008   Female   88
39  128   Male     90
40  099   Female   93
}}}

#  DODS Design Matrix 

[[DodsDoss|DODS]] Design Matrix. One row for each subject above. Four columns: 
  1. Intercept for Females
  1. Intercept for Males
  1. Slope for Females
  1. Slope for Males
If a subject above is a Female, then the first column will be 1, the second will be 0, the 
third will be the subject's age, and the fourth will be 0.
{{{
+1.00000 +0.00000 +18.00000 +0.00000 
+0.00000 +1.00000 +0.00000 +19.00000 
+1.00000 +0.00000 +20.00000 +0.00000 
+0.00000 +1.00000 +0.00000 +21.00000 
+0.00000 +1.00000 +0.00000 +22.00000 
+1.00000 +0.00000 +22.00000 +0.00000 
+0.00000 +1.00000 +0.00000 +23.00000 
+1.00000 +0.00000 +23.00000 +0.00000 
+1.00000 +0.00000 +24.00000 +0.00000 
+0.00000 +1.00000 +0.00000 +25.00000 
+1.00000 +0.00000 +26.00000 +0.00000 
+0.00000 +1.00000 +0.00000 +27.00000 
+0.00000 +1.00000 +0.00000 +28.00000 
+0.00000 +1.00000 +0.00000 +29.00000 
+1.00000 +0.00000 +30.00000 +0.00000 
+1.00000 +0.00000 +65.00000 +0.00000 
+1.00000 +0.00000 +66.00000 +0.00000 
+0.00000 +1.00000 +0.00000 +68.00000 
+1.00000 +0.00000 +69.00000 +0.00000 
+1.00000 +0.00000 +69.00000 +0.00000 
+1.00000 +0.00000 +70.00000 +0.00000 
+0.00000 +1.00000 +0.00000 +71.00000 
+0.00000 +1.00000 +0.00000 +72.00000 
+1.00000 +0.00000 +73.00000 +0.00000 
+0.00000 +1.00000 +0.00000 +74.00000 
+0.00000 +1.00000 +0.00000 +77.00000 
+0.00000 +1.00000 +0.00000 +77.00000 
+1.00000 +0.00000 +78.00000 +0.00000 
+1.00000 +0.00000 +78.00000 +0.00000 
+0.00000 +1.00000 +0.00000 +78.00000 
+0.00000 +1.00000 +0.00000 +79.00000 
+1.00000 +0.00000 +80.00000 +0.00000 
+0.00000 +1.00000 +0.00000 +80.00000 
+1.00000 +0.00000 +81.00000 +0.00000 
+1.00000 +0.00000 +82.00000 +0.00000 
+0.00000 +1.00000 +0.00000 +85.00000 
+1.00000 +0.00000 +87.00000 +0.00000 
+1.00000 +0.00000 +88.00000 +0.00000 
+0.00000 +1.00000 +0.00000 +90.00000 
+1.00000 +0.00000 +93.00000 +0.00000 
}}}

#  DOSS Design Matrix 

[[DodsDoss|DOSS]] Design Matrix. One row for each subject above. Three columns: 
  1. Intercept for Females
  1. Intercept for Males
  1. Slope (Females/Males not distinguished).
If a subject above is a Female, then the first column will be 1, the second will be 0. The 
third will be the subject's age regardless of gender.
{{{
+1.00000 +0.00000 +18.00000 
+0.00000 +1.00000 +19.00000 
+1.00000 +0.00000 +20.00000 
+0.00000 +1.00000 +21.00000 
+0.00000 +1.00000 +22.00000 
+1.00000 +0.00000 +22.00000 
+0.00000 +1.00000 +23.00000 
+1.00000 +0.00000 +23.00000 
+1.00000 +0.00000 +24.00000 
+0.00000 +1.00000 +25.00000 
+1.00000 +0.00000 +26.00000 
+0.00000 +1.00000 +27.00000 
+0.00000 +1.00000 +28.00000 
+0.00000 +1.00000 +29.00000 
+1.00000 +0.00000 +30.00000 
+1.00000 +0.00000 +65.00000 
+1.00000 +0.00000 +66.00000 
+0.00000 +1.00000 +68.00000 
+1.00000 +0.00000 +69.00000 
+1.00000 +0.00000 +69.00000 
+1.00000 +0.00000 +70.00000 
+0.00000 +1.00000 +71.00000 
+0.00000 +1.00000 +72.00000 
+1.00000 +0.00000 +73.00000 
+0.00000 +1.00000 +74.00000 
+0.00000 +1.00000 +77.00000 
+0.00000 +1.00000 +77.00000 
+1.00000 +0.00000 +78.00000 
+1.00000 +0.00000 +78.00000 
+0.00000 +1.00000 +78.00000 
+0.00000 +1.00000 +79.00000 
+1.00000 +0.00000 +80.00000 
+0.00000 +1.00000 +80.00000 
+1.00000 +0.00000 +81.00000 
+1.00000 +0.00000 +82.00000 
+0.00000 +1.00000 +85.00000 
+1.00000 +0.00000 +87.00000 
+1.00000 +0.00000 +88.00000 
+0.00000 +1.00000 +90.00000 
+1.00000 +0.00000 +93.00000 
}}}

#  FSGD File 

This is the [[FsgdFormat| FSGD]] file used to automatically generate the above design matrices.

{{{
GroupDescriptorFile 1
Title GenderAge
MeasurementName thickness
Class genderFemale
Class genderMale
Variables age 
Input 140 genderFemale 18.000000 
Input 049 genderMale 19.000000 
Input 141 genderFemale 20.000000 
Input 084 genderMale 21.000000 
Input 021 genderMale 22.000000 
Input 093 genderFemale 22.000000 
Input 080 genderMale 23.000000 
Input 091 genderFemale 23.000000 
Input 040 genderFemale 24.000000 
Input 017 genderMale 25.000000 
Input 138 genderFemale 26.000000 
Input 106 genderMale 27.000000 
Input 108 genderMale 28.000000 
Input 092 genderMale 29.000000 
Input 124 genderFemale 30.000000 
Input 129 genderFemale 65.000000 
Input 103 genderFemale 66.000000 
Input 130 genderMale 68.000000 
Input 039 genderFemale 69.000000 
Input 123 genderFemale 69.000000 
Input 095 genderFemale 70.000000 
Input 067 genderMale 71.000000 
Input 004 genderMale 72.000000 
Input 133 genderFemale 73.000000 
Input 097 genderMale 74.000000 
Input 073 genderMale 77.000000 
Input 149 genderMale 77.000000 
Input 045 genderFemale 78.000000 
Input 136 genderFemale 78.000000 
Input 144 genderMale 78.000000 
Input 032 genderMale 79.000000 
Input 131 genderFemale 80.000000 
Input 145 genderMale 80.000000 
Input 111 genderFemale 81.000000 
Input 102 genderFemale 82.000000 
Input 074 genderMale 85.000000 
Input 114 genderFemale 87.000000 
Input 008 genderFemale 88.000000 
Input 128 genderMale 90.000000 
Input 099 genderFemale 93.000000 
}}}
