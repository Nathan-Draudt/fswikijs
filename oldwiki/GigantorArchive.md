#acl LcnGroup, SamMehl:admin,read,write,delete,revert
= Gigantor Wiki =
<<TableOfContents>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT ==
For the most up to date information, please see/add content here: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Gigantor-Archive.aspx

== What You Need to Know About Gigantor ==
 * Gigantor is the aptly named disk farm to archive and is intended to store '''RAW''' data
 * Gigantor IS NOT BACKED UP -- be careful when deleting/transferring data!
 * Disks must be mounted before you can access their data
 * 7 disks can be mounted on at one time
 * Our naming convention for disks that will contain LCN data use the FSARCHIVE###

== How to Put Data on Gigantor ==
=== Step 1: Navigate to gigantor ===
{{{
ssh gigantor
cd /mnt
}}}
=== Step 2: Attach your disk to the disk dock ===
Disks can either be physically in the machine (please see 'Replacing Disks on Gigantor' section) or you may use the disk dock to insert the physical internal hard drives. This latter option is preferred to avoid damaging the fragile disks. Be sure to switch the dock to OFF when unattaching a drive,as well as, when you plug in the new one. Turn the switch back on and then run the following command to tell Gigantor to rescan to find the disk you just plugged in:

NOTE:  all members of fsdev may not have sudo permission to run these  commands.  Contact Lee or the Help Desk if there are any problems with  this.

{{{
sudo /usr/etc/sata_rescan
}}}
=== Step 3: Mount your disk you plan to transfer data onto ===
This will show you what disks the system sees:

{{{
sudo /usr/etc/sata_list
sda [0:0:0:0] 'EFI system partition' ( '     WD-WMAYP0DMJHM5')
sdb [0:0:1:0] 'FSARCHIVE004' ( '            Z1Z6654N')
sdc [0:0:2:0] 'FSARCHIVE001' ( '            Z1Z66HRJ') dm-0
sdd [0:0:3:0] 'FSARCHIVE002' ( '            Z1Z65XPH')
sde [0:0:4:0] 'FSARCHIVE003' ( '            Z1Z65X59')
sdf [0:0:5:0] 'FSARCHIVE005' ( '            Z1Z662Z8')
sdg [0:0:6:0] 'FSARCHIVE006' ( '            Z1Z66NLE')
sdh [0:0:7:0] 'FSARCHIVE007' ( '            Z1Z64WQH')
}}}
 . -- ''The 'dm-0' at the end of the sdc line means it is already mounted.'' --

<<BR>>

{{{
sudo /usr/etc/mountarch disk xxx
}}}
 * this command will mount the disk. Replace "xxx" with your disk's corresponding 3 letter combination to mount.

{{attachment:gig_mount.png}} <<BR>>''So for example, if I wanted to mount FSARCHIVE003, I would run "sudo /usr/etc/mountarchdisk sde"''

=== Step 4: Check Space on Disk ===
cd into your newly mounted disk and check how much available space there is [ df -h . ] This will help you determine if you need to divide your data into separate directories before transferring.

=== Step 5: Divide your Data (if need be) ===
This step is only necessary if you are transferring one case among multiple disks on gigantor (a.k.a. if your raw data is larger than 3.6T)

 * Each disk only holds 3.6T of data and some disks may have other people's data on them, so they might hold even less.
 * If your data is larger than 3.6T, navigate to wherever your data is currently stored (pre-Gigantor), and move .dat files (''in order'') into separate directories, according to how much space is on your chosen disk
 * '''Make sure you add proper naming conventions to the end of your subject's divided directories.''' This will help you stay organized and maintain the order of your raw data files
  * i.e. _1of3, _2of3, _3of3 (or however you decide to divvy up your data)
 * Below is an example of how you can divide your data:

<<BR>><<BR>>__First, I list my raw directory and check how large the data is__

{{{
odin[0]:raw$ ls
I39_rh_32chexvivo_06092017_17_06_09_18_50_44.dat
I39_rh_32chexvivo_06092017_17_06_10_02_47_59.dat
I39_rh_32chexvivo_06092017_17_06_10_03_54_55.dat
I39_rh_32chexvivo_06092017_17_06_10_05_01_50.dat
I39_rh_32chexvivo_06092017_17_06_10_06_08_44.dat
I39_rh_32chexvivo_06092017_17_06_10_07_15_39.dat
I39_rh_32chexvivo_06092017_17_06_10_08_22_34.dat
I39_rh_32chexvivo_06092017_17_06_10_09_29_29.dat
I39_rh_32chexvivo_06092017_17_06_10_10_36_23.dat
I39_rh_32chexvivo_06092017_17_06_10_11_43_17.dat
I39_rh_32chexvivo_06092017_17_06_10_12_50_13.dat
I39_rh_32chexvivo_06092017_17_06_10_13_57_07.dat
I39_rh_32chexvivo_06092017_17_06_10_15_04_01.dat
I39_rh_32chexvivo_06092017_17_06_10_16_10_56.dat
I39_rh_32chexvivo_06092017_17_06_10_17_17_51.dat
I39_rh_32chexvivo_06092017_17_06_10_18_24_46.dat
I39_rh_32chexvivo_06092017_17_06_10_19_31_41.dat
I39_rh_32chexvivo_06092017_17_06_10_20_38_35.dat
I39_rh_32chexvivo_06092017_17_06_10_21_45_30.dat
I39_rh_32chexvivo_06092017_17_06_10_22_52_25.dat

odin[0]:raw$ du -h .
4.0K    ./extra
4.5T    .
}}}
<<BR>> __Then I create "I39_rh_32chexvivo_06092017_1of2" and "I39_rh_32chexvivo_06092017_2of2" within my raw directory__

{{{
mkdir I39_rh_32chexvivo_06092017_1of2 I39_rh_32chexvivo_06092017_2of2
}}}
<<BR>> __Next, I move over .dat files ''in order'' into their respective directories__ {{attachment:dividing_data.png}} <<BR>> Your command line can look something like this:

{{{
mv I39_rh_32chexvivo_06092017_17_06_09_18_50_44.dat I39_rh_32chexvivo_06092017_17_06_10_02_47_59.dat [...] /autofs/space/vault_021/hires/I39_rh_32chexvivo_06092017/raw/I39_rh_32chexvivo_06092017_1of2/

mv I39_rh_32chexvivo_06092017_17_06_10_17_17_51.dat I39_rh_32chexvivo_06092017_17_06_10_18_24_46.dat [...] /autofs/space/vault_021/hires/I39_rh_32chexvivo_06092017/raw/I39_rh_32chexvivo_06092017_2of2/
}}}
 * When using the "mv" command, be sure to give the entire path so that you don't rename or overwrite your .dat file
 * Do this until all of your .dat files are moved into their respective 1of2/2of2 directories
 * The whole point is to create succinct directories that you can then rsync separately onto difference disks
  * So in this case, the "1of2" directory is 3.1T that will go on the FSARCHIVE009 disk and the "2of2" directory is 1.4T onto the FSARCHIVE011 disk.

<<BR>>

=== Step 6: rsync your data over ===
Back on Gigantor, cd into the first disk you are transferring "1of2" into. In this case, I'd be in the main directory of FSARCHIVE009 and I would run:

{{{
rsync -r /the/path/to/where/your/data/currently/is/I39_rh_32chexvivo_06092017_1of2 .
}}}
<<BR>> Then I would mount and cd into FSARCHIVE011 and transfer "2of2" by running:

{{{
rsync -r /the/path/to/where/your/data/currently/is/I39_rh_32chexvivo_06092017_2of2 .
}}}
 * ''Again, these FSARCHIVExxx disks were chosen because they had enough space to fit the respective 1of2/2of2 directories''

<<BR>>

=== Step 7: Document! ===
Make sure you don't skip this step. Update what data you have transferred onto Giganter on this Wiki, the LcnData Wiki, and the archive page (path below) with what data is on which disk

==== Inventory of Data on Gigantor ====
** Updated 05/08/2020 by h. freeman
** Last updated on 12/07/2022 by Nathan Ngo, added some drives for Lilla and Caroline
||<tablewidth="200px">'''Physical location of disk<<BR>>''' ||'''Name of Disk<<BR>>''' ||'''Corresponding Disk Serial #<<BR>>''' ||'''Size<<BR>>''' ||'''Space Left<<BR>>''' ||'''Contents<<BR>>''' ||'''Formatted/         Encrypted?<<BR>>''' ||'''Other Notes<<BR>>''' ||
||<style="text-align:center" |7>physically installed in gigantor<<BR>><<BR>> ||FSARCHIVE003 ||Z1Z65X59 ||3.6TB ||19GB ||I39_rh32chexvivo_150um_2of2<<BR>> SP003_1of8 ||yes|| ||
||FSARCHIVE008 ||WD-WCC132353631 ||3.6TB ||66GB ||Andre's disk: HM <<BR>> SP003_4of8 ||yes|| ||
||FSARCHIVE009 ||WD-WCC13JLYDC5Y ||3.6TB ||30GB ||I52_hemi_32chexvivo_20190130_1of2 <<BR>> SP003_5of8" ||yes|| ||
||FSARCHIVE010 ||WD-WMC130F38W35 ||3.6TB ||7.6GB ||I52_hemi_32chexvivo_20190130_2of2 <<BR>> I39_rh_32chexvivo_06092017_1of2 <<BR>> SP003_6of8" ||yes|| ||
||FSARCHIVE011 ||WD-WCC132269547 ||3.6TB ||202GB ||I39_rh_32chexvivo_06092017_2of2 <<BR>> SP003_2of8 ||yes|| ||
||FSARCHIVE016 ||Z840N714 ||7.2TB ||1.5TB ||cmagnain ||yes|| ||
||FHS 2016 2of2 disk || ||3TB ||???|| ||???||(EXVIVO2003 ???) ||
||<style="text-align:center" |6>in dev's desk drawer ||FSARCHIVE001 ||Z1Z66HRJ ||3.6TB ||199GB ||con_8_users_hires <<BR>> edlow <<BR>> EXC004_100um_082714_1of3 <<BR>> I41_lh_160um_090514 ||yes|| ||
||FSARCHIVE002 ||Z1Z65XPH ||4TB ||1.2TB ||I39_rh32chexvivo_150um_1of2 ||yes|| ||
||FSARCHIVE004 ||Z1Z6654N ||4TB ||FULL ||EXC004_100um_082714_2of3 ||yes|| ||
||FSARCHIVE005 ||Z1Z662Z8 ||4TB ||FULL ||EXC004_100um_082714_3of3 ||yes|| ||
||FSARCHIVE006 ||Z1Z66NLE ||4TB ||53GB ||corkin1_80um_1of2 <<BR>> EXC005_raw_diff_data_meas_MID1019_AdjCoilCorr_FID3376.dat <<BR>> meas_MID1033_dir1_pt5mmiso_b12k_300mTm_FID3390.dat <<BR>> fhs ||yes|| ||
||FSARCHIVE007 ||Z1Z64WQH ||4TB||16GB ||corkin1_80um_2of2 ||yes|| ||
||<style="text-align:center" |9>blank disks (may need to be encrypted)<<BR>><<BR>> ||Barracuda ||Z1E43V74 ||2TB ||2TB || ||no|| ||
||Enterprise-Class ||WMC130F3PF7E ||4TB ||4TB || ||no|| ||
||Andre Replacement 1 ||WMC130F54DR6 ||4TB ||4TB || ||no|| ||
||Andre Replacement 2 ||WMC130F8D0JW ||4TB ||4TB || ||no|| ||
||FSARCHIVE017 ||WCC13E181EUU ||4TB ||4TB || ||no|| ||
||GIGANTOR 0 ||WCC132367287 ||4TB ||4TB || ||no|| ||
||GIGANTOR 1 ||WCC13ECTP6ZJ ||4TB ||4TB || ||no|| ||
||GIGANTOR 6 ||WCC1377LP2SU ||4TB ||4TB || ||no|| ||
||GIGANTOR 7 ||WCC1377LPAKT ||4TB ||4TB || ||no|| ||
||<style="text-align:center" |6>Bruce?? ||Pluto 1 ||6VP4QZNX ||1TB || || ||no|| ||
||Pluto 2 ||S1DBFNVW ||1TB || || ||no|| ||
||Pluto 3 ||WCATR0826187 ||1TB || || ||no|| ||
||Pluto 4 ||WCATR0826114 ||1TB || || ||no|| ||
||Calliou 1 ||A81RXWKE ||120GB || || ||no|| ||
||Calliou 2 ||WMA8C3792824 ||300GB || || ||no|| ||
||<style="text-align:center" |2>Lilla?? ||Destrieux ||WCAZA8026680 ||2TB || || ||no|| ||
||FSARCHIVE020 || No Serial ||12TB ||9.3TB ||Archived files from Semmelweis as well as some data from BCH, DHCP, etc cohorts ||yes|| ||
||<style="text-align:center" |2>Caroline ||FSARCHIVE021 ||No Serial ||12TB ||<1TB || ||yes|| ||
||FSARCHIVE022 || No Serial ||12TB ||454GB ||Archived files from OCT experiments Project_Tumor and Project_Mouseheart ||yes|| ||
||<style="text-align:center" |9>UNKNOWN ||AUTOPSY 1 ||WD-WX71DA4A0847 || || || ||???|| ||
||AUTOPSY 2 ||WD-WX21DC43DLCF || || || ||???|| ||
||AUTOPSY 3 ||WD-WX11DA4DJ91P || || || ||???|| ||
||FSARCHIVE012 ||Z840N3V5 || || || ||??? || ||
||FSARCHIVE013 ||Z840KT7A || || || ||??? || ||
||FSARCHIVE014 ||Z840LSZH || || || ||??? || ||
||FSARCHIVE015 ||VLKKGSSZ || || || ||???|| ||
||HCP || || || || ||???|| ||
||tmp || || || || ||???|| ||




To check which FSARCHIVE's already exist, meaning they've been properly encrypted and formatted, run:

{{{
gigantor[0]:~$ cd /usr/etc/FSARCHIVE/

gigantor[0]:FSARCHIVE$ ll
total 64
drwxr-xr-x 2 root root 4096 Dec 10  2014 1
drwxr-xr-x 2 root root 4096 Jun  6  2016 10
drwxr-xr-x 2 root root 4096 Jun  6  2016 11
drwxr-xr-x 2 root root 4096 Nov  7  2016 12
drwxr-xr-x 2 root root 4096 Jan 12  2017 13
drwxr-xr-x 2 root root 4096 Apr 20  2017 14
drwxr-xr-x 2 root root 4096 Jul 14  2017 15
drwxr-xr-x 2 root root 4096 May  7  2019 16
drwxr-xr-x 2 root root 4096 Dec 10  2014 2
drwxr-xr-x 2 root root 4096 Dec 10  2014 3
drwxr-xr-x 2 root root 4096 Dec 10  2014 4
drwxr-xr-x 2 root root 4096 Dec 16  2014 5
drwxr-xr-x 2 root root 4096 Dec 16  2014 6
drwxr-xr-x 2 root root 4096 Dec 16  2014 7
drwxr-xr-x 2 root root 4096 Mar 29  2016 8
drwxr-xr-x 2 root root 4096 Apr 21  2016 9
}}}
To find out which (physical) disk belongs to which FSARCHIVE (via the physical disk's serial number):

{{{
gigantor[0]:~$ cd /usr/etc/FSARCHIVE/

gigantor[0]:FSARCHIVE$ cd 10

gigantor[0]:10$ ll
total 8
-rw-r--r-- 1 root root 542 Jun  6  2016 diskinfo
-rw-r--r-- 1 root root  38 Jun  6  2016 diskserial

gigantor[0]:10$ cat diskserial
Serial Number '     WD-WMC130F38W35'
}}}
== Shutting down and restarting gigantor ==
The proper way to power down gigantor, is to ssh to it from another machine and run

 . sudo /sbin/poweroff

If you just need to reboot you'd run

 . sudo /sbin/reboot

Most members of group fsdev are authorized to run those commands on gigantor and also the following machines:

 * sudoHost: andromeda
 * sudoHost: atlas
 * sudoHost: avebury
 * sudoHost: crash
 * sudoHost: dharma
 * sudoHost: fishie
 * sudoHost: gigantor
 * sudoHost: hercules
 * sudoHost: kronos
 * sudoHost: mercury
 * sudoHost: minerva
 * sudoHost: monster
 * sudoHost: namic
 * sudoHost: neptune
 * sudoHost: nike
 * sudoHost: oceanic
 * sudoHost: panamint
 * sudoHost: pluto
 * sudoHost: rama
 * sudoHost: sand
 * sudoHost: sangwoo
 * sudoHost: swan
 * sudoHost: terrier
 * sudoHost: tinia
 * sudoHost: titan
 * sudoHost: triassic
 * sudoHost: vermis
 * sudoHost: walleye

To turn gigantor back on, a key is needed to remove the front plate and press the power button.  Ask one of the RAs or Allison for this if necessary. After restarting, the FSARCHIVE disks aren't mounted automatically, and need to be mounted before the data can be accessed.

== Replacing disks on gigantor ==
Disks can be removed from gigantor if one wishes to archive data offline, or have replace a full disk with an empty one to store more data.  These are the instructions to remove a disk while gigantor is still running.  New disks are located in the small IRB cabinet.  Bruce has some extra disks that are read to use.  Contact Lee or the RAs if you have questions.'''NEVER REMOVE DISK [0:0:0:0]! That drive contains the OS'''

Use 'sudo /usr/etc/sata_list' to see what disks the system sees:

To remove a drive while gigantor is still up you first unmount. Make sure you are in the /mnt directory when you run:

{{{
sudo /usr/etc/unmountarchdisk xxx
}}}
then you "unplug" from the SCSI system with

{{{
sudo /usr/etc/sata_unplug 1
}}}
where that "1" is the 3rd number from the [0:0:1:0] in the sata_list output. This third number lines up with the location of where the disk is physically located in gigantor:
||[0:0:0:0] ||[0:0:1:0] ||[0:0:2:0] ||[0:0:3:0] ||
||[0:0:4:0] ||[0:0:5:0] ||[0:0:6:0] ||[0:0:7:0] ||




Remove the disk that you just unplugged.  This is done be pressing the red button, and sliding out the disk housing.  The old disk needs to be unscrewed from the housing. Attach a new disk to the housing and slide it back in place.  Then, run:

{{{
sudo /usr/etc/sata_rescan
sudo /usr/etc/sata_list
}}}
== Formatting & Encrypting a New Disk ==
BE CAREFUL! It is probably best to first run ''''lsblk'''' to verify what disks are actually internal system disks and you should avoid running the following command because the mkarchdisk command can overwrite those disks!

Use the {{{sudo /usr/etc/mountarchdisk}}} command to mount the new disk if it is a previously formatted/encrypted one. Otherwise to format/encrypt a new drive run this command to reformat/encrypt and mount the drive:

{{{
sudo /usr/etc/mkarchdisk xxx SERIES NUMBER GROUP
}}}
 * SERIES & NUMBER make the disk name (i.e. <FSARCHIVE> <20>) and GROUP is the unix permission group (i.e. fsrecon, pmb, seg, etcetera . . .)
 * You need to track what numbers you already used before so you
  . don't make two disks with the same name.
  . Do not add leading zeroes to your drive number. The system interprets the number in octal and leading zeroes will cause your drive to be formatted as a different number in    decimal.

<<BR>> __''DON'T REMOVE THE DISK CONTAINING THE OS, OR GIGANTOR WILL GET ANGRY!!!''' <<BR>> {{attachment:Gigantor_Robot.gif}} '''''__
