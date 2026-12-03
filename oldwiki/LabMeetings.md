#acl LcnGroup:read,write,delete,revert All:
''This page is readable only by those in the LcnGroup.''

= Lab Meetings =
=== May 2, 2012 ===
MTL resub
 1. put OCT in
   * use anatomical borders we can't see in MR; use rest of temporal lobe we didn't do for the MTL grant
   * use OCT data that shows layers (Jean suggested using pyramidal cells to make it jazzier)
   * Jean will look through what Caroline sent her
   * schedule the histo
   * we don't need diffusion at 4.7 anymore

FS Course
 1. Nick and Allison felt like it would be more manageable to have 50 students instead of 60
 1. Doug suggested buying more laptops instead of having people bring their own
 1. Allison will email the course interest list and see who wants off the list (who doesn't want to take future courses)
 1. In June, Allison will poll the fs maling list to see how many people are interested in an October course (4th week of October)

!FreeSurfer Development
 1. Use the FS issues database to report bugs or request features now that Krish is gone (Nick can't keep up with the emails). You can do this [[http://hima:3000/reports/issue_report/freesurfer|here]].
 1. Nick wants to release 5.2 soon (May/June) so nothing big can go in for this release
  *5.3 will be released a few months later
 1. What needs to go into 5.2:
   *GEMS - Koen needs to set up tests
   *freeview - copy from dev & make sure all necessary features are in there
   *CVS - target atlas needed; waiting to hear back from Cait but Lilla will work on the atlas in parallel
   *Lateral hemi stuff - Doug has to check what should be taken from dev and put in stable
   *glmfit - there are changes Doug needs to make to this
   *cubic spline - put the code in stable but do not make it the default until it is fully tested; Doug says we have to test it until we break it on all sorts of data
   *Tracula - AY has fixed bedpost issue; patch needs to go in 5.2
   *OpenMP - put in stable (some algorithms can run on machines with multiple processors)
   *Longitudinal - Martin has scripts he wants to put in
   *Mac versions - won't happen for 5.2
     *Could Children's guys work on it? Lilla says they use Ubuntu
     *Martin wants to know if there is a list of whatt needs to be done that can be shared in case there are some people who can work on it in their spare time. Nick said it is basically the tcl libraries.
     *Nick said more people download the mac freesurfer version than the linux version
   *freeview - make a plan to go through the tutorials and see what needs to be added to freeview for them to work in that GUI
     *no cutting, no histogram in tksurfer, no tkregister2 (Ruopeng suggested porting it to qt)
     *Bruce would like to keep tksurfer around for things he may need to rerun from old grants, etc. but it won't be publicly available


=== January 25, 2012 ===
!FreeSurfer course - April 2,3,4
 1. Open registration for 60 people
 1. 6 local people to bring their laptops; need incentive
 1. Nick waiting on servers to arrive to be able to do installs on all the laptops more easily
 1. May need more volunteers for such a large class
 1. Check ethernet connections work in new room D1 in building 114
  * check bandwidth but maybe won't matter with new set up; have fall back plan of putting them on the macmini
  * Tutorials kept live for last minute updates but can keep them local if necessary

Retreat
 1. Gitte Knudsen is a visiting scientist from Copenhagen who would like her team to learn !FreeSurfer
 1. She'll bring her lab here in mid-March for an off-site retreat to learn about our tools 
 1. Let Bruce know if you are interested in helping (moco is definitely of interest)
 1. This research collaboration will involve MR-PET 

v5.2
 1. Cate Crawford of IBM was able to get part of the !FreeSurfer processing pipeline down from 11 hours to 2.5 hours 
   * thinks two part-time people can do the rest in 2 weeks
   * easier to maintain compared to CUDA
   * less or no page jumps, bigger memory controler
   * can run it on anything where there are multiple processors, no special hardware needed
   * talk to Paul about locking nodes on launchpad for this
 1. Release 5.2 in a month? 
   * Doug wants to rebuild fsaverage which will take longer than this time

=== January 11, 2012 ===
MTL Grant Renewal
 1. Coil building still in discussion - Larry says 64 channels; Boris says 32
 1. Automatic Segmentation 
  *Label MT on MR to look at the laminar profiles and make assumptions about the location of MT in a new scan based on that intensity profile 
  *Get two datasets labeled: potentially I25 and I35 - Michelle and Bruce will work on surfaces for these cases
  *Scan both cases again at 1.5T with a fieldmap - Andre and Borjan
  *Use laminar profiles to segment several areas for grant: MT, ec, V1, pc, maybe motor cortex
  *If can't see borders in MR with new imaging technology, label histo & propagate histo labels back to MR 
 1. Acquisition
  *Andre's tests comparing CISS, FISP, and flash were inconclusive
    *FISP looked nicer but his calculation showed flash to have higher SNR (expected FISP to have higher SNR; FISP also looks better in visual comparisons)
    *Goal is to see myelin within cortex
  *Jenn !McNab will send us tests she did with FISP
    *suggested maybe CISS is not optimized for high res scans 
  *Will do tests again on Sunday (play with the bandwidth)
    *Andre has to compile sequence first. 
    *Jenn suggests doing several increments of flip angles to find the best one
 1. AFI, Bloch-Siegert, B1+ tests
  *not worth rushing for grant if not ready
  *Borjan to test at 1.5T to validate it; then go to 7T
    *Andre can help when he returns from South Africa in February, but Borjan can play with it in the meantime; Jon can also help
    *set up 1mm multiflp meflash scans matching geometry of Borjan's B1+ map
      *take the one used for invivo, found in MGH_Morphometry folder
    *TR needs to be longer than T1; 3 TIs
    *make sure ms_fitparms is doing the correct thing - Bruce
    *Andre will talk with Ellen about to what extent Borjan can work with us
    *Andre to get fitting curve from Borjan so we can analyze the data
  *exvivo parallel transmit coil? 
    *Bruce will talk to Elfar & Larry
  *Andre suggested instead of using Bloch-Siegert stuff, use shaped RF pulse 
   *Andre would need to put it into the sequence
 1. Phase imaging
  *Dylan will send Allison the abstract for what he has done with this so far
   *Dylan says algorithm is very slow for large datasets; will need to be optimized for it to work
   *Do we want to do CISS vs FISP comparison with phase?
     *should do sense=1 reconstruction
   *To work with phase data, will need to save raw phase data and process offline
 1. Other scans to get:
  *tack on B1- bias scan, 1mm
    *need scan that uses birdcage
  *back-to-back scans, one with birdcage, one with phase array
   *need Boris to fix coil file so can collect data with birdcage
  *Does fieldmap have to be high res?

*B1+ = transmit/flip angle map <<BR>>
*B1- = receive profile

=== January 4, 2012 ===
 1. !FreeSurfer Course
  *check with Dee Dee when she returns about getting conference room for all day Wednesday
  *Are there other rooms in 114 where we could have the morning talk on Wednesday?
  *Can we start the talks later?
  *Course will have 60 people; 6 laptops will need to be brought by the students (do this during registration - Krish)
  *Try to release 5.2 before the course; Anastasia has a Tracula change she would like released soon (or she can post the patch for people to download)
 1. Tools Grant - due Feb. 20th to Admin office
  *Reviewers asked for:
   *More validation - segmentation/registration section (Iman's resting state stuff)
   *Novelty of longitudinal stuff - Martin
   *Plan to accept user contributions now that we're open source (need more details about collaboration with Polina & MIT)
     *Nick will write something up
   *Windows version of !FreeSurfer
     *would need to move to cmake to allow building Windows binaries (might not work with Freeview)
  *Cerebellum labelling and GPU stuff?
 1. MTL Grant - also due in March
  *Brain holder - ask Daniel if can to reduce the distance between the coils and the sample
  *Acquisition - phase imaging, SSFP, B0/gradient nonlinearities, FISP - Dylan & Andre
    *Andre said FISP isn't looking to good because it needs a short TR; can ask Jennifer !McNab for help choosing flip angle
    *fix phase artifact
    *SSFP should be SNR win over flash, CNR improvement unknown
    *Phase Imaging - could look at existing phase data but want to optimize our protocol for collecting phase data
      *unwrapping is a problem
      *coil combine not optimized for phase imaging
      *try to find best contrast
      *Steve has been trying some stuff on the connectome scanner & Dylan has something we can try; send Bruce the methodologies that already exist so he can point to it in grant
  *Perirhinal Paper - Jean is on the discussion section; may finish in 2 weeks
  *Presubiculum/Parasubiculum - 
    *registration needs tweaking; Jean suggested since parasubiculum is small that is why registration difficult
    *Jean suggested combining subiculum, presubiculum, and parasubiculum all in one paper
    *talk to Jon about unwarping and warping surfaces into 7T coordinate system (just gradient, not B0) - Allison
  *Histo Registration/Validation
    *I27 - MR labeled, histo labeled
    *I29 - Khoa labeling histo, need to label MR
      *Jean will follow up with Zeynep about labeling amygdala
    *Martin will work on what Khoa has completed
      *says registrations have room for improvement so not ready to publish
      *need to do more testing with another case (could be amygdala labels)
     *Too important scientifically to rush into a paper for this grant, but perhaps an HBM abstract
  *Laminar Modeling
    *predict supragranular and infragranular layers based on exvivo data - Andre & Dylan
      *Jean suggests trying this with ec labels; she will take a look into how thick it is
    *work on automatic segmentation of pc & ec - Thomas Yeo did some work on this

= Grants =
== MTL Renewal ==
Aims:
 1. Analyze and distribute probabilistic estimations of an array of Brodmann areas (specifically in the parietal lobe)
 1. Optimize ex vivo acquisition to obtain undistorted 100um isotropic images over entire human hemispheres with spatially uniform contrast
  a. design and construction of a special purpose sample holder
  a. development of dedicated ex vivo coil arrays designed to fit the holder
  a. use of additional contrast mechanisms such as phase contrast
  a. removal of B0 and gradient nonlinearity distortions in order to more accurately register surfaces constructed from 1mm data at lower field to the ultra-high resolution 7T data
  a. correction of B1/dielectric inhomogeneities using AFI or Bloch-Siegert shift imaging to map the spatially-varying flip angle.
 1. Develop tools for laminar modeling of cortical architecture
 1. Develop and apply tools for automatically segmenting architectonic areas in undistorted 3D ex vivo MRI using multiple segmentation strategies:
  a. model fitting for areas with known laminar intensity profiles
  a. unsupervised clustering for whole-hemisphere segmentation
  a. image analogies for using classical histological criteria to drive the segmentation
  a. Validate all the above techniques using manual labeling of an array of cortical areas including V1, MT and entorhinal cortex

== Tools Renewal ==
Aims:
 1. Continue the modernization and enhancement of the !FreeSurfer development, testing and documentation environment which includes:
  a. collection of a dataset explicitly for the purposes of developing integrated tutorials
  a. rationalizing our use of 3rd party libraries
  a. streamline procedure for users to contribute code to !FreeSurfer with Polina's image analysis group as a beta site
 1. Incorporate highly demanded functionality into !FreeSurfer
  a. cerebellum segmentation
  a. unbiased surface-based method for comparing information across cortical hemispheres
 1. Optimize segmentation & modeling of neuroimages by incorporating longitudinal information into the registration, segmentation and surface deformation procedures
  a. development of robust, unbiased registration procedure that can accurately align images in the presence of nonlinearities such as tongue/jaw/eye movement and differential image distortion
  a. probabilistic fusion of cross-sectional analyses to yield robust, unbiased longitudinal segmentations, surface deformations and spherical warps. 
 1. Continue to develop tools to take advantage of indirect measures of connectivity from rs-fMRI and DWI
  a. collect task-based fMRI and high resolution anatomy on 5 subjects/year
  a. segment amygdalar nuclei, thalamic nuclei, and cortical areas: FFA (Fusiform Face Area), V5/MT+ (Middle Temporal Area), FEF (Frontal Eye Fields), cerebellar lobules, rTPJ (Right Temporo-parietal junction) and EBA (extrastriate body area) as well as language areas in frontal cortex
  a. distribute resulting training and segmentation tools so that users can train their own classifiers and contribute them to our distribution
  a. develop tools for registering cortical models to increase the similarity of patterns of correlation/connectivity
