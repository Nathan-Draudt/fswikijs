Back to: [[https://surfer.nmr.mgh.harvard.edu/fswiki/VirtualCourse|VirtualCourse]]


= FreeSurfer Course Software/Data Installation Instructions =
== Computer Requirements ==
To participate in the course, you will be asked to download & use the course software and data on the computer of your choice. In order to do so successfully, first, make sure that your computer meets the minimum requirements:

 1. Make sure you have enough free space (70GB) on your hard drive or on an external drive for the course software and data. We recommend internal storage if at all possible, as it is often much simpler to set up, but if external is necessary it is doable.
 1. Check you have at least 16GB of Memory/RAM which will allow the software to function properly when run for the purposes of the course. Note: You will need 32 GB in order to run the most recent version of recon all well on your machine, but that is not necessary for the completion of the course, and there are ways to run recon all with only 16GB.
 1. Check you have a minimum of 2 CPUs/cores (to allow the software to function properly when run).
 1. '''ARM-based processors, including M1, M2, M3, and M4 Macs, ''will not work'' with the software (!VirtualBox).''' Intel Mac processors should work fine.
 1. A 3D graphics card with its own graphics memory & accelerated OpenGL drivers will be necessary.
 1. Make sure you have a strong internet connection to participate in the lectures and tutorials fully.
 1. Any computer you use for the course will need to have virtualization turned on in its Bios. For most users this will be turned on by default, but some Windows machines might have it turned off by default (especially custom machines) and some machines with security software installed might not allow this to be turned on at all. Both of these are uncommon, and will become obvious when you try to launch your VM the first time. It is reasonable to assume it is turned on until proven otherwise.

On a Mac, you can check requirements #2-4 by clicking on the Apple icon and choosing "About this Mac".

On Windows you can check requirements by clicking the windows key and typing task manager. There should be a performance tab, where you can click on CPU, memory, graphics card, and disks to get more information on them.

'''Tips:'''

 * The !FreeSurfer team has tested** the download & install on: Windows 10-11, Mac OS 10.14 thru 12.6 with (**using !VirtualBox 7.1.00).
 * If you are struggling with finding enough free space, you can delete the compressed virtual image download (*.7z file) after it is decompressed. That will give you back 16GB.
 * If you need to use an external hard drive, it is strongly recommended to use one that has USB-3.0 or USB-C connection, and you should note that there might be extra security hurdles if you want to launch the VM from external storage, depending on the security settings on your computer.

----

=== Notes about the Download & Install Process ===
The entire download & install process will take approximately '''1 hour''' to complete. <<BR>> The steps in the process are as follows: <<BR>>'''STEP # 1''': Download and Install !VirtualBox (which will be the host for !FreeSurfer and the course tutorial data). <<BR>>'''STEP # 2''': Unzip/decompress the course's provided version of !FreeSurfer & the tutorial data. <<BR>>'''STEP # 3''': Set up !FreeSurfer to work properly on !VirtualBox. <<BR>>'''STEP # 4''': Set up and test the course's tutorial data on !VirtualBox.

Throughout the instructions, you may be asked to download & install a 3rd party software package. These packages and websites have been vetted by the !FreeSurfer team.

If at any time, you are unable to complete these steps due to your machine not meeting requirements or other technical issues, you will likely not be able to complete the course on that device, and should contact the course organizers for assistance or to cancel your course registration.

If you want to skip down to a particular step, use this index of steps:<<BR>>  [[http://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription/Remote_Qualify#DownloadingandInstallingVirtualbox|Downloading & Installing Virtualbox]] <<BR>>  [[http://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription/Remote_Qualify#UnziptheCourseVirtualMachine|Unzip the Course Virtual Machine]] <<BR>> [[http://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription/Remote_Qualify#SettinguptheVirtualMachine|Setting up the Virtual Machine]] <<BR>> [[http://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription/Remote_Qualify#GettingtheTutorialData|Getting the Tutorial Data]] <<BR>>

Okay, let's begin with the first step below!

'''STEP #1'''

== Downloading and Installing Virtualbox ==
The first step in getting ready for the !FreeSurfer Course is downloading !VirtualBox. It is a virtual machine software, able to easily replicate the environment and user interface of another computer (in this case one we will provide to you in step #2 that has !FreeSurfer pre-installed). There are different !VirtualBox download instructions for the different computer platforms: Linux, Windows, and MacOS. These are provided below - choose your adventure!

'''Instructions for different computer platforms:''': <<BR>>  [[http://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription/Remote_Qualify#InstallingonLinux|Installing on Linux]] <<BR>>  [[http://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription/Remote_Qualify#InstallingOnWindows|Installing on Windows]] <<BR>> [[http://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription/Remote_Qualify#InstallingonMac|Installing on Mac]] <<BR>>

=== Installing on Linux ===
Follow instructions [[https://www.virtualbox.org/wiki/Linux_Downloads|here]] to download and install !VirtualBox on a Linux OS host. After completing this step, you are ready for the next step, [[http://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription/Remote_Qualify#UnzipTheCourseVirtualMachine|Unzip the Course Virtual Machine]].

=== Installing On Windows ===
1.1 Navigate to the !VirtualBox website, https://www.virtualbox.org/wiki/Downloads, and download the latest version of !VirtualBox. As of writing this 7.1.00 is the current version and has been tested with our VM successfully. <<BR>> {{attachment:WinInstall1.png||height="403"}}

<<BR>>1.2 Save the installer and wait for the download to finish. <<BR>> {{attachment:WinInstall2.png||height="504"}}

<<BR>>1.3 Locate the installer in the Downloads folder and double click on it to launch it. <<BR>> {{attachment:WinInstall3.png||height="504"}}<<BR>><<BR>> You may have to download C++ Redistributable for Windows during this step, !VirtualBox will let you know if this is needed. Here is the link to the latest downloads: https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170

<<BR>>1.4 Choose to install the default setup/configuration with the default options <<BR>> {{attachment:WinInstall4.png||height="504"}}

<<BR>>1.5 Allow the network connection to be reset and start the installation. <<BR>> {{attachment:WinInstall5.png||height="504"}} <<BR>>You might have to download some Python Dependencies if you don't have them and are using a newer version of !VirtualBox. Click yes to proceed. <<BR>> {{attachment:2024_16_vbox7_NEW_Python_dep_setup_wizard_2.png||height="302"}}

<<BR>>1.6 Allow the installation to progress and complete.  Then click the finish button. <<BR>> {{attachment:WinInstall6.png||height="504"}}

<<BR>>1.7 !VirtualBox should automatically launch and display an empty window (containing no virtual machines). <<BR>> {{attachment:WinInstall7.png||height="504"}}

<<BR>>1.8 You are now ready for the next step, [[http://surfer.nmr.mgh.harvard.edu/fswiki/CourseDescription/Remote_Qualify#UnzipTheCourseVirtualMachine|Unzip the Course Virtual Machine]].

<<BR>>

----

=== Installing on Mac ===
<<BR>>Reminder: Any ARM based computers, including M1, M2, M3 and M4 Macs, will not work with !VirtualBox, or our planned course.

<<BR>>1.1 Navigate to the !VirtualBox website, https://www.virtualbox.org/wiki/Downloads, and download the latest version of !VirtualBox. As of writing this 7.1.00 is the current version and has been tested with our VM successfully. <<BR>> {{attachment:MacInstall1.png||height="352"}}

<<BR>>1.2 Allow downloads from the !VirtualBox web site. <<BR>> {{attachment:MacInstall2.png||height="403"}}

<<BR>>1.3 Open the download archive when it finishes. <<BR>> {{attachment:MacInstall3.png||height="504"}} 

<<BR>>1.4 Double click on the !VirtualBox package installer <<BR>> {{attachment:MacInstall4.png||height="403"}}

<<BR>>1.5 Give the installer permission to run scripts. <<BR>> {{attachment:MacInstall5.png||height="504"}}

<<BR>>1.6 Allow the installer to continue. <<BR>> {{attachment:MacInstall6.png||height="504"}}

<<BR>>1.7 Pick a destination for the !VirtualBox application. The default install location in the Applications folder should be fine (in the photo below, we are saving it to an external disk named “external_BigSur)”. Your hard drive will be named differently, e.g., Macintosh HD, etc. <<BR>> {{attachment:MacInstall7.png||height="504"}}

<<BR>>1.8 Authenticate using your login credentials to allow the installation. <<BR>> {{attachment:MacInstall8.png||height="504"}}

<<BR>>1.9 !VirtualBox will issue a notification that the kernel extension it installed is currently blocked from running. Click OK. If this warning does not pop up for you, you will need to go to your System Preferences (under the Apple icon), then the Security and Privacy settings to follow the instructions in steps 10-11. <<BR>> {{attachment:MacInstall9.png||height="504"}}

<<BR>>1.10 After the notification the install completed, go into the system security and privacy settings and authenticate with your login credentials. <<BR>> {{attachment:MacInstall10.png||height="504"}}

<<BR>>1.11 With the preferences unlocked, select allow to enable the !VirtualBox extension to load. <<BR>> {{attachment:MacInstall11.png||height="504"}}

<<BR>>1.12 You may be prompted to restart the machine in order for the !VirtualBox kernel extension to load and run. If so, select "Restart" when prompted. <<BR>> {{attachment:MacInstall12.png||height="504"}}

<<BR>>1.13 Check the !VirtualBox application appears in the Applications folder (or wherever you saved it). <<BR>> {{attachment:MacInstall13.png||height="403"}}

<<BR>>1.14 You are now ready for the next step below, Unzip the Course Virtual Machine.

<<BR>>

----
'''STEP #2'''

=== Unzip the Course Virtual Machine ===
If you are participating in the Virtual !FreeSurfer course, you will be provided with a link to download the Virtual Machine (VM) "Image" (a virtual computer set-up that will allow you to work with !FreeSurfer and the course data + tutorials). This download will be a zipped/compressed file. The instructions below show you how to unzip/decompress the file.

<<BR>>2.1 Once it is provided by the course organizers, download & locate the compressed VM Image file (FS8-ub22-course.ova.7z).

<<BR>>2.2 In the past both Windows and Mac required third party software to unzip .7z files. Now some Windows computers and some Macs can unzip .7z files simply by right clicking on them and selecting the option to open or uncompress them. However this feature will not work for all participants, so we continue to have two recommended apps to unzip these files if standard opening fails.
<<BR>>If you find yourself needing one, download a app to unzip or decompress the VM Image file. It must be .7z compatible archival software. Below are two that the course staff have used successfully recently.  <<BR>>

 . For Windows,  [[https://www.win-rar.com/start.html?&L=0|Win-RAR]] can be used. Note: There is a free version for 40 days with no payment information necessary that can be used. <<BR>> For Mac, the [[https://macpaw.com/download/the-unarchiver|Unarchiver]] can be used. <<BR>>For Linux, try the package manager programs, e.g., yum, dnf, apt.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

<<BR>>'''This step is only necessary if you experienced problems with the download'''

2.2.1 If your download went smoothly for the FS8-ub22-course.ova.7z file, then you can skip to step 2.3.  If the download was interrupted or paused, the file may be incomplete or corrupted.  You can verify the download is complete with a "checksum" command that outputs a unique string of letters and characters based upon the file size.  The commands below show how to run a checksum command on Windows, MacOS and Linux.  The correct output from the command is '''c504e61f8d29ec9eb01806bcefcc8d1f'''.  The command may take 5-10 minutes to complete.  If you do not get the correct answer, then delete the file, download it again, and verify the checksum.

<<BR>> '''Windows''' - ''Open command prompt or the Windows PowerShell from the Start menu and cd to where you downloaded the file.'' <<BR>> C:\Users\myname> cd Downloads <<BR>> C:\Users\myname\Downloads>  <<BR>> C:\Users\myname\Downloads> '''certutil -hashfile FS8-ub22-course.ova.7z MD5''' <<BR>> MD5 hash of FS8-ub22-course.ova.7z <<BR>> '''c504e61f8d29ec9eb01806bcefcc8d1f''' <<BR>> CertUtil: -hashfile completed successfully.

<<BR>> '''MacOS''' - ''Double click on the Terminal.app application found under /Application/utilities to open a terminal window and cd to where you downloaded the file.'' <<BR>> myname@This-Mac:-> cd <<BR>> myname@This-Mac:-> cd Downloads <<BR>> myname@This-Mac:-> '''md5 FS8-ub22-course.ova.7z''' <<BR>> MD5 (FS8-ub22-course.ova.7z) = '''c504e61f8d29ec9eb01806bcefcc8d1f'''

<<BR>> '''Linux''' - ''Open a terminal window by right clicking on the linux desktop and selecting the entry for "Terminal" and cd to where you downloaded the file.'' <<BR>> myname@machine:~$ cd <<BR>> myname@machine:~$ cd Downloads <<BR>> myname@machine:~$ '''md5sum FS8-ub22-course.ova.7z''' <<BR>> myname@machine:~$ '''c504e61f8d29ec9eb01806bcefcc8d1f'''   FS8-ub22-course.ova.7z

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

<<BR>>2.3 After you have successfully installed or located software to decompress the VM Image file, you will want to use it on the file downloaded in Step #1 of this section. Locate the compressed VM Image file (FS8-ub22-course.ova.7z) and right click on it, choose "Open With", and choose the software you have for decompressing the file. Alternatively, you can potentially open the software first & navigate to the compressed file (i.e. click the "Extract to" button in Win-RAR).  <<BR>> {{attachment:Arch1.png||height="403"}}

<<BR>>2.4 After this completes, there should be another VM Image file which ends with the .ova file extension (FS8-ub22-course.ova). This .ova file is what you will open with !VirtualBox in the next step.

<<BR>>2.5 You are now ready to set up your Virtual Machine using !VirtualBox.

<<BR>>

----
STEP #3

=== Setting up the Virtual Machine ===
<<BR>>3.1 Open the !VirtualBox application. If you just finished installing !VirtualBox for the first time, then you will see no machine images are available to run on the left hand side of the GUI. <<BR>> {{attachment:Img1.1.png||height="201"}} <<BR>><<BR>>Select “Preferences” from the !VirtualBox application pull down menu. <<BR>> {{attachment:Img1.2.png||height="403"}}

<<BR>>3.2 Create a DEFAULT MACHINE FOLDER path/location on an (external or internal) drive where you have at least 30G of free disk space for !VirtualBox to store the virtual machine. In the example below, the path under /Volumes/... was manually created on a different drive than the boot drive in order to enhance performance. External drives w/o a USB 3.0 or faster connection are not recommended. <<BR>> {{attachment:Img2.png||height="504"}}

<<BR>>3.3 An appliance file will be used to create an Ubuntu Linux image to run. From the “File” pull down menu select “Import appliance”. <<BR>> {{attachment:Img3.1.png||height="150"}} <<BR>>Use the “Choose” icon to navigate to the decompressed VM Image file (FS8-ub22-course.ova). The file name in the example below may be different than the one given to you by the course organizers. <<BR>> {{attachment:Img3.2.png||height="252"}}

<<BR>>3.4 Once the path/filename of the appliance file is listed in the “File” field, then select “Continue” or "Next". <<BR>> {{attachment:Img4.png||height="504"}}

<<BR>>3.5 You will be presented with a window showing the current settings for the virtual appliance. Change the entry for “MAC address policy” to be “Generate new MAC addresses for all network adapters”. <<BR>> {{attachment:Img5.png||height="504"}}

<<BR>>3.6 Select “Import” to create the virtual machine. <<BR>> {{attachment:Img6.png||height="504"}}

<<BR>>3.7 Wait for all steps in the import process to finish. <<BR>> {{attachment:Img7.png||height="302"}}

<<BR>>3.8 There should now be an entry for the virtual machine on the left hand side of the GUI with the current virtual machine configuration displayed on the opposite side. <<BR>> {{attachment:Img8.png||height="504"}}

<<BR>>3.9 Start the virtual machine by clicking on the “Start” icon in the !VirtualBox application. <<BR>> {{attachment:Img9.1.png||height="100"}} <<BR>><<BR>>'''Note:''' If you are using a Windows machine and have had an older version of !VirtualBox installed at some point you might get an error here. If so it is likely because old files are interfering with permissions. The solution is simple enough. Download the latest version of the !VirtualBox installer and run it. If it asks you to install do this first and then run it again. If it presents you with the option to uninstall, or if you see the uninstall option the second time you open it after installing, use this option to clear out the old files. Then simply run the installer again and install as normal to have a clean version of !VirtualBox that should not have the same boot error. 

<<BR>>3.10 If the virtual machine fails to boot contact the !FreeSurfer team. Otherwise, click on the user “vboxuser” to log in. Enter the VM login password that was provided to you by the course organizers. <<BR>> {{attachment:Img10.1.2.png||height="504"}}

<<BR>>3.11 A blank desktop should appear after you login. <<BR>> {{attachment:Img11.1.png||height="504"}} <<BR>>If you are experiencing lag and otherwise very poor VM operation on Windows, check the bottom right hand corner of your VM window for a turtle indicator. <<BR>> {{attachment:turtle.png||height="304"}} <<BR>>If your system is running well this turtle is nothing to worry about, but if you are experiencing lag it is likely because of the inefficiencies this turtle indicates. The most common strategy that will resolve this issue in Windows 10 or 11 is to turn off the core isolation feature in Windows security, under the device security menu, and then restart your computer. In more recent updates to Windows where there are more options you will want to turn off specifically the memory integrity option within the Core isolation menu. <<BR>> {{attachment:Core.png||height="504"}} <<BR>>You might also want to consider turning off Hyper V in windows features if you still experience issues after this, as this causes a second level of virtualization that can interfere with !VirtualBox. Here are two resources on how to turn off Hyper V if you experience this issue: https://learn.microsoft.com/en-us/troubleshoot/windows-client/application-management/virtualization-apps-not-work-with-hyper-v and https://forums.virtualbox.org/viewtopic.php?t=99390. If you still experience issues with poor performance, with or without the turtle indicator, feel free to reach out to us for assistance.

<<BR>>3.12 For steps 12-14, we will show you how to change settings and interact with the VM. Some extensions have been installed in the VM to make it easier to work with. These will allow: (1) bi-directional cut and paste between the host machine and the Ubuntu linux window; (2) drag and dropping files between the host machine and the Ubuntu linux window; and (3) resizing the Ubuntu linux window. Change these settings while the VM is running. If they do not work for you, you can still participate in the course (but do let the course organizers know). <<BR>> {{attachment:Img17.1.png||height="126"}} <<BR>>Try selecting a specific “Resize to ...” dimension available in the pull down menu. With Auto-resize set, it works on some hosts to manually resize the Ubuntu linux window by dragging on a corner to enlarge it. But this may not work with some host graphics hardware if the window is re-sized to non-standard dimensions. Re-sizing only takes effect after you login. <<BR>> {{attachment:Img17.2.png||height="403"}}

<<BR>>3.13 To drag and drop files from the host machine into the VM, first single click on the file cabinet icon on the left hand side of the desktop in the Ubuntu linux window. This will open the Ubuntu “Files” application which is the equivalent of the “Finder” (MacOS) or “Explorer” (Windows) in Linux. It will display the files in the home directory for user "developer". <<BR>> {{attachment:Img18.png||height="504"}}

<<BR>>3.14 You can (single click and drag) a file from the host machine, e.g., from MacOS Finder, Windows Explorer) window, into the Files application in the Ubuntu desktop. You will see the name of the file while dragging as the mouse hovers over the Files window. Note that permissions may prevent drag and drop from working on Windows. <<BR>> {{attachment:Img19.1.png||height="252"}} <<BR>>When you release the mouse the file (in the example below, "license.txt") appears in the Files window. In a later step we will explain how to get a license of your own, but drag and drop is not strictly necessary for that step, it is just a good option. <<BR>> {{attachment:Img19.2.png||height="252"}}

<<BR>>3.15 Right click with the mouse on the desktop and select “Open Terminal”. <<BR>> {{attachment:Img11.2.png||height="504"}} <<BR>>A new terminal window should appear with some !FreeSurfer variables set. If there is a warning at the top that indicates there is no !FreeSurfer license feel free to ignore it, as you will be receiving a new license at step 4.5.5 .  In the example image below, no license was found.  <<BR>> {{attachment:Img12.png||height="403"}} <<BR>><<BR>> Note: Right clicking will open the terminal in your Desktop Directory, if you wish to open in your Home Directory you should open the terminal from the logo on the left side of the screen.

<<BR>>3.16 Power off the virtual machine by closing the !VirtualBox Ubuntu window. On Mac OS this is the red circle in upper left hand corner of the window. On Windows this is the X in the upper right hand corner of the window. Check the entry for “Power Off”. You may also use the internal ubuntu power off button if you wish. <<BR>> {{attachment:Img13.png||height="403"}} <<BR>><<BR>>If you experience an error when powering off on Mac, this is a known issue that seems to cause minimal problems, just a power removed shutdown rather than a power off signal. If you experience any issues getting your VM to run after one of these errors please contact the Course Staff, otherwise it is likely not going to cause issues.

<<BR>>3.17 Now that you have verified the VM runs as is “out of the box”, some changes should be made to the VM to better run !FreeSurfer. With the VM still powered off, click on the “Settings” icon as the top of the !VirtualBox window. <<BR>> {{attachment:Img14.1.png||height="80"}} <<BR>><<BR>>Click on the “System” icon to display the amount of RAM or “Base Memory” the VM can use from the host machine. <<BR>> {{attachment:Img14.2.png||height="504"}}

<<BR>>3.18 The VM usually has only ~4GB of RAM “out of the box”. To the right hand side of the slider under the red part of the bar, you see the maximum amount of RAM available to the VM. <<BR>> {{attachment:Img15.1.png||height="252"}} <<BR>>The recommendation is to allocate 8-16GB of RAM to the VM for running !FreeSurfer. If the total RAM listed for your machine is 16GB, then increase the RAM to 8GB before running !FreeSurfer. A rule of thumb is not to allocate more than 1/2 of the available host RAM to the VM. In the example below, the machine shows a total of 32GB of RAM (32,768 MB) and we have moved the slider so that VM can use 8GB (8,192 MB), in the first example, and 12GB (12,241 MB) in the second example. <<BR>> {{attachment:Img15.2.png||height="201"}}
<<BR>><<BR>> If you have 32 GB of RAM or more on your machine and wish to run the fastest version of recon all on your VM you should allocate no less than 16 GB of RAM for peak performance. This is completely elective, and no recon all runs are required for the course, which will have pre-run before and after examples, but if you have the RAM and wish you run some of your own personal data in order to test the system and the much improved !FreeSurfer 8.0 runtimes, 16 GB should be allocated in order to prevent sluggishness or crashes. If you do not have 32 GB you can still run recon all, but not at the fastest speeds without risk of crashing. No actions in the course require more than 8GB of allocated RAM to run smoothly.

<<BR>>3.19 Performance can similarly be improved by increasing the number of CPUs or cores allocated to the VM. Click on the “Processor” tab next to the “Motherboard” tab. The VM has 1 CPU allocated “out of the box”. To the right hand side of the slider under the red part of the bar, you see the maximum amount of CPUs available to the VM. <<BR>> {{attachment:Img16.1.png||height="201"}} <<BR>>The recommendation is to allocate about half of your CPU cores to the VM for running !FreeSurfer. If the total CPU cores available are 2, then allocate 2 CPUs to the VM and try not to run other CPU intensive programs on the host. If you have more than two a rule of thumb is not to allocate more than 1/2 of the available CPU of the host to the VM in order to keep your system running smoothly. The “Execution Cap” is fine as is at 100%.  <<BR>> {{attachment:Img16.2.png||height="252"}}

<<BR>>3.20 There is one more setting we recommend that you change if you experience graphical issues, that being turning 3D Acceleration off in the Display settings by unchecking the box shown bellow. Make sure that the VM is turned off before you make this change. <<BR>> {{attachment:Img20.png||height="302"}} <<BR>> 3D Acceleration can help some programs, however users have encountered bugs, especially on older systems or ones with unusual graphics cards, where 3D acceleration can stall and crash programs running on it. We recommend you turn off this setting if you experience visual bugs such as smearing, 3D images not displaying, or crashes when you try to open !FreeView. If you experience this issue turn off the VM, uncheck the box, and restart.

<<BR>>3.21 Now you are ready to download and set up the Tutorial Data (described in the next section), and test your system's functionality.

<<BR>>

----
'''STEP #4'''

=== Getting the Tutorial Data ===
<<BR>>4.1 Now that the !VirtualBox is installed and the !FreeSurfer !VirtualMachine is properly set up on it, you can add the course tutorial data to the VM. It is at this point that you will need another 14GB of space for the data on the disk where the !VirtualBox resides. If you do not have this, you will need to setup a new copy of the VM on a disk partition or external disk with more space.  Alternately, you can clone your existing VM to another disk partition with more space.  (See the !VirtualBox documentation on how to clone a VM). If you need help with any of these actions, feel free to reach out to the course organizers.

<<BR>>4.2 '''Note:''' Please do not exit the terminal window early durring step 4.2-4.4. Your terminal should look like the terminal you see in 4.4, complete with the tilde and caret symbols at the bottom, if your download is complete and your terminal has finished saving the files.
<<BR>><<BR>>Open a new terminal window (right click and choose "Open Terminal") and type (or copy and paste) the following command into it, then hit Enter:

{{{
setup_tutorial_data
}}}
The download of the tutorial data should begin (indicated by various words scrolling by on the terminal window) and will take 20-30 minutes to complete depending upon your network connection. If you type the wrong thing and want to stop it, holding the Ctrl button and the 'c' button will cancel anything you type or are running.

<<BR>>4.3 See the “eta” estimate to the right hand side of the progress bar for the “estimated time of arrival”. <<BR>> {{attachment:Tut3_new.png||height="504"}}

<<BR>>4.4 Example terminal output is shown below for the completed download of the tutorial data.  Note the archive name, tutorial_data_20240306_2332, may be different if the data has changed. <<BR>> {{attachment:Tut4_new.png||height="604"}}

<<BR>>4.5 Close the current terminal window by clicking on the X in the upper right hand corner of the toolbar. <<BR>> {{attachment:Tut5.1.png||height="65"}} <<BR>><<BR>>Open a new terminal window and check the last line of output is “Environment has been set for tutorial data”. If that phrase is not there, contact the course organizers. <<BR>> {{attachment:Tut5.2.png||height="403"}}

<<BR>>4.5.5 Once you are sure the download and setup of the tutorial data has succeeded, run the "update" command in the tutorial data archive. To do this run the following command in a terminal.

{{{
./tutorial_data/update
}}}
Note: If you experience an error with running the update do not worry. This sometimes happens with the newest version of the VM, and indicates no serious issue. Please move onto the next step if you encounter this issue, it is likely you will be able to complete all the steps and send a success message.

Then run the "ls" command to verify you have a license file.

{{{
ls license.txt
}}}
Stop and ask for help if the update reports failure or you have no license file. The results should appear like the image below if both tests are passed. If the ls command returns no results that means you have no license file, and should request help. <<BR>> {{attachment:Tut5.png||height="101"}}

<<BR>>4.6 You will now run a command to test if your setup can successfully run all the tutorial commands.  The test may take 20-30 minutes on a typical machine so you will need to leave your computer on to complete the test.  You will see 80+ !FreeView commands run and the !FreeView GUI will automatically open and close.  Do not manually close the !FreeView window or interrupt the test. <<BR>><<BR>>Once this test is complete '''do not''' close the terminal until you get a screenshot of the success message that will be the last thing the terminal outputs, as this is how you confirm to the !FreeSurfer team that your machine is ready for the course. <<BR>><<BR>>Type (or copy and paste) the following command into the terminal window:

{{{
test_tutorial_data
}}}
<<BR>> {{attachment:Tut6.png||height="302"}}

<<BR>>4.7 Example test output while running … <<BR>> {{attachment:Tut7.png||height="504"}}

<<BR>>4.8 Check the test ends by displaying “SUCCESS”. Take a screenshot of the terminal window with the SUCCESS message & date to send to the course organizers ( fscourse@mgb.org ) and confirm your computer works with the installation.  If you do not get the SUCCESS message, e.g., the test exits prematurely or exits with an error, then reach out to the !FreeSurfer team ( fscourse@mgb.org ) with information on what messages you saw and the type of computer you are using. If you see some errors in the output of the script this is normal, what is important is that you receive the success message.  Successful output for the end of the test is shown below. <<BR>> {{attachment:Tut8.png||height="504"}}

<<BR>>4.9 Lastly, run the setup_tutorial_data command again to reset the tutorial data to a clean state (with no commands run on it):

{{{
setup_tutorial_data
}}}
When the command finishes you should be able to run the tutorial commands from scratch during the course tutorials.  Make sure any new terminal windows opened report “Environment has been set for tutorial data””.  <<BR>> {{attachment:Tut9.png||height="302"}}

##<<BR>>4.10Depending on the course, you might be asked to show the course organizers the details of your system test, fortunately this is quite easy. If you go to your home folder by clicking on the file manager icon, click on the tutorial_data_20211231_2058 folder (the numbers might be different, but the folder should exist in home, the log file will not be in the tutorial_data folder) and then you can find the file called log.1. This file saved the results of your successful test can can be emailed or otherwise sent to us if we need more information about how it ran on your computer.
##<<BR>>{{attachment:Tut10.png||height="302"}}
You are now prepared for the course!
