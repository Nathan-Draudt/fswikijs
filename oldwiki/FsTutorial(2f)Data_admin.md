#acl LcnGroup:read,write,delete,revert All

This page is written for the the person whose responsibility it is to administrator all things freesurfer and tutorial data related to the course. It describes how and where we package the version of freesurfer we use for the course. How to easily update binaries. How to organize the course data on our file system. And how to easily make updates to the tutorial data set.

<<TableOfContents>>

=== Freesurfer "Tutorial version" ===


The freesurfer course requires a specific version of freesurfer, along with the fsl software package, and the matlab runtime.
A bundle has been created which contains these 3 packages together in a single tarball. Additionally, these bundles also contain a {{{.license}}} file (for ease of installation) and a {{{.bashrc}}} file (to allow for custom configuration).

==== Contents and location ====

The prepackaged bundles of freesurfer, fsl, matlab, .license, .bashrc are stored in the following location:

{{{
  ## Linux version
  /cluster/pubftp/dist/freesurfer/tutorial_packages/centos6/freesurfer-fsl-matlab-Linux-centos6_x86_64-dev.tar.gz

  ## Mac version
  /cluster/pubftp/dist/freesurfer/tutorial_packages/OSX/freesurfer-fsl-matlab-Darwin-OSX-dev.tar.gz
}}}

==== Installation Freesurfer on course laptop ====

Installing Freesurfer on a course laptop is just a matter of copying/downloading the prepackaged tarball referenced above onto the course laptop, and extracting its contents into the nmrclass home directory. 

For example, lets assume we have already downloaded the Freesurfer "Tutorial version" from above into the ~/Downloads directory on the laptop. Than all that need to be not is to extract it via the following command:

{{{  
  ## Extract its contents into the home directory
  $> tar -C ~ -xzvf ~nmrclass/Downloads/freesurfer-fsl-matlab-Linux-centos6_x86_64-dev.tar.gz
}}}

After extracting the freesurfer package into the nmrclass home directory, the last step is to have the {{{.bashrc}}} file in the nmrclass home directory symlink to the {{{.bashrc}}} that comes in the freesurfer package. This provides a powerful way to source freesurfer, set environment variables, and also set other custom configurations like aliases, and command line colors, etc.

{{{
  $> ln -s ~/freesurfer/.bashrc ~/.bashrc
}}}

Once this is done, all future terminal windows should automatically source Freesurfer when opened.

==== Updating binaries ====

In an ideal world, the version of freesurer used for the course would correspond to a public release and wouldn't need any updating until the next version comes out. That however has proven not to be the case. Therefore, a mechanism exists that allows for easy updating of the Freesurfer binaries used for the course. For example, lets assume we want to update the version of {{{bbregister}}} used during the course. The first step is to make a directory with the same name as the contents of the {{{build-stamp.txt}}} (of the version of Freesurfer being used in the course) in the {{{/cluster/pubftp/dist/freesurfer/patches}}} directory:

{{{
  ## Make the directory with the same name as the build-stamp.txt file
  $> cd /cluster/pubftp/dist/freesurfer/patches
  $> mkdir freesurfer-Linux-centos6_x86_64-dev-20160315
  
  ## Copy of any files you want to update (need to keep any directory hierarchy)
  $> cd /cluster/pubftp/dist/freesurfer/patches/freesurfer-Linux-centos6_x86_64-dev-20160315
  $> mkdir bin
  $> cp /usr/local/freesurfer/dev/bin/bbregister bin/bbregister
}}}

Once the new binary has been copied onto the server, a user only needs to run the {{{fs_update}}} command on the laptop to get the updated files:

{{{
  ## Update files
  $> fs_update
  bin/mri_info
     5314384 100%    5.93MB/s    0:00:00 (xfer#1, to-check=0/2)
  Done.
}}}


=== Tutorial Data ===

==== Contents and location ====

The data set for the freesurfer tutorials comes in two forms, a "Lightweight" version and a "Master" version. 

 * The "Lightweight" version (used for the course) contains only the files required to run the commands of the !FreeSurfer tutorial. It has all the required input and output data, but lacks the other files that would normally be present when performing a recon. People who just want a quick easy way to run the commands in the tutorial should download this data set.

 * The "Full" version contains all the files that would normally be present when performing recons. Because of the numerous subjects involved with the tutorials, the full data set is quite large (~60Gigs). People who want to go into more depth than that which is covered in the tutorials should download this data set. 

===== Master Data ("Full") =====
Individual lab members are in charge of making sure that tutorial data sets are complete and run with the latest version of Freesurfer. Once that is done, the data should be tarred up and placed into the following locations:

{{{
  /space/freesurfer/subjects/tutorial/buckner_data.tar.gz
  /space/freesurfer/subjects/tutorial/diffusion_recons.tar.gz
  /space/freesurfer/subjects/tutorial/diffusion_tutorial.tar.gz
  /space/freesurfer/subjects/tutorial/fsfast-functional.tar.gz
  /space/freesurfer/subjects/tutorial/fsfast-tutorial.subjects.tar.gz
  /space/freesurfer/subjects/tutorial/long-tutorial.tar.gz
}}}

To make these data sets available to the public on our ftp server, they should be copied over to the following locations. These are the files users get when they click the link on the [[FsTutorial/Data]] page:

{{{
  /cluster/pubftp/data/buckner_data.tar.gz
  /cluster/pubftp/data/diffusion_recons.tar.gz
  /cluster/pubftp/data/diffusion_tutorial.tar.gz
  /cluster/pubftp/data/fsfast-functional.tar.gz
  /cluster/pubftp/data/fsfast-tutorial.subjects.tar.gz
  /cluster/pubftp/data/long-tutorial.tar.gz
}}}

===== Lightweight Data =====
The lightweight data set is a subset of the Master data set. It was generated via a long, arduous process of determining the minimum files needed to run all the commands of the Freesurfer tutorials. It basically boils down a 60Gig data set to a much more manageable 6Gig data set. The lightweight data set resides in the following directory:

{{{
  /space/freesurfer/subjects/tutorial/tutorial_data.tar.gz
}}}

To make these this data set available to the public on our ftp server, it should be copied to the following location. This is the file users get when they click the link on the [[FsTutorial/Data]] page:

{{{
  /cluster/pubftp/data/tutorial_data.tar.gz
}}}

Additionally, an extracted version of the {{{tutorial_data.tar.gz}}} should exist on the server. This provides an easy means for updating the lightweight tutorial data set during the course and is the location that is rsynced to when users run the {{{fs_tutorial_data}}} script.

{{{
  /cluster/pubftp/data/tutorial_data/buckner_data
  /cluster/pubftp/data/tutorial_data/diffusion_recons
  /cluster/pubftp/data/tutorial_data/diffusion_tutorial
  /cluster/pubftp/data/tutorial_data/fsfast-functional
  /cluster/pubftp/data/tutorial_data/fsfast-tutorial.subjects
  /cluster/pubftp/data/tutorial_data/long-tutorial
}}}

==== Installation tutorial data on course laptop ====

Installing the tutorial data on a course laptop is just a matter of copying/downloading the prepackaged tarball referenced above onto the course laptop, and extracting its contents into the $FREESURFER_HOME/subjects directory.

For example, lets assume we have already downloaded the {{{tutorial_data.tar.gz}}} from above into the ~/Downloads directory on the laptop. Than all that need to be not is to extract it via the following command:

{{{  
  ## Extract its contents into the home directory
  $> tar -C ~/freesurfer/subjects -xzvf ~nmrclass/Downloads/tutorial_data.tar.gz
}}}

==== Updating Lightweight Data ====

In an ideal world, the lightweight tutorial data set required to do the tutorials wouldn't need any updating. However, a means exists so that if a tutorial is changed and  additional files are needed in the lightweight data set, users can easily retrieve them. For example, lets say we want to update the diffusion tutorial, and as a result we need to include {{{diffusion_recons/Diff001/surf/?h.curv}}} in the lightweight data set. The admin would perform the following steps:

{{{

  ## Need to be on machine pinto
  $> ssh pinto

  ## Copy the wanted files from Master location to Lightweight location
  $> cp /space/freesurfer/subjects/tutorial/diffusion_recons/Diff001/surf/?h.curv \
        /cluster/pubftp/data/tutorial_data/diffusion_recons/Diff001/surf/
}}}

Once the new data has been copied onto the server, a user only needs to run the {{{fs_tutorial_data}}} command on the laptop to get the new files. This command will get any missing files, and overwrite any modified files::

{{{
  ## Retrieve any missing files, and overwrite any modified ones.
  $> fs_tutorial_data

  ## Same as above, but also delete any extraneous files. (Completely clean install)
  $> fs_tutorial_data --delete
}}}


'''''Please Note:''''' It is absolutely imperative that any time the Lightweight data set is changed, the {{{/cluster/pubftp/data/tutorial_data.tar.gz}}} bundle be recreated. This is done with the following commands:

{{{
  $> cd /cluster/pubftp/data
  $> tar -czvf tutorial_data.tar.gz tutorial_data
}}}
