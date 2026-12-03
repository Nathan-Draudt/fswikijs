#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Allen-Institute-Project.aspx
----
<<BR>>
<<BR>>




'''Index''' <<TableOfContents>>
= Data Location =
Data is currently all symlinked here:
{{{
/autofs/space/vault_006/exvivo/rock/4/users/hires/allen
}}}

= Data Collected =
== 7T ==
 *Fetal Specimens:
  *200um multiecho flash; 12 echoes; flips 20, 40, 60, 80
 *8 month old Specimen:
  *200um multiecho flash; 6 echoes; flips 5, 10, 20, 25, 30, 35
 *Adult Specimens:
  *200um multiecho flash; 6 echoes; flips 20, 40, 60, 80

== 3T ==
 *Fetal Specimens:
  *500um multiecho flash; 6 echoes; flips 10, 20, 30, 40, 50, 60
  *500um T2 SPACE
  *400um diffusion; 44 directions
 *Adult & 8 month old Specimens:
  *1mm multiecho flash; 6 echoes; flips 10, 20, 30, 40, 50, 60
  *1mm T2 SPACE
  *900um diffusion; 60 directions

= Best Scans =
== Structural ==
=== 7T ===
19wg_bay5_scan3<<BR>>
21wg_bay5<<BR>>
22wg_bay5_scan3<<BR>>
!AllenAdult01_bay5_scan2 <<BR>>
!AllenAdult02_bay5<<BR>>
Allen_m8_bay5

=== 3T ===
19wg_bay8_scan2<<BR>>
21wg bay6<<BR>>
22wg_bay8_scan2<<BR>>
!AllenAdult01_bay8<<BR>>
!AllenAdult02_bay6_scan3<<BR>>
allen_m8_bay6

== Diffusion ==
19wg_bay8_scan2/diff_2runs<<BR>>
21wg_bay6/diff_400um<<BR>>
22wg_bay8_scan2/diff<<BR>>
!AllenAdult01_bay8/diff/diff_b20000<<BR>>
!AllenAdult02_bay6_scan3/diff_900um
allen_m8_bay6/diff

= Transferring Data to AI =
== For transferring a few files ==
The Allen Institute has set up a WebDAV for transferring data. In order to do this on a Linux, machine you must follow the steps below.

 * Email 'help' and ask them to install the program, cadaver, for you.
 * Open a terminal window and type:
{{{
cadaver http://download.alleninstitute.org:80/go_grant/
}}}
 * Enter username and password. <<BR>>
Hint: To see the list of commands that can be used with cadaver, type ''help'' and hit return.
 * cd to the dir you want to upload data to or use mkdir to creat a directory to cd into.
 * To upload one file, do:
{{{
put /path/to/file.mgz 
}}}
 * To upload many files, do:
{{{
mput /path/to/file1.mgz /path/to/file2.mgz
}}}
 * If it worked the terminal should say something like:
{{{
Progress: [=============================>] 100.0% of 6029827 bytes succeeded.
}}}
  
 * Do 'ls' to make sure the file transferred. To end your session, type ''exit''.
Note: The steps above only work for single files. To upload a directory, follow the steps below.

== For transferring a directory ==
 * Open a terminal and type ''nautilus''. A GUI window for your home directory will open.
 * Go to '''File > Connect to Server''', then enter the following information:
  * Where it says ''Service type'', choose ''WebDAV''
  * Server: download.alleninstitute.org
  * Port: 80
  * Folder: go_grant
  * User Name: go_grant
  * Then choose ''Connect''.
 
This should open a folder called go_grant where you can now drag and drop folders into. To open the GUI version of the directory the data is in so you can drag it into the go_grant folder, go to '''File > Open Location''' and type in the path to the directory where the data is located.

Transfer rate is around 1 hour per 1GB (aka slow).

== Upload Log ==
The following have been transferred to the Allen Institute:
 * 19wg_bay8_scan2 ---> into dir 19wg_3T


= Streaming Data on 7T =

 * Use the 32 Channel Invivo coil (check ahead of time that there are no problems with it)
 * Put brain in coil, superior side down, frontal region towards back of coil, pad well but be careful of putting too much pressure on eye elements of coil
 * Protocol in Fischl --> 32ch_allen_hemi
 * 200V for starting Adjustments
