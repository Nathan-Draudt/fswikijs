## page was renamed from 700_CentOS_8_RPM_install
== CentOS 8 Freesurfer RPM install ==

Exploring the broad range of yum command line options is beyond the scope of this freesurfer install example.  Note that while a user without sudo/root privileges won't be able to install software with yum, you can always run yum (and rpm) commands without sudo and see what is installed on the system, what packages are available from the online repos, etc.

=== Update yum and rpm ===

Before installing the freesurfer CentOS8 RPM, '''freesurfer-CentOS8-7.0.0-1.x86_64.rpm''', on CentOS8, please update both the installed yum and rpm programs with the following commands.  

The commands to execute are:

{{{
$ sudo yum upgrade dnf
$ sudo yum upgrade rpm
}}}

Answer "y" to the prompt to install the packages for the uprgades.  The output from the start and end of these commands is picture below.  The output on your system may vary depending upon what is already installed.  If there is nothing to upgrade, then yum will report therre is "Nothing to do".

Start of output for upgrading the dnf command,

{{attachment:CentOS8_upgrade_1.png}}

Answer "y" at the prompt. ... End of output for upgrading the dnf command,

{{attachment:CentOS8_upgrade_2.png}}

Start of output for upgrading the rpm command,

{{attachment:CentOS8_upgrade_4.png}}

Answer "y" at the prompt. ... End of output from upgrading the rpm command,

{{attachment:CentOS8_upgrade_5.png}}

If the yum command has not been run in a while, the first thing it will do is update the list of packages available from the online repositories it searches for on the web to provide packages to download and install.  You will likely see output reporting yum is updating the list of available packages from the web site repos.

'''''CentOS8 repo scanning output''''' looks like,

{{attachment:CentOS8_repo_check_2.png}}

- before the command returns showing freesurfer is not installed.

{{{
$ yum list installed | grep -i freesurfer
<... repo scanning output like above - deleted ...>
$
}}}

The result of the above command is nothing was printed out listing an installed freesurfer package and its version number.  Or in the example below, the assumption is that no freesurfer package is currently installed on the system.

We provide a freesurfer *.rpm package for download that is currently not part of an existing Redhat, CentOS or third-party repository. Yum by default assumes a package is available from one of the online package repositories it has been configured to search.  So in response to the most basic command to install a "freesurfer" package, yum will search through every repository it knows about, find nothing, and then give up.

{{{
$ sudo yum install freesurfer
<... repo scanning output like above - deleted ...>
No match for argument freesurfer
Error: Unable to find a match
...  <your output will vary>
$
}}}

The remedy is to provide command line options to tell yum: (1) the package is not signed as it would be in an online repository; (2) the freesurfer rpm package is local to the machine and should not be searched for in an online repository.

{{{
$ sudo yum --nogpgcheck localinstall freesurfer-CentOS8-7.0.0-1.x86_64.rpm
}}}

==== Previewing the install ====

The screen shots below show a partial listing of the packages the yum reported needs to be installed on a specific CentOS 8.1 machine in order for freesurfer to run, i.e., in this case 98 additional packages are required. So depending upon what is already installed on your machine, you may see more or less packages need to be installed, e.g., you may already have the gcc tools installed on your system.

Typing "N" will cancel the install of all software.

{{attachment:CentOS8_1_install_1.png}}

==== Performing the install ====

''Please note - if you already have freesurfer installed as '''/usr/local/freesurfer''', e.g., then it is strongly advised you remove or rename the ./freesurfer directory to be something other than freesurfer under /usr/local.  This is because the rpm installer will install freesurfer under the path with an explicit version identifier as the top level subdirectory '''/usr/local/freesurfer/<package version>'''''

To perform the install answer "y" at the prompt.

The screen shots below shows an excerpt from the end and beginning of the list of packages that yum reports have been installed on the system as part of installing freesurfer.  (Freesurfer was the last or the 98th package installed).

{{attachment:CentOS8_1_install_2.png}}

==== Verifying the install & Setup ====

Now yum should report a freesurfer package has been installed.  Note that freesurfer was installed under '''/usr/local/freesurfer/7.0.0-1''' matching the package revision yum lists installed on the system.  Subsequent freesurfer rpm packages with higher revision numbers will be recognized by yum as upgrades to be installed on the system.

{{attachment:CentOS8_1_verify_1.png}}

Setting the environment follows the standard procedure, exporting the path '''/usr/local/bin/freesurfer/7.0.0-1''' for '''FREESURFER_HOME''' (here using bash or sh).

{{attachment:CentOS8_1_exports.png}}

Finally, a simple test to see if the freeview application can load a volume.

{{attachment:CentOS8_1_test_freeview.png}}
