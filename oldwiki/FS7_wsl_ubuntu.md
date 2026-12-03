=== Freesurfer on Ubuntu Linux in WSL ===

Please read the latest MS documentation about how to setup WSL (version2 as of this writing) on your Windows machine, [[https://docs.microsoft.com/en-us/windows/wsl/install-win10|MS WSL Dcoumentation]].  Once you are able to bring up a terminal window in WSL's installed version of Ubuntu linux you can proceed to setting up the Freesurfer environment with the commands listed below.  As of this writing, WSL should install Ubuntu 22 Linux and so the setup of the Freesurfer Ubuntu 22 package is described below.

The commands below show how to download, install and setup the freesurfer distribution using its installer package.  We do not support manually installing packages in the WSL Ubuntu Linux image apart from using the provided Freesurfer installer.  Once Freesurfer is installed, you can proceed to setting up a 3rd party X-windows server on the host Windows machine.  Please note that if you do not need to view any brain images, e.g., through Freeview, then there is no need to setup the X-Windows server.

The commands listed below can be cut and pasted into the Linux terminal window.  Some commands set environment variables while others should display the expected output in order to proceed to the next step.  However, you may not be able to debug where something went wrong if you are completely unfamiliar with the Linux "bash" shell syntax and grammar.  If you are having difficulty understanding the commands listed below, then please consider reviewing one of the many Linux command line tutorials found online, e.g.,
<<BR>>
[[https://maker.pro/linux/tutorial/basic-linux-commands-for-beginners|Linux Commands for Beginners]]
<<BR>>
[[https://www.youtube.com/watch?v=cBokz0LTizk|Linux command line tutorial video]]
<<BR>>

'''Launch the WSL application in Windows, wait for Ubuntu linux to boot, and then open a new terminal window in the Ubuntu Linux desktop GUI.  You should see a prompt, e.g., dollar sign in, the terminal window where you can start typing in the commands below (cut and pasting should work).'''
<<BR>>

... go to your "HOME" directory in Linux ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''cd'''
<<BR>><<BR>>
... download the freesurfer installer package ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''wget https://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/7.4.1/freesurfer_ubuntu22-7.4.1_amd64.deb'''
<<BR>>
<download output not shown>
<<BR>><<BR>>
... check the installer file exists ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''ls freesurfer_ubuntu22-7.4.1_amd64.deb'''
<<BR>>
freesurfer_ubuntu22-7.4.1_amd64.deb
<<BR>><<BR>>
... update the package information in Ubuntu linux ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''sudo apt-get update -y'''
<<BR>>
[sudo] password for developer:
<<BR>>
<output from package updates not shown>
<<BR>><<BR>>
... install the freesurfer distribution under the path /usr/local/freesurfer/7.4.1. Anwer "Y" to any prompts ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''sudo apt-get -y install ./freesurfer_ubuntu22-7.4.1_amd64.deb'''
<<BR>>
[sudo] password for developer:
<<BR>>
The following NEW packages will be installed:
<<BR>>
<output from package updates and install of freesurfer not shown - wait for the install to finish and the return to the shell prompt>
<<BR>><<BR>>
... setup the FREESURFER_HOME environment variable.  The 2nd command adds the environment variable settings into your bash shell init file, i.e., .bashrc ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''export FREESURFER_HOME=/usr/local/freesurfer/7.4.1'''
<<BR>>
developer@DESKTOP-LD48TB7:~$ '''echo "export FREESURFER_HOME=/usr/local/freesurfer/7.4.1" >> $HOME/.bashrc'''
<<BR>><<BR>>
... check the Freesurfer release was installed under /usr/local/freesurfer/7.4.1 ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''ls $FREESURFER_HOME'''
<<BR>>
{{attachment:ls_output.png}}
<<BR>><<BR>>
'''If you have an existing licence.txt file from a previous freesurfer registration, you can copy it in to your home directory in Linux.  Otherwise, you need to register an email address and download a license file you can receive at that email destination in order to run freesurfer commands.  Fill out the form [[https://surfer.nmr.mgh.harvard.edu/registration.html|freesurfer registration]] and wait for the license.txt file to be emailed to you.  '''
<<BR>><<BR>>
... go to your home directory ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''cd'''
<<BR>><<BR>>
... then download and/or copy in your license.txt file and verify you can see it with the ls command ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''ls license.txt'''
<<BR>>
license.txt
<<BR>><<BR>>
... set the environment variable FS_LICENSE to point to license.txt ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''echo "export FS_LICENSE=$HOME/license.txt" >> $HOME/.bashrc'''
<<BR>><<BR>>
... set these environment variables for your display ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''echo "export XDG_RUNTIME_DIR=$HOME/.xdg" >> $HOME/.bashrc'''
<<BR>>
developer@DESKTOP-LD48TB7:~$ '''echo "export DISPLAY=:0" >> $HOME/.bashrc'''
<<BR>><<BR>>
... set the Freesurfer environment to be setup when you open a new Linux terminal window  ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''echo "source $FREESURFER_HOME/SetUpFreeSurfer.sh" >> $HOME/.bashrc'''
<<BR>>
<<BR>>
'''Open a new Ubuntu linux terminal window and verify you see the following output showing the Freesurfer environment has been set.  Or you could just logout and log back in to Ubuntu Linux.  If you do not see the output below in the new terminal window, then something went wrong with your environment variable settings above and/or the install of Freesurfer.  You should stop and ask for help if the output is missing.'''
<<BR>>
<<BR>>- - - - - - - -freesurfer-linux-ubuntu22_x86_64-7.4.1-20230614-7eb8460- - - - - - - -
<<BR>>Setting up environment for FreeSurfer/FS-FAST (and FSL)
<<BR>>FREESURFER_HOME   /usr/local/freesurfer/7.4.1/
<<BR>>FSFAST_HOME       /usr/local/freesurfer/7.4.1//fsfast
<<BR>>FSF_OUTPUT_FORMAT nii.gz
<<BR>>SUBJECTS_DIR      /usr/local/freesurfer/7.4.1//subjects
<<BR>>INFO: /home/developer/matlab/startup.m does not exist ... creating
<<BR>>MNI_DIR           /usr/local/freesurfer/7.4.1//mni
<<BR>><<BR>>
'''Setup an X-server running on the Windows host if you plan to run image viewing programs such as Freeview under Linux.  Some notes are provided below for setting up Xming.  Alternately you could try other server applications like Moba Xterm.'''
<<BR>><<BR>>
[[https://surfer.nmr.mgh.harvard.edu/fswiki/FSL_wsl_xming|Xming and setup notes]]
<<BR>>
[[https://mobaxterm.mobatek.net|MobaXterm]]
<<BR>>
[[https://sourceforge.net/projects/vcxsrv|VcxSrv]]
<<BR>><<BR>>
... Once the X-server is running on the Windows host, you should be able to start running freeview commands ...
<<BR>>
... if you see the following error when trying to run freeview ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''freeview'''
<<BR>>
QXcbConnection: Could not connect to display :0
<<BR>>
Could not connect to any X display.
<<BR>><<BR>>
... then try modifying your DISPLAY variable to contain your IP address before the :0 ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''grep nameserver /etc/resolv.conf'''
<<BR>>
nameserver 154.132.1.1
<<BR>>
developer@DESKTOP-LD48TB7:~$ '''export DISPLAY="154.132.1.1:0"'''
<<BR>><<BR>>
... if you have installed and setup Xming as your X-server on the windows host, then edit the Xming X0.hosts file to contain your machines IP address below the entry for localhost ...
<<BR>><<BR>>
... before edit ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''cat /mnt/c/"Program Files (x86)"/Xming/X0.hosts'''
<<BR>>localhost
<<BR>><<BR>>
.. after edit ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''cat /mnt/c/"Program Files (x86)"/Xming/X0.hosts'''
<<BR>>localhost
<<BR>>154.132.1.1
<<BR>><<BR>>
... check DISPLAY matches IP address...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''echo $DISPLAY'''
<<BR>>154.132.1.1:0
<<BR>><<BR>>
... try running freeview again ...
<<BR>><<BR>>
developer@DESKTOP-LD48TB7:~$ '''freeview'''
