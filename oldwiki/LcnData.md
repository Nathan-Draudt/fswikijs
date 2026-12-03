## page was renamed from FischlData
#acl LcnGroup, SamMehl:admin,read,write,delete,revert
''This page is readable only by those in the LcnGroup.''

<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/LCN-Data.aspx ----
<<BR>>
<<BR>>



<<TableOfContents>>

= Content =
This page contains the locations of data used by LCN. To see (what is most likely an incomplete) list of data used prior to 2011, please refer to the LcnDataArchived wiki.

= Useful Terminal Commands =

== To search within a directory for symlinks to specific server spaces ==

For example, to search within $HIRES for symlinks to the server amaebi, cd into the $HIRES directory and type this command into the terminal:
{{{
find . -maxdepth 2 -type l -lname '*amaebi*' -exec readlink {} \;
}}}

== To list the filesystems and storage spaces available after ssh-ing onto a particular server ==

In this example, we did the following

{{{
>> ssh vault4
}}}

enter user credentials and then run:

{{{
>> df -hl
}}}

Which outputs

{{{
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        24G   14G  9.1G  60% /
devtmpfs         63G     0   63G   0% /dev
tmpfs            63G     0   63G   0% /dev/shm
tmpfs            63G  4.1G   59G   7% /run
tmpfs            63G     0   63G   0% /sys/fs/cgroup
/dev/sda3       512M   16K  512M   1% /boot/efi
/dev/sdb1        19T   18T  244G  99% /local_mount/space/vault/7
/dev/sdb2        19T   16T  2.8T  86% /local_mount/space/vault/8
/dev/sdb3        25T   16T  9.8T  62% /local_mount/space/vault/9
/dev/sdb4        12T   11T  915G  93% /local_mount/space/vault/10
tmpfs            13G     0   13G   0% /run/user/0
tmpfs            13G     0   13G   0% /run/user/3589915
}}}

/local_mount/... shows which storage spaces are available on the current vault4 server.

= A breakdown of available storage spaces on current LCN servers =
A weekly update can be found here: https://surfer.nmr.mgh.harvard.edu/fstest/diskusage/

To request new storage space, fill out this [[https://docs.google.com/forms/d/e/1FAIpQLSfCEHC_gb5o_tXM15Hqgsn7Wep08CxoPn3zTUO2Xd-8LXnymw/viewform?usp=sf_link|Google Form]]

|| Server Name || Storage Space || Mounted Storage Partitions || Summary Notes/users ||
|| Fischl Servers || || || ||
|| lcnsrv01 ||Total visible space is 155 TB ||  || Located at Marlborough Data Center (temp online at 149). Backed up to a WD Backup machine in the Needham Data Center. Customary weekly snapshot mirror backup (with 1 week max retention) ||
||       || 1 TB || /vault/cluster/lcn/  || symlinks for lcn storage spaces ||
||       || 10 TB || /cluster/vxmdata1   || Voxel Morph, Adrian Dalca  ||
||       || 50 TB|| /cluster/exvivo3   || Exvivo Curated Data Storage   ||
||       || 50 TB || /cluster/octdata2  || Oct data, Hui and Caroline  ||
||       || 20 TB|| /cluster/lcnextdata1 || Data sent to LCN, COVID X-rays, Bruce, Adrian ||
||       || 5 TB || /cluster/ccdsdev || Center for Clinical Data Science (CCDS) - COVID X-rays ||
|| nicki || ||  ||  ||
||       || 6.6 TB || /autofs/space/nike_001 || contain samseg work ||
||       || 6.6 TB || /autofs/space/nike_002 || Mirror of nicki_001 ||
|| nike  || ||  || ||
||       || 6.6 TB ||  || FreeSurfer nightly builds, deepsurfer, 94T_exvivo ||
||       || 6.6 TB||  || Mirror of nike_002 ||
|| vault1 || ||  ||  ||
||        || 19 TB || /autofs/space/vault_001 || oct ||
||        || 19 TB || /autofs/space/vault_002 || oct ||
||        || 19 TB || /autofs/space/vault_015 || mirrors /autofs/space/vault_007 ||
||        || 19 TB || /autofs/space/vault_016 || mirrors /autofs/space/vault_008 ||
|| vault2 ||  || ||  ||
||        || 19 TB ||/autofs/space/vault_003 || oct ||
||        || 19 TB ||/autofs/space/vault_004 || oct ||
||        || 19 TB ||/autofs/space/vault_013 || mirrors /autofs/space/vault_021||
||        || 19 TB ||/autofs/space/vault_014 || mirrors /autofs/space/vault_010||
|| vault3 ||  || ||  ||
||        || 19 TB ||/autofs/space/vault_006 || exvivo scans ||
||        || 19 TB ||/autofs/space/vault_005 || oct, ADNI, LETBI, TensorNeuron ||
||        || 19 TB ||/autofs/space/vault_011 || mirrors /autofs/space/vault_003||
||        || 19 TB ||/autofs/space/vault_012 || mirrors /autofs/space/vault_004||
|| vault4 ||  || ||  ||
||        || 19 TB ||/autofs/space/vault_007 || extempo, fhs, andre_hp ||
||        || 19 TB ||/autofs/space/vault_008 || oct ||
||        || 25 TB ||/autofs/space/vault_009 || mirrors /autofs/space/vault_020||
||        || 12 TB ||/autofs/space/vault_010 || corkin||
|| vault5 ||  || ||  ||
||        || 32 TB ||/autofs/space/exvivo || exvivo scans (autofs/space/exvivo2 is actually a directory within this on the same disk)||
|| vault6 ||  || ||  ||
||        || 25 TB ||/autofs/space/vault_020 || a copy of exvivo ||
||        || 25 TB ||/autofs/space/vault_021 || con,hires ||
|| Edlow Servers || || || ||
|| bessel ||  || ||  ||
||        || 11 TB || /autofs/cluster/p41|| HCP, exvivo, allen ||
|| nicc01 ||  || ||  ||
||        || 17 TB || /autofs/space/nicc_001 ||  ||
||        ||  || /autofs/cluster/tract || oasis, vessel ||
|| nicc02 ||  || ||  ||
||        || 24 TB || /autofs/space/nicc_002|| con, hires ||
|| Core Servers ||  || ||  ||
|| coresrv09 || 52 TB || /autofs/cluster/octdata || oct ||
|| coresrv12 || 41 TB || /autofs/cluster/oribivault || processed ex-vivo data ||

= ADNI data =
The most up to date ADNI data is here:<<BR>>
/autofs/space/mreuter/ADNI/download_june2014/ADNI-3T-FS-5.3-Good (cross-sectional)

/autofs/space/mreuter/ADNI/download_june2014/ADNI-3T-FS-5.3-Long (longitudinal)

= Currently available/active spaces =
||'''Location ''' ||'''Used for ''' ||'''Paid by ''' ||'''New location''' ||'''Notes ''' ||
||/cluster/allen ||exvivo Allen Institute data from 2009-2011 || ||all symlinked to /autofs/space/vault_006/exvivo/rock/4/users/hires/allen||
||/cluster/autopsy ||Exvivo Tumor project ||Tumor group funds ||copied to hard drives by tumor group|| ||
||/cluster/con ||so much stuff || ||/autofs/space/vault_021/con|| ||
||/cluster/conalt ||looks empty; was emergency overflow for grant || || || ||
||/cluster/extempo ||for exvivo temporary data storage ||p41? ||/space/vault/7/extempo||discounted at 50% b/c there are no back-ups ||
||/cluster/exvivo ||Exvivo ||fhs || || ||
||/cluster/exvivo2 ||Exvivo TBI ||Edlow & p41 || ||the Hinds V1 stuff in here is not a true duplicate of what is in /cluster/exvivo but is Tong's stuff ||
||/cluster/fhs ||invivo Framingham Heart Study recons ||fhs ||/autofs/space/vault_007/fhs || ||
||/cluster/freesurfer ||distributed builds & tutorials || || || ||
||/cluster/fsclinical ||Clinical data shared by clinicians || ||empty was so not recreated on new RAID|| ||
||/cluster/lcngroup ||shared html, sleep study || ||/space/vault/5/users/lcngroup|| ||
||/cluster/long || || ||/space/mreuter/user/mreuter/long|| ||
||/cluster/mvpa || || ||/eris/sabuncu?|| ||
||/cluster/oct || || ||/space/vault/8/oct    AND /space/vault/4/users/cmagnain/ || ||
||/cluster/p41 ||p41 projects ||p41? || || ||
||/cluster/sleep || || ||/cluster/sleep (on coresrv02)|| ||
||/cluster/tract ||Tractography & FS Development ||Software Tools grant? ||/cluster/tract (on nicc01) except for these folders: ayendiki, kchang, emily which were copied elsewhere|| ||
||/eris/p41p1 ||p41 projects ||p41? ||n/a ||Partners ERIS server (see notes below)||
||/cluster/neuromind ||FCD data from Ellen, Steve and Bill Copen || ||/cluster/neuromind/fischl (on coresrv06 bought by Stufflebeam) ||could be other stuff||


= Breakdown of space on servers by content and user =
== /cluster/tract ==
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||ayendiki ||Human Connectome Project analysis; Huntington Disease longitudinal data ||both projects currently active ||
||brainstem_invivo ||data for 2nd p41; belongs to Bruce & Jon Polimeni; Delete! ||Wei's 7T invivo spine coil data ||
||dara || ||linked to con/9 ||
||emily ||wmsa development; MRA data from Jon || ||
||fischl || || ||
||fsaverage5 || ||linked to Bruce's dev version of fsaverage5 ||
||oasis || || ||
||retired_clusters ||data saved from dijon & meso before they were retired || ||
||shafee ||from Rebecca, to be archived || ||
||struct_func_connectivity ||subject data from 3T & 7T fMRI, high res structurals, & diffusion study 2009-2012 (2.3TB) ||delete 5.1 recons after 5.3 is done; archive dicoms? ||
||vessel ||bay 6/7 data collected for Longitudinal grant by David Salat || ||
||vetsa || || ||
||vestsa-recon || || ||
||walhovd ||temporary data storage for Kristine during her 2013 visit || ||
||hcplifespan ||HCP Lifespan dMRI data from Buckner; 9-10 year olds ||Bruce asked this to be reconned; good quality T1, T2, and resting state fMRI ||
||Pancreas ||MRI and CT data of the pancreatic imaging project ||Used by Iman, Bruce, and Emily Maritato ||


== /cluster/p41 ==
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||Atlas3D-GEMS || || ||
||brainstem || || ||
||christian || || ||
||connectivity_M1area || || ||
||dorit || || ||
||fcd_cmet || || ||
||fischl || || ||
||jean || || ||
||mreuter || || ||
||multiecho || || ||
||project1 || || ||
||rainbow || || ||
||synthesis || || ||
||tensor || || ||
||zeynep ||exvivo amygdala labels; connectome data || ||


== /cluster/lcngroup ==
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||sleep || || ||
||web ||html for exvivo Scan logs ||currently readable by public; subfolders can be set to private ||
|| || || ||
|| || || ||
|| || || ||


== /cluster/long ==
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||lisa ||visitor's fs repository ||can probably be deleted June 2015; check with elisabeth.stuehler@posteo.de and Martin ||
||mreuter || || ||
|| || || ||
|| || || ||


== /cluster/con ==
./1/users/
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||ayendiki || ||empty. delete? ||
||EMF ||Ellison project ||empty. delete? ||
||greve || || ||
||kolasj || || ||
||lilla || || ||
||rudolph || ||empty. delete? ||




./2/users/
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||ADNI_READ_ONLY || || ||




./3/users/
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||EMF ||Ellison project ||Sita said this dir probably redundant, can be deleted. NEED TO CHECK THAT ||
||EMF_reprocessed ||Ellison project || ||
||fischl || || ||
||HD ||old stuff tested for Diana Rosas ||Martin said ok to delete ||
||lzollei || || ||
||mert ||something of Mert's on here is for ADNI 3T longitudinal recons || ||
||ythomas || || ||
||zilles || || ||




./4/users/
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||hires || || ||
||mert || || ||




./5/users/
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||copen || || ||
||EMF ||Ellison project || ||
||mert || || ||




./6/users/
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||hires || || ||
||ythomas || ||Thomas said ok to delete ||




./7/users/
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||ADNI_READ_ONLY || ||Nick said ok to delete ||




./8/users/
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||adni3T || ||Nick said ok to delete ||
||fsaverage_subjs || ||Nick said ok to delete ||
||hires || || ||
||mert || || ||
||mreuter || || ||
||oasis-long || || ||
||ppg || ||Nick said ok to delete ||
||PRECREST || ||Martin said ok to delete ||
||washu || ||Nick said okay to delete ||




./9/users/
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||ADNI || || ||
||adni-fdg || || ||
||aidanc || || ||
||CREST ||old stuff tested for Diana Rosas ||Martin said ok to delete ||
||dara || || ||
||eesmith-2010-12-22 || || ||
||FDG-ADNI-SOURCE || || ||
||greve || || ||
||greve2 || || ||
||mslsc || || ||
||pons4doug || || ||
||ppg.ees.wmsa || || ||
||VCI || || ||




./10/users/
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||kolasj || || ||




= Breakdown of space on machines by content and user =
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||oceanic/2/users/astevens ||fs tutorials ||can be deleted any time ||
||vermis/1, vermis/2 || || Used by Lee  as space to store and share data and code, as well as scratch space for developing in the LCN environment. Contact before deleting ({{{ltirrell[at]nmr}}})  ||
||crash/1, crash/2 ||subhranil, Iman's student || ||
|| || || ||
|| || || ||
|| || || ||
|| || || ||
|| || || ||
|| || || ||
|| || || ||
|| || || ||
|| || || ||
|| || || ||
|| || || ||
|| || || ||


== Breakdown of space on gigantor by content and user ==
||'''Location ''' ||'''Used for ''' ||'''Total disk space'''||'''Notes ''' ||
||/mnt/FSARCHIVE001/users ||con_8_users_hires, EXC010 flip angle 20, I41_lh_160um flip angle 20, EXC004_100um_1of3 || || ||
||/mnt/FSARCHIVE002/users ||I39_rh32chexvivo_150um_1of2 || ||phase stabilization data ||
||/mnt/FSARCHIVE003/users ||I39_rh32chexvivo_150um_1of2; I39_rh_32chexvivo_phasstab_test || ||phase stabilization data; removed from extempo ||
||/mnt/FSARCHIVE004/users ||EXC004_100um_2of3 || ||REMOVED FROM GIGANTOR! is now in small IRB cabinet.  this disk is labeled gigantor1 ||
||/mnt/FSARCHIVE005/users ||EXC004_100um_3of3 || ||REMOVED FROM GIGANTOR! is now in small IRB cabinet.  this disk is labeled gigantor5 ||
||/mnt/FSARCHIVE006/users ||EXC005_raw_diff_data, corkin1_80um_1of2, 2 meas.dat files, FHS incoming data (copy 1 of 2) || || ||
||/mnt/FSARCHIVE007/users ||corkin1_80um_2of2, FHS incoming data (copy 2 of 2) || || ||
||/mnt/FSARCHIVE008 || || 3.6 TB ||Andre's archive disk, 1of2 ||
||/mnt/FSARCHIVE009 || || 3.6 TB ||Andre's archive disk, 2of2.  this disk is labeled gigantor extra 2 ||
||/mnt/FSARCHIVE010 ||I39_rh_32chexvivo_06092017_1of2; I52_hemi_32chexvivo_20190130_2of2 || 3.6 TB || ||
||/mnt/FSARCHIVE011 || || || ||
||/mnt/FSARCHIVE012 || || || ||
||/mnt/FSARCHIVE013 || || || ||
||/mnt/FSARCHIVE014 || || || ||
||/mnt/FSARCHIVE015 || || || ||
||/mnt/FSARCHIVE016 ||Caroline OCT data ||7.2 TB || ||
||/mnt/FSARCHIVE017 || || || ||
||/mnt/FSARCHIVE018 ||koko_011020 raw data || 11 TB || ||
||/mnt/FSARCHIVE019 ||I53_lh_32chexvivo_20190316|| 11 TB || ||



== Breakdown of space on nike by content and user ==
'''/autofs/space/nike_001'''
||'''Location ''' ||'''Used for ''' ||'''Notes ''' ||
||docker || || ||
||nike_nightly_build || || ||
||users/nicks ||testing freesurfer on centos 7 ||no important data stored here ||
||users/tisdall ||testing quantitative imaging sequence ||ask Dylan to move to another space before (if) deleting it ||
||users/zkaufman || || ||
|| || || ||
|| || || ||
|| || || ||
|| || || ||
|| || || ||
|| || || ||




This is a historical list of partitions with exvivo data on them (needs I brain locations still -rock, sound, and tensor).:

{{{
/autofs/space/amaebi_014/users/hires
/autofs/space/amaebi_015/users/hires
/autofs/space/amaebi_017/users/hires
/autofs/space/amaebi_018/users/hires
/autofs/space/amaebi_019/users/hires
/autofs/space/amaebi_020/users/hires
/autofs/space/amaebi_022/users/hires
/autofs/space/amaebi_024/users/hires
/autofs/space/amaebi_025/users/hires
/autofs/space/amaebi_027/users/hires
/autofs/space/tensor_005/users/hires
/autofs/space/tensor_007/users/hires
/autofs/space/tensor_010/users/hires
/autofs/space/tensor_012/users/hires
/autofs/space/tensor_013/users/hires
/autofs/space/tensor_018/users/hires
/autofs/space/tensor_020/users/hires
/autofs/space/tensor_021/users/hires  (12GB left - jean's AD but looks like there are no files there...)
/autofs/space/rainbow_001/users/hires (12GB left - need space for MT3 histo, I26 hp label)
/autofs/space/rainbow_002/users/hires (6.8GB left - need space for MT1 histo)
/autofs/space/rainbow_004/users/hires (8GB left - need space for I29 labels)
/autofs/space/rainbow_007/users/hires (Jean's AD samples)
/autofs/space/rainbow_008/users/hires (11GB left - need space for MT4 histo)
/autofs/space/rainbow_009/users/hires (50GB left - need space for FHSS22 recon; delete I28 101708 since never used?)
/autofs/space/rainbow_016/users/hires (569MB left - delete I29_RT to get 26GB?)
/autofs/space/rainbow_021/users/hires (2.3GB left - needed for HM data; delete bad I29 scan?)
/autofs/space/sake_021/users/hires   (5.9GB - needed for FHS31 label, I29 amyg & hp labels, delete bad I29 scan? )
/autofs/space/tensor_022/users/hires (4.7GB - needed for FHS29-30 recon; NOT ENOUGH ROOM!)
/cluster/con/4/users/hires (8.8GB - need space for FHS31-37 recons)
/cluster/con/6/users/hires (47GB - need space for FHS38-39 recons; delete FHS39 bad?)
/cluster/con/8/users/hires (38GB)
/cluster/exvivo (25TB - need 20TB free at all times for raw data from streamed scans)
}}}
= ERIS spaces =
''Note-'' ERIS is the Partners Research Computing cluster storage servers

The space is now ready at /eris/p41p1.  You can use it from Linux just like any other of your volumes.  However, 'df' will not work to tell you how much space you are using or have left.  You will need to use your ERIS HPC account (same username and password as your Partners one- request an ERISOne account here:https://rc.partners.org/erisone-cluster-account-request. They are not automatically created for all Partners usernames ) to ssh to partners_username@erisone.partners.org and do 'df /data/p41p1' to do that. (Note that the path is /eris/p41p1 when accessing it from the Martinos cluster and /data/p41p1 when accessing it directly on erisone.partners.org) Also eventually you will see four files in /data/indi that are ERIS's account files. The one named usage_report.txt tells you how much is in use.

'''If you want to SMB map on Windows or OSX the space, read the instructions here: '''

http:  //rc.partners.org/kbase?cat_id=47&art_id=312

This uses your ERIS HPC account.  So if you plan to access the space by SMB email help@nmr.mgh.harvard.edu to setup a Partners clone account in the Martinos namespace for you.  This will just make files created over SMB with your ERIS HPC account appear in an 'ls' with your Partners user name (e.g. brf2) instead of showing your Partners UID number. Any other user in your group doing this will need an ERIS HPC account and clone account too.

Also, if you plan over SMB or on the ERIS cluster to use a group other than p41 (e.g. pmb) then we will first need to get ERIS to define that group on the ERIS side.  Right now only p41 and recon are defined. Also fsdev cannot be properly defined as its GID in our system is in conflict with something on theirs.

Over NFS from Linux it does not matter what group you use or if the users have ERIS HPC or Martinos clone accounts. It just works. So you can still use fsdev over NFS.

'''Permissions and directory access:'''

Users may be able to access subdirectories (from /autofs/eris/) which are supposed to be restricted by a UNIX group they are not a part of. This is because of the underlying Panasas ACLs you can only see on  ERIS systems giving all of the parent directory group access no matter what the classic UNIX permissions are.  You can only see this ACL by logging into erisone.partners.org [[http://erisone.partners.org/|<http://erisone.partners.org/>]] and cd'ing to the directory and running:

{{{
[per2@eris1n2 cmet]$ getfattr -d .
# file: .
user.panfs.acl="v2: +uid:0,rwxacdCnNDRWP,I:OICI* +gid:1692,rwxacdCnNDRWP,I:OICI* +pan_gid:1,:none:,I:OICI"
user.panfs.agg_layout_info="RAID-1 replicas=4"
user.panfs.flags="volume_root"
}}}
So basically no matter what you do to the standard UNIX permissions on files and directories, a user in 'p41' group (or 'cmet' in the example above) will always have access.  Therefore, it seems you should set permissions on ERIS instead of the Martinos cluster to be sure that they are correct. The permissions on the Martinos side does not seem to be automatically the same as on the ERIS side. This may need to be clarified more with Paul Raines, Sam Mehl, and hpcsupport.

'''If you can't access /eris/p41p1 (but you should be able to, ie. you have before):'''

Paul Raines said on 3/12/16 "We have seen these issues before and have asked ERIS to try to figure it out.  Generally if you do 'cd ~' followed by 'cd -' which changes dir to your homedir and then changes dir back to the previous dir, it makes it go away for a while". You can also try it in a new terminal, or waiting 20 minutes and trying agian in the same terminal. All 3 have worked for Allison M.

'''To add or remove users from ERIS groups:'''

Users must already have requested an ERISOne account (https://rc.partners.org/erisone-cluster-account-request). /eris/p41p1 is an nmr symlink to the actual drive- /data/p41p1 from ERISone - so we've discovered that we need to add people to both the NMR p41 and ERIS p41 groups.

hpcsupport@partners.org told Allison M. on 3/18/16 that drive administrators should email them to add or remove users from an ERIS group.

there is also a form "User Group and Storage Request" (https://rc.partners.org/erisone-user-group-and-storage-request) to do this... Use this form to

 * create a new user group on the [[https://rc.partners.org/it-services/computational-resources#erisone-linux-cluster|ERISOne Linux cluster]] for your department, lab or project
 * update the list of users in your group
 * request an additional storage folder for your user group
 * update contact or funding information

Support requests for ERIS storage volumes should go to hpcsupport@partners.org (not help@nmr.mgh.harvard.edu )

== Breakdown of space on ERIS servers by content and user ==
=== /eris/p41p1/ ===
||<tablewidth="1063px" tableheight="199px">'''Location''' ||'''Used for''' ||'''Notes''' ||
||I38_lh_32chexvivo_laminar_imaging ||laminar imaging test data set for Bruce ||new R01 possibly getting funded ||
||freesurfer ||testing ERIS recon-all processing speed ||used ERIS computational cluster and storage cluster ||
||!AutoReg ||!AutoRegister project ||!CorticoMetrics project. symlink- data now on /eris/cmet/ ||
||OCT ||OCT project || ||
||PS-OCT ||Polarization sensitive OCT || ||
||ALS ||new ALS project || ||
||ImplicitAtlas ||Iman's [[http://www.nitrc.org/projects/msi-register|mid-space-independent registration]] experiments || ||
||HCP||Human Connectome Project data organized by Bram|| ||

10/13/2020
ERIS administrators emailed us and asked us to move our data (36 terabytes!) off of ERIS and somewhere else because of inactivity. Of course, the reason we haven't been accessing this data is because there were always problems with accessing ERIS (e.g scripts would stop running, etc.). Looking into solutions for storing elsewhere like moving to Gigantor.
