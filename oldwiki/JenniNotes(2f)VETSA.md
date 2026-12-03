#acl VetsaGroup:read,write,delete,revert All:

= VETSA =
''This page is readable only by those in the VetsaGroup.''

<<TableOfContents>>

== Summary ==

The Vietnam Era Twin Study of Aging is an ongoing, multi-site study.  Subjects are tested and scanned at two sites, one in Boston and one in San Diego.  In Boston scans are collected at MGH and the behavioral testing is done at BU.  In San Diego both scans and behavioral testing are collected at UCSD.  

The DICOM data is maintained at UCSD (although it is transfered for a short time to MGH for reconstruction).  Surface reconstructions are done at MGH, and then the finished recons are transfered back to UCSD - copies are kept in both places.  RAW scanner data was initially saved at UCSD, but for space reasons we've terminated RAW data collection.


== People ==

Heidi Thermenos (takes care of IRB)- hthermen '''at''' bidmc.harvard.edu (MGH) <<BR>>
Larry Seidman - lseidman '''at''' bidmc.harvard.edu (MGH)<<BR>>/space/tensor/5/users/kremen/recons

Bill Kremen (PI at UCSD) - wkremen '''at''' ucsd.edu (UCSD)<<BR>>
Michael D. Grant - mdg150 '''at''' bu.edu (BU)<<BR>>
Matt Panizzon (post-doc analyzing data) - mspanizz '''at''' ucsd.edu (UCSD)<<BR>>
Chris Fennema-Notestine (primary responsibility at the MRI center for the data) - Fennema '''at''' ucsd.edu (UCSD)<<BR>>
Michele Perry (used to copy dicoms) - mperry '''at''' ucsd.edu (UCSD)<<BR>>
Robin Jennings (copies dicoms) - rjennings '''at''' ucsd.edu <<BR>>
Alain Koyama (copies dicoms) - akoyama '''at''' ucsd.edu <<BR>>
Carol Franz (co-investigator; data management) cfranz '''at''' ucsd.edu <<BR>>
Tanya Perez, Erica Jiminez (interns)


== FreeSurfer Versions ==

'''Original !FreeSurfer version'''<<BR>>
When the VETSA recons were started in November(ish) of 2004, we were using a frozen version of !FreeSurfer:
{{{
/autofs/space/tensor_005/users/kremen/freesurfer_VETSA
}}}
This version did not include the asegs by default and required the manual edits on every subject.  All the subjects that were processed this way originally are linked here:
{{{
/space/tensor/15/users/vetsa/VETSA-original-recons
}}}
However, these linked recons are no longer the result of the old processing - they have been redone with a newer version.

'''New !FreeSurfer version'''<<BR>>
In March 2006 it was decided to use the newer version to process the remaining VETSA subjects.  The frozen version that was used is:
{{{
/autofs/space/tensor_005/users/kremen/freesurfer_newstream_VETSA
}}}
All the subjects that were processed with this version first are linked to this directory:
{{{
/space/tensor/15/users/vetsa/VETSA-newstream-recons
}}}

'''Current state of version used'''<<BR>>
At the present time every VETSA subject has been rerun with the ''New !FreeSurfer version''.



== Data Locations ==

There are currently 8 partitions with VETSA recons on them:
{{{
/space/tensor/1/users/kremen/recons
/space/tensor/3/users/kremen/recons
/space/tensor/5/users/kremen/recons
/space/tensor/7/users/kremen/recons
/space/tensor/10/users/vetsa/recons
/space/tensor/15/users/vetsa/recons
/space/tensor/16/users/vetsa/recons
/space/tensor/17/users/vetsa/recons
}}}
There are 2 directories that have subjects linked in them:
{{{
/space/tensor/15/users/vetsa/VETSA-newstream-recons
}}}
''This contains all the subjects that were done only once using the new stream of recon-all''

{{{
/space/tensor/15/users/vetsa/VETSA-original-recons
}}}
''This contains links to all of the subjects that were originally done with a much older version of !FreeSurfer.  (although the linked subjects have now been re-run and are NOT different than the other subjects.  The distinction between these two groups was kept for historical purposes).''

== Data Transfer ==

'''Scans collected at MGH'''<<BR>>
Data collection at MGH has been finished at this point.

'''Scans collected at UCSD'''<<BR>>
Once the scan has been collected at UCSD the DICOMs are transfered into the current working VETSA directory and an email is sent to alert Jenni (Allison) of the new data available.  At this time the xfer spreadsheet has been updated with the subject's id number, date of scan, DICOM size and location, as well as any notes from the scan.  These DICOM files will be used to start the recon, and once it is sure that they are no longer needed at MGH they can be removed by Jenni (Allison).

When a recon is fully done, as marked in xfer, Michele will scp that recon to UCSD to keep along with the others.  Recons are kept at both sites - MGH and UCSD.

== Xfer Spreadsheet ==

'''Opening, saving, and removing'''<<BR>>

This spreadsheet was created to manage subject data sizes and location as well as the transfer of data between MGH and UCSD for the VETSA study.
The VETSA data tracking spreadsheet is saved on the MGH server at
{{{
/autofs/space/tensor_001/users/kremen/Spreadsheets
}}}
Each spreadsheet is saved as  xferYYYYMMDD-hhmm.sxc where
YYYYMMDD-hhmm is the year, month, day hour and minute (East coast time) that the file was saved.
Before you edit the file indicate to other users that you are editing the file by creating a new file called xferACTIVE.sxc using
{{{
cp  xferYYYYMMDD-hhmm.sxc xferACTIVE.sxc
}}}
where  xferYYYYMMDD-hhmm.sxc is the '''most recent''' xfer file.
 * ooffice is the command to open Linux's equivalent of Microsoft Office.
 * .sxc is the extension for a spreadsheet.

When you have finished updating the xfer file, save it as
{{{
xferYYYYMMDD-hhmm.sxc
}}}
where YYYYMMDD-hhmm is the year, month, day, hour and minute (east coast time) that the file was saved.

Then, remove xferACTIVE.sxc and any other unneeded files. In order to ensure this data is kept safe please leave the three most recent copies of this document in its permanent home: /space/tensor/1/users/kremen/Spreadsheets.  Also, double check the permissions by typing 
{{{
ls -l <new_filename>  
}}}
This will allow you to see the properties of this file.  You should see -rw-rw-r-- next to your new file.  If you see -rw-r--r-- please type 
{{{
chmod 775 <new_filename> 
}}}
to give the group permission to change this file.

'''Sheets in Xfer'''<<BR>>

There are 4 sheets to the spreadsheet; Instructions, MGH to UCSD, UCSD to MGH and Available Space.  There are tabs at the bottom of the spreadsheet for each sheet.

The '''UCSDtoMGH''' sheet tracks the size and location of dicom data for all subjects scanned at UCSD.  The following information is recorded for each new subject entered:<<BR>>
||SubjectID||the subject ID||
||tensor||tensor number where data is stored||
||Orig sizeUCSD||original size of file at UCSD||
||MGH-size||size of the file after it has been copied to MGH||
||UCSD-MGH sz||the difference between the sizes||
||New Stream Recon Notes||the status of the reconstruction, the method of reconstruction||
||Notes||Additional notes on the data||
Note:  See the '''VETSA recons''' section below.

The '''MGHtoUCSD''' sheet tracks the size and location of dicom data for all subjects scanned at MGH.  The following information is recorded for each new subject entered:<<BR>>
||Subject ID||The subject ID||
||File type||Always 'Dcm'.  (There used to be multiple types.)||
||Date Scanned||Date of scan.||
||Tensor||The tensor on the MGH scanner where the data is saved.||
||Orig sizeMGH||The original size on the MGH server||
||UCSD size||The size of the file at UCSD after unpacking||
||Notes	||Additional notes on the data||
||UCSD-MGH sz||The difference between the file sizes on the 2 servers||
||NewStream Recon Notes||indicates the status of the FreeSurfer reconstruction.||
Note:  See the '''VETSA recons''' section below.

The '''AvailableSpace''' sheet records the space used and remaining on the tensor on which the data is being saved.  
The sheet records the tensor, an indication of the currently preferred directory to which you should scp the data (Allison will tell you if this changes), the amount of space available, the percent of the directory used, the total space used and the total space available.
Aside from the preferred directory, you can get all this information from a single command.
First, go to the preferred directory, for example:
{{{
cd /autofs/space/tensor_016/users/vetsa
}}}
Then us the 'df' command to show the information about the file system on which the files of interest resides:
{{{
df -h .
}}}
The -h option puts the output in human readable terms, so K, M, G, etc.)
The '.' means the current directory, so you get the information for the tensor on which you are currently working.
The output will look something like this:
{{{
Filesystem      Size  Used Avail Use% Mounted on tensor:/local_mount/space/tensor/16
                125G  118G  6.2G  96% /autofs/space/tensor_016
}}}
So, just copy and paste the values into the appropriate cells in the SpaceAvailable sheet.  
Note: The columns are not in the same order on the sheet, so make sure the correct information ends up in the correct cell.

'''VETSA RECONS'''<<BR>>
When a recon is completed, Jenni (Allison) will fill in the 3 cells of notes for the subject.<<BR>>
Done* means the reconstruction is complete, ASEG* means the aseg is complete.  (in this case complete may just mean the process is done running)<<BR>>
Done* and ASEG* (with green highlighting) means that the recon and aseg are complete and have been checked.  <<BR>>
Done* and ASEG* (in bold with green highlighting) and 1 (with green highlighting) ALL in the same row (for the same subject) means that the completed and checked recon has been copied to the UCSD server.  
