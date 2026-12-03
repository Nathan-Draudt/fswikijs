#acl ExvivoGroup:read,write,delete,revert JeanAugustinack:read,write,delete,revert All:


== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Ex-vivo-History.aspx
----
<<BR>>
<<BR>>
<<BR>>


<<TableOfContents>>

= Ex vivo History =
== Things to document ==
 1. using tune-up vs. standard (can't switch between them or end up with motion)
 1. motion in solenoid samples
 1. mri_concat vs. mri_motion_correct2
 1. tests between various registration methods to get rid of motion
 1. various vacuum/bubble tests
 1. where are the videos on how to pack the brain?
 1. 12 vs. 32 channel in bay 2 (scans were done on a brain [I34?] but comparison needs to be done)
 1. test in bay 8 of center of coil vs. bottom of coil (same done for Azma's coil?)
 1. RAID (for offline streaming) difficulties
 1. AFI maps don't improve data with Bruce's code <- '''NOTE''': Bruce reimplemented the {{{mri_ms_fitparms}}} code so AFI maps as of the end of 2016 do lead to improvements (though not perfect) 

 1. trufi testing- fractional cycling

== Temperature changes in the brain before and during scanning ==
It's important to let the brain get to room temperature before we scan. If we don't do that, we'll have what looks like motion in the scans. As things warm up, they expand. Thus, from scan to scan (or within scan) the brain and the liquid might be covering a different area of the FOV than it orginally was. You average that together and you get blurring. As the graphs below show, it takes 10 hours for the brain to get to room temperature. Thus the sample should be removed from the fridge the night before a scan.

Figure 1 shows the amount the brain warms up from the fridge to room temperature (14 to 20 degrees celsius). The next jump in temperature is when some meflash scans were run (just a degree or two). The large spike in temperature was when an SSFP diffusion sequence was run (+6 degrees). An important thing to note here is that the subsequent decrease in temperature is because that diffusion scan ended. Had it continued, possibly the temperature would continue to increase. At least, we don't know when it would level off. These scans were done without any additional cooling used to keep the brain from warming up.

Figure 2 shows the same experiment done 3 days later but this time with the use of fans blowing directly into the bore onto the sample.

Figure 1: Temperature of brain measured using neoptix probes borrowed from Jerry Ackerman. Probes were either outside the capsule the brain was in or inside the brain itself. This figure shows the increase in temperature of the brain when no outside cooling mechanism is used. Tests were done in bay 8 (then known as bay 6).<<BR>> {{attachment:neoptix_20090123.png||height="500",width="1200"}}

Figure 2: This figure shows the increase in temperature of the brain levels off at 20 degrees celsius when an outside cooling mechanism is used (fans blowing into the bore).<<BR>> {{attachment:neoptix_20090126.png||height="500",width="1200"}}

== Whitened RMS images ==
The bay 5 offline recon processing stream can take advantage of the coil covariance matrix and produce images with higher SNR (~5% higher). The combine_channels step of OfflineReconDylan produces two .image files: rms_image (referred to as nonwhitened) and whitened_rms_image (referred to as whitened).  The whitened_rms_image uses this coil covariance information. If the coil covariance scan was not ran, or the .dat file for this scan wasn't saved from the scanner, whitened_rms_image.image files can't be created.  However, the nonwhitened rms_image.image files can be used to create mgh files, and the results are still good.

As of mid-November 2014, whitened_rms_image.image files were used to create mgh files for further processing by default.  This should have always been the default option, but early on in the development of the wrapper scripts for Dylan's offline_recon code, the rms_image.image files were mistakenly used by default.  Some older cases used only these rms_image.image files to create mgh files (see table below). These still look good, but the whitened_rms_images yield better results.

== Warm-up for high resolution Bay 5 scans ==
In October 2014, it was discovered that the first run of a high resolution 7T streaming scan session using the 32 channel ex vivo coil always has artifacts.  This has been seen in 4 echo GRE scans of whole brains at 200um resolution and hemis at 150um resolution.  In order to acquire good quality data, a warm-up scan is necessary. The sequence used for data collection should be ran for ~6hrs (4hrs of warm-up will lead to an ok result if there is a shortage of time, but the field is more stable after 6hrs according to fieldmap tests done by Andre and Lee). This first run should NOT be used for further processing, and can be discarded immediately if space is an issue. This warm-up scan will have artifacts that make the brain look "swirly" or blurry. This is much more noticeable in higher echoes (see Figures 3 and 4) If the scanner has errors and stops for awhile (~4hrs), then it will need to be warmed up again before acquiring good data. At this time, it is not known what is causing the warm-up artifacts and whether other coils and other bays experience the same problem. It has only been confirmed at 7T with the 32 channel exvivo coil and has been noticed as early as that coil started to be used (around March 2014).

Figure 3: echo0 of a warm-up scan looks almost normal, although the edges and the posterior region look somewhat strange. <<BR>> {{attachment:I41_lh_160um_warmup_echo0.jpg||height="452",width="767"}}

Figure 4: echo2 of a warm-up scan shows artifacts throughout the image. <<BR>> {{attachment:I41_lh_160um_warmup_echo2.jpg||height="452",width="767"}}

== Relapse artifact ==
At some point after the Bay 5 gradient coil was replaced (March 2015), a second "warmup-type" artifact (described above) was noticed on longer bay 5 scans for brains packed in PLP. After about 20 hours of scanning, this artifact appeared. It is not as pronounced as the initial artifact, but the data is probably not usable. Since this is the second time this artifact occurred in the same session, it was dubbed the "relapse" artifact. Based on the normal 200um scan protocol, here is a table of usability of images:
|| Scan || Approximate time from start of scanning (hrs) || Usability ||
|| Warmup run || 0 - 4:45 || Unusable ||
|| First run (FA 20 usually) || 4:45 - 9:30 || Good ||
|| Second run (FA 10 usually) || 9:30 - 14:15 || Good ||
|| Third run (FA 30 usually) || 14:15 - 19:00 || Good- though may have hints of artifact in higher echos ||
Note that the third run starts to show this artifact, but only usually around areas of susceptibility (bubbles, folds in bags etc) and in higher echoes, and probably wouldn't be too noticeable if the reader wasn't looking for it (when the echos are combined it goes away with little detriment to quality).  However, this artifact has never been seen in a sample packed in fomblin even when scanned for >>20 hours. As of August 2017, it is still a mystery why this relapse artifact occurs. 

John Kirsch investigated this artifact to try to see if he had any solutions in November 2016. Unfortunately, there were no conclusive results (and he switched jobs to the MGH main campus soon after our scans). The initial warmup artifact made sense based on changes in frequency during the scan, but the cause of the relapse artifact was less clear. A possible cause could be the RF synthesizer issue that is only clearly noticeable in our longer scans.

== Summary of scans used to discover whitened_rms_image.image and warm-up problems ==
In this chart, an 'X' in Whitened or Non-whitened column means the mgh image used for parameter mapping and other analysis were created from whitened_rms_image.image or rms_image.image files, respectively.  Unless otherwise noted, cases marked as Non-whitened have whitened_rms_image.image files that can be used for reprocessing.
|| ||Date scanned ||Whitened ||Non-whitened ||Warm-up notes ||
||''' Christophe's brains''' ||||||||<style="text-align:center"> ||
||C1 ||10-22-14 ||-- ||X ||Parameter maps re-processed without warm-up scan ||
||C2 ||10-15-14 ||-- ||X ||FA25 was ran first as a warm-up, and not used to process parameter-maps ||
||''' I series hemis''' ||||||||<style="text-align:center"> ||
||I37_rh_150um ||01-13-15 ||||||<style="text-align:center">Leaked, unusable data ||
||I38_lh_150um ||11-24-14 ||X ||-- ||Warm-up scan discarded ||
||I39_rh_150um ||12-03-14 ||||||<style="text-align:center">Phase stabilization- yet to be processed, has coil covariance ||
||I40_rh_150um ||12-19-14 ||X ||-- ||Warm-up scan discarded ||
||141_lh_160um ||09-08-14 ||-- ||X ||First run not used. Data most likely won't be used because 150um data is better ||
||141_lh_150um ||01-02-15 ||X ||-- ||Warm-up scan discarded ||
||I42_rh_150um ||01-28-15 ||X ||-- ||Warm-up scan discarded ||
||'''Edlow TBI brains''' ||||||||<style="text-align:center"> ||
||EXC007 ||09-17-14 ||-- ||X ||Processed with 2nd run of FA10 and FA20, so no warm-up scans used ||
||EXC008 ||10-18-14 ||-- ||X ||Warm-up run excluded ||
||EXC010 ||11-19-14 ||-- ||X ||Warm-up run excluded. Scan stopped overnight, so second FA20 also had warm-up issues which was included in parameter maps (Bruce said looked ok). <<BR>> '''Note:''' No coil covariance scan collected, so whitened_rms_images can't be produced ||
||EXC011 ||12-17-14 ||-- ||X ||Warm-up run excluded ||




== Parameter mapping with different numbers of different flip angle scans ==
On December 8 2014, Bruce committed changes to the {{{mri_ms_fitparms}}} code to keep track of DOFs so that different numbers of different flip angles can be used in parameter mapping without biasing the results.  For example, {{{mri_ms_fitparms}}} can be used with 1 FA10 scan, 2 FA20 scans and 1 FA30 scan after this change without the multiple FA20 scans causing problems.  Generally, scans should not be averaged before passing them to {{{mri_ms_fitparms}}}, as this command will know how to properly handle the many runs of different flips.  However, if and only if equal numbers of each flip angle were collected (such as 3 runs each of FA10, 20 and 30), the flips can be averaged and then passed to {{{mri_ms_fitparms}}} without effecting the results.  This could save time for large numbers of very large files.

== FOV and phase encode direction for 200um MEF scans Bay 5 scans ==
200um 4 echo FLASH scans were initially set up for Brian's TBI Projects (EXC and LETBI).  This acquisition includes a warmup run, and one run each of flip angles 10, 20 and 30. It was decided that the same FOV should be used for both whole brains and hemispheres to keep SNR consistent, and timing isn't too much of an issue since the total acquisition time is ~16-17 hours.  The protocols were also set up with Coronal phase encode direction, which should also be used for all TBI brains so the protocols can remain consistent.  However, even though the FOV was set up using a large brain, new specimens can be even larger.  If this is the case, the FOV can be increased so the data can still be acquired.  For example, EXC015 was a particularly large brain (maybe due to edema or long PMI?) so it's FOV was increased by < 10%. 

200um hemi scans for Bruce/Tong's laminar project use a same FOV, but with Sagittal phase encode direction.  This shouldn't effect the images, and slightly decreases acquisition time.

== Mirroring issue in offline_recon images ==
There was a mirroring issue discussed between Dylan, Maritza and Jon in 2013/2014, where offline_recon'd images do not line up with online recon'd images unless they are flipped in all three axes.  Jon wrote Matlab code to fix this ("a list-reverse along all three axes; no interpolation", so nothing is lost when applying this fix; voxels are also shifted by one place in order to make the offline recons (which use ifft) match DICOMs which use fft).  However, this code was either never implemented in the offline_recon processing stream, or it was lost at some point.  The fix was added to the Matlab part of the offline recon processing stream on 13 July 2015, and Dylan will update his binaries to include a flag to output images in Siemens order next time he works on them so that this will no longer be necessary.

Previous brains need to be reprocessed to include this fix.  Below is a table of cases that need to be fixed, and date it was implemented:
 * None of the .image files were flipped. Only .mgh files have been flipped
|| ||Fixed? ||Date re-processed ||Notes ||
|| ||I41_lh_32chexvivo_150um_06202014|| 08-23-2016||All Echo Files Flipped but Have Not Been Checked||
|| ||I41_lh_160um_090514|| 08-23-2016||All Echo Files Flipped but Have Not Been Checked||
|| ||I38_lh_32chexvivo_150um || 08-23-2016||All Echo Files Flipped but Have Not Been Checked ||
|| ||I40_rh_32chexvivo_150um ||08-23-2016 || All Echo Files Flipped but Have Not Been Checked||
|| ||I41_lh_32chexvivo_150um_01022015||08-15-2016 ||All Echo Files Flipped but Have Not Been Checked ||
|| ||I37_rh_150um_32chexvivo|| 08-23-2016 ||All Echo Files Flipped but Have Not Been Checked ||
|| ||I42_rh_32chexvivo_150um || 08-23-2016  ||All Echo Files Flipped but Have Not Been Checked ||
|| ||I41_lh_32chexvivo_150um_05082015||08-23-2016 ||All Echo Files Flipped but Have Not Been Checked||
|| ||I39_rh_32chexvivo_150um || 08-23-2016 || All Echo Files Flipped but Have Not Been Checked||
|| ||I39_rh_32chexvivo_150um_seftest || 08-16-2016 ||All Echo Files Flipped but Have Not Been Checked||
|| ||EXC004_bay5_32chexvivo_100um || 08-22-2016 ||All Echo Files Flipped but Have Not Been Checked||
|| ||EXC007/7T || 08-22-2016 ||All Echo Files Flipped but Have Not Been Checked||
|| ||EXC008/7T|| 08-22-2016 ||All Echo Files Flipped but Have Not Been Checked||
|| ||EXC010/7T|| 08-22-2016 ||All Echo Files Flipped but Have Not Been Checked||
|| ||EXC011/7T|| 08-22-2016 ||All Echo Files Flipped but Have Not Been Checked||
|| ||EXC012/7T|| 08-23-2016 ||All Echo Files Flipped but Have Not Been Checked||
|| ||I38_lh_32chexvivo_laminar_imaging|| 08-23-2016 ||All Echo Files Flipped but Have Not Been Checked||


== Bubble Troubleshooting ==
 *prior to June 2010 - nitrogen tests, required special tubes and valves; done with Thomas Benner. Done by Sita and Chunyu.
 *June 2010 - Michelle Roy tests putting the brain under the bell jar, turning on the vacuum, shaking it a bit then turning the vacuum off but closing the valve so that the bell jar still has pressure and then maybe shaking it on the
shaker if that is stable enough to do. Also, leaving the brain under pressure in the bell jar overnight.
 *August 2011 - Tests by Louis, Khoa, Michelle
  *Degas/pack hemi for 10 minutes using the "new system" (big bell jar vacuum chamber upside down with new tube to see if it fits). Results: bay 2 scan (500um) of the degassed hemi is located here:
/autofs/cluster/exvivo/G7_rh_bubbletest3/mri/flash20_500um_bubblecheck3.mgz

Louis: Doesn't look too much better than the previous no-degassed hemi scans.
Little bubbles still trapped in the sulci underneath the pia.  I would say
a combination of rattling the vacuum container while degassing, using the
metal (instead of plastic) valve connector, and maybe longer degassing
(>10 mins) would do the trick.

Michelle: at least it got most of the bubbles out of the hippocampus

Khoa: yeah but that can be done by leaving it over a few days too, so this doesn't really work..
 
 *October 2011 - Tests by Louis Vinke and Khoa Ngyuen
   * Louis: Attached is a zip with two folders containing snapshots from different scans, same hemi.  B1 was packed using our typical packing method.  B7 was degassed in the bell jar for 20 mins using the reinforced plastic hose.  We let sample sit in vacuumed bell jar for an additional hour before removing.  We took care to always keep the hemi submerged in the PLP. Pia had been removed for B7 which helped a lot. There is a significant bubble in a ventricle near the hippocampus in both scans, but in prior scans when using the stronger vacuum (the one Daniel Bridgers brought over from MIT) that area was often clear.

Daniel: So what do you mean by "using the stronger
vacuum"?   Has the vacuum appeared to loose power?  Is the solution still
boiling?  It sounds to me like there is an air leak (even a tiny one can be
significant with vacuum stuff) or the pump has something going on.

1) Could you send me some pics of the setup?
2) are all the connections tightened/ snug?

I have some ideas about fixes after we check all the simple stuff

Allison: I'm a bit disturbed by the bubble near the hippocampus in b7, especially since it wasn't in any of the previous scans. Did we introduce it somehow?

Khoa: Every time we repack, we take it out of the plp and put it back in, that might've introduced it. b7 went pretty smoothly so I don't know how that got in there and not the other ones..

Daniel: I would like to try vacuuming the brains dry, then while they are under vacuum introducing the PLP.
I also think if we could rotate the brains that may help.  

That large bubble is strange, it could be from something that went wrong during packing.  Have these large bubbles been showing up in other brains packed with the same method?  Hopefully some control and consistency will be added to the process when the brains are vacuumed in the new brain holder.

If we packed a brain in the new holder is there anyway we could scan it for bubbles without it's coil former/ birdcage assembly?

Allison: We haven't had to repack too many brains but of the ones we have done, I've never seen us introduce a big bubble to that area before. The bubble is usually there from the start (and we assume it was introduced during the fixation process). The only difference between the scan with the bubble and the ones without it is that the brain in the last scan was left under the bell jar for some time after it was vacuumed with no vacuum running. Could there have been some change in pressure that would actually suck air in?

We get some brains where we can't take the pia off and those brains had a lot of bubbles after the vacuuming procedure so we don't seem to be getting all the bubbles in either case (pia off and pia on).

We could definitely scan the brain in the holder without the birdcage assembly (we would scan it with the coil used for people's heads).

Khoa: Daniel, So what did you think of the set up? I think we got everything right. Let us know if there's something else we can try 'cause Louis and I probably tried all the methods we could think of.

Daniel: The setup looks good.  Now you say the plp is still boiling correct?  As long as it is boiling you can't go any lower in pressure.  If it's not boiling, it looks like there is a leak in the system.  If it looks like a leak at the hose ends,  I have some vacuum sealant tape that I can send over when give Azma, Boris, and Jon the transmitting array.  Be sure the gasket is laying flat, and check the system over for any sort of leak.  

Let me know for sure if the PLP is boiling.

Allison: How did you guys assess that the PLP is boiling?

Khoa: It was bubbling the entire time for the last scenario. For the other ones, it stopped bubbling after 5-10 min.

Where Daniel says he left off:
-Louis and I were carrying out degassing tests over the summer to see if we couldn't pin down an effective        process.  We made some interesting observations and got fairly good degassing but not perfect.  He's pretty much a pro at using the degassing setup.  More tweaking is needed on the process and there's still some bugs. Tapping the bottom of the holder helped certain areas. 
  
-A test I wanted to  do before I left MIT, was to bubble helium (like through an aeration stone) into the brain/ plp solution.  Supposedly the helium dissolves readily into the liquid and displaces air.  When the helium source is removed the helium quickly diffuses out of the PLP leaving a gas free solution behind.  I would recommend you all giving this a shot.  

 *In 2012, Khoa was doing tests to see if the degassing was harming the tissue if it was kept under for a long time. Daniel said only a few minutes of vacuum were needed but that didn't work. Now they were doing 20 minutes under vacuum but wondered if it was under vacuum for longer, if that was a problem. What Khoa saw:

What I noticed so far is that there is no difference in the control sample and the one that was frozen. There are some big holes in the wm of the tissue but that appeared throughout all samples. So what you would do is look at the slides under the dissecting microscope for holes in both wm and gm. 

Louis took this over and said: She had looked at some but hadn't found anything conclusive, only some slides from the control and the next time point.  I'll look at several from all time points and compare to the control.  If I find something peculiar I'll show Jean to get her opinion.  Sometimes what may look like damage is just blood vessels or sectioning related tearing.


 *September 2013: Discovery that vacuum is no longer in biochem lab but is being kept in the 3rd lab space. Louis says the "bigger/stronger one" (presumably that Daniel let us borrow) is still down there. Louis says they no longer use the smaller vacuum for packing hemis and that the larger vacuum was only used for the bubble tests. He says he doesn't remember why but he was told to stop using it 2 years ago. (Perhaps because of the PLP boiling.)


== Fomblin vs. PLP ==
The effects of fomblin on histology were discussed in an email conversation between Nancy Kanwisher, Bruce Fischl, Allison Stevens, and Jean Augustinack (Bram Diamond was also cc'ed) on July 10th, 2018 with regard to Nancy's very important I54 brain.

Jean has found that Fomblin is okay for Nissl and basic histochemistry (myelin, thioflavines, etc). She also mentioned that it works for tau immunohistochemistry but may not work if one's antigen is covered or difficult to get to. That said, washing with a mild detergent (Dawn) after removing the majority of Fomblin has worked well to fix this issue in the past.

To clarify, Jean said that although Fomblin can be helpful for "pretty imaging", sticking with the fixative, typically Formalin, all the way would make less variables. 

The practical limitations of working with fomblin vs. PLP:
1) If the brains are in PLP we aren’t restricted to getting subsequent scans on other scanners done in the same week. The brain can remain in PLP but it cannot remain in fomblin beyond a week. This becomes more of a burden if a scanner goes down or there is some other mechanical issue that prevents a scan from happening after it was already packed in fomblin (which needs to happen 2-3 days before the scan).
2) We spend more resources on packing and unpacking for brains that are scanned in fomblin since they can not remain in fomblin.
3) Brains in fomblin are harder to handle because they are so slippery. Packing in fomblin is more challenging because of how the brain floats in fomblin, making it harder to get closer seals with less liquid in the bag.
4) Images of scans in fomblin tend to look nicer since the background is dark and air bubbles are less prominent.

Chemical structure of fomblin:<<BR>>
{{attachment:fomblin_structure.pdf}}

History: <<BR>>
Prior to 2007, Niranjani Rajendran (an RA) did some tests to determine the T1 values of exvivo tissue in different scanning mediums (fomblin, PLP, etc.). This work was never finished but can be found here:
{{{
$HIRES/I_ellen

I_ellen_retest_formalin_2_23_2007
I_ellen_retest_fomblin_02_27_2007  (Jean said this didn't have useful numbers in it)
}}}

The lab occasionally used fomblin for scanning back as early as 2010. We thought this was okay because Alex de Crespigny used to image with it all the time (see 2007 Neuroimage paper, "The effects of brain tissue decomposition on diffusion tensor imaging and tractography"). In 2010, we noticed that a brain we had in fomblin for ~ 1 week (age of specimen: 18 weeks gestation) seemed dried out and had cracks. It could not be concluded that the fomblin caused these problems vs. handling of the delicate brain, however, an effort was made to reduce the amount of time a brain stayed in fomblin. Around the same time, Jean Augustinack did stereology counts on 4 rat brains, two that had been in PLP and two that had been in fomblin. She found the counts lower in the fomblin rat brain (113,000 vs. 136,000). She said these slices were too thin and so she was redoing the experiment with thicker slices & a publication will follow. After this, we decided to avoid fomblin. Jean's assessment at that time was that brains stored in fomblin would still stain with histo but not as well and that if we were comparing groups (disease vs. control), fomblin could affect the cell counts and cause problems with this kind of comparison.

We continued to have trouble getting rid of air bubbles in our exvivo scans. These were things we wanted to test or try out but did not necessarily:
 *push PLP or nitrogen into vessels
 *come up with sequence to measure bubbles (Andre did work on this and this was the "bubble check" scan on bay 2
 *scan and measure susceptibility of bubble artifact to see if it is iron
 *sonic cleaner (the thoughts on this were: we may be able to agitate the air bubbles, but it still needs to be under vacuum to get them out - and how to sonicate our brains under vacuum is tricky enough, there's still a doubt that it can work as well when the bubbles are trapped in folds and ventricles.)
 *different kinds of fluorinert that aren't fomblin, try Miami people again
 *heat up air so bubbles come out
 *the thing with pressure is we it sometimes just results in bigger air bubbles in inconvenient spots as they are being "sucked together". could we make it so there are many tiny bubbles spread out which will pretty much disappear in multiecho scans?


Dylan Tisdall said he learned that fluorinert or perflurorocarbons (another term used for fomblin) "ate" oxygen. Because flushing with liquid or nitrogen, shaking, and pressure didn't seem to release the bubbles trapped deep in sulci or ventricles, we did some more research into the effects of fomblin hoping it could magically zap the air bubbles away. There was not a lot of information available. What we did find: 
 *It shows up black in MR 
 *It is supposed to be better for keeping the tissue from getting dehydrated (was not clear if that means it keeps it 100% hydrated or if it's just better than putting it in water, for example). 
 *there is a study on mouse brains that shows it didn’t cause any problems in MR or histo. 
 *There’s a study with rat hearts that observed a change in T1 & T2 relaxation rates  & a change in eigenvector orientation. That abstract is here http://www.ncbi.nlm.nih.gov/pubmed/21834007.
 *The paper by Karla Miller and Jenn McNab says they didn’t observe damages to the tissue but the fomblin residue necessitated manual embedding of the tissue 
 *Another concern is whether washing the brain with dish soap will remove any difficulties to the histo process or create more problems.

The authors of these papers were contacted to ask if they noticed an effect on histology after using fomblin  & whether it helped with air bubbles but we did not get a response (schweitzer.katherine@mayo.edu,  Jason Kaufman, the first author.  kaufman@caltech.edu  John Allman would also likely be able to say much about brain imaging.  His e-mail is cebus@caltech.edu.  )

Other studies using Flourinert: Noristani et al., 2015, Colon-Perez et al., 2015, Kovačević et al., 2004, etc. (https://scholar.google.com/scholar?hl=en&as_sdt=0,22&q=ex+vivo+mri+fluorinert)

Eugenio mentioned his group did a study on the effects of a compound similar to fomblin (fluorinert FC-3283, manufactured by 3M) on MR and histology. He was writing up the results in 2017.

-------
Jean and Ani (starting in 2015) are conducting a fomblin study to determine the effects of fomblin on histology, which are still unknown:

{{{
/autofs/cluster/exvivo2/edlow/Fomblin_Study
}}}

1.  I have created an excel database that will summarize the human and rat tissue specimens that we will be using in the study.
    It is located here: /autofs/cluster/exvivo2/edlow/Fomblin_Study/Specimen_Database/Specimen_Database_20150511.xls
    It is still under construction, so if anyone has suggestions about something they would like to see, let me know.

2. I have started to look at the rat specimens and will be entering my findings in the database (under the rat qualitative tab). Jean and I came up with some areas that would be easy to identify and assess (these are found in the spreadsheet). We are also discussing the possibility of: nuclei, nucleolus, gray/white junction, and glia cells

3. Rats 7,8,9 are condition1 and rats 10, 11, 12 are condition 2. I am blind to the conditions, but I have noticed that 7,8,9 are globally lighter in stain intensity than rats 10,11,12. Just something interesting that I have noted.

My next goals are to continue making observations about the rats, and to set up a time with Rebecca to pick up the human tissue specimens that we are planning to use. Brian mentioned that we might be able to do this when we go to get EXC012 and EXC013.

Rebecca said she had human tissue we could use but according to Ani, it was never picked up.


------------
Jenn !McNab's list of benefits of scanning the brains in a non-protonated fluid (fomblin) for ex vivo diffusion imaging:

1) Dynamic range: Any water (proton) -based solution such as PLP generates a much brighter signal than the tissue in the b=0 image (in the DWI the fluid should be attenuated). The b=0 image is often (e.g. on a Siemens clinical scanner) used to set the dynamic range for all the scans and therefore very few points in the dynamic range are left to characterize the signal intensity in the tissue that changes with changing diffusion gradient orientation (i.e. the info we're interested in). If you are able to control the gain-setting manually and/or the digital scalars that are applied to the measured signals than in theory this effect can be mitigated in other ways but this depends on the system and may or may not be straightforward to do.

2) In the past I have had some problems with chemical shift artifacts when scanning whole brains immersed in formalin. I don't know if PLP might create any chemical shift artifacts? Whether or not you see this problem will depend on a) your field strength and b) the type of read-out/effective bandwidth that you can achieve (e.g. 3DFT is unlikely to show CS artifact but 3D segmented EPI might depending on the settings.)

3) Depending on the type of container the brain is in when it is scanned, immersion in a non-protonated fluid can provide the advantage of being able to reduce the FOV very tightly to the edges of the brain, which can offer significant improvements in terms of the resolution, bandwidth, SNR and total imaging times that can be achieved.

4) In post-processing, have the brain in a non-protonated fluid can also help segmenting the brain from the background.

Our thoughts on the above:
1. With autoscale, #1 shouldn’t be a concern 
2. We have seen what might be a chemical shift in bay 5 but this was never fully determined (see communications with John Kirsch). Although we found a chemical shift in that data, there were lots of scans that had this but it wasn't noticeable until we went looking for it. I don’t remember seeing a chemical shift in any of our exvivo diffusion that we acquired on bay 6 (3T). 
3. This basically boils down to whether or not we’ll have enough time to scan longer for a slightly bigger FOV. Getting a few more hours on the scanner really isn’t likely to be a problem. For the hemis, we are really good at getting close seals to the brain (in the bag) so the increase in FOV will be almost negligible. The increased scan time will likely only be a challenge for the whole brains. 
4. We acquire scans that allow us to segment background from foreground in PLP scans.





== Bay 2 adjust volume size ==
In April of 2015, we noticed the the adjust volume size was a lot bigger than the FOV size. Usually the FOV and adjust volume are matched in size, so we wanted to switch to that if possible. We collected one round of scans with the original protocol, and then another set using the smaller adjust volume (findsession: I41_lh_lowres). Ani compared the two sets and found no visual difference between the data. We decided to go forth with the smaller adjust volume size. All lowres data from that point (4/6/15) onward was collected using the new protocol.

== 30mm small solenoid coil repair ==
On Wednesday, 8/12/15, Jason Stockman was helping Allison M. tune the small solenoid coil for the I37 rh posterior hp scan, and he was not happy with how  unstable the signal was while tuning.  When he moved the cables  connecting the coil to the network analyzer, the wave forms on  the monitor moved a lot (something we’ve already, and usually,  see).  He said that was because of some of the set-up design of  the coil.  He suggested shortening the cable and adding a match box to it, because just holding your hand on the  cable changed the signal which he said meant that RF was getting  out of the cable.  He also said the match (the little knob)  farther away from the solenoid tube was probably damaged because  the signal moved a lot when you touched it. He said the kind we  have on there is the more flimsy kind that’s likely to get  damaged. They have the sturdier kind in the coil lab- he said  they could switch it out for us.

On Friday, August 21, 2015, an intern in the Wald lab replaced the match  (the little knob) farther away from the solenoid tube (not the one  tune) from a variable capacitor to a fixed capacitor. Andre decided not to shorten the cable because he said that only caused an issue when moving the cables while tuning. If the cables are stable while being tuned (which they are), it should be fine since the cables aren't flopping around in the scanner either. Also, Andre said we don't need a match on the cable connected to the coil because there is one in the TR switch that we use to hook up the coil to the 8-channel interface box.

== 7T distortion correction ==

In Spring 2017, we started trying to correct the field distortions inherent in 7T data. We tried two different methods 1) using fieldmaps (both 2D and 3D) and 2) using topup on data with positive and negative readout directions. Rob Frost got topup to work with our non-epi data (since topup is designed for epi data). He also used Jon Polimeni's scripts to use fieldmaps to correct the field distortion. Jon found the 2D fieldmap was most accurate, so Rob used that. Its resolution was 1.2mm and 

In summary, Rob found that the match across echoes looks similar after topup and fieldmap corrections. He also corrected the first echoes (echo0) of the pos and neg RO scans (which should align after correction) and generated difference images. This difference looks better in the topup but frequency correction wasn't possible in the fieldmap method because we didn't have dicoms or the data header for the actual scan that ran (not the start+stop one). He and Andre suggested in the future we should acquire a dicom for the streaming scans so we get this info. We can't fairly decide which method is better until we can do the frequency correction in the fieldmap method. We will collect a dicom or data header so we can do the frequency correction with fieldmaps and make a final comparison.

From the MRI side, we typically do multi-echo, multi flip-angle gradient echo FLASH scans, limited by the amount of memory we have in the recon box. Recently we've tried reversing the polarity of the readouts on the echos (so one acquisitions odd/even matches the next one's even/odd). Rob has a custom version of topup (I think) that can do B0 correction using these, although we've also acquired some B0 maps and done the correction that way. I think the jury is still out on which way is better. The multi-echo helps some to reduce the effects of air bubbles and more generally with what is probably iron deposition over most of the cortex, but we also have B1- and B1+ effects. We use birdcage images and 32 channel array images and typically also AFI (actual flip angle imaging) scans to correct them. We haven't quite gotten this down, mostly because I think we need AFI to correct both birdcage and headcoil, then we can use those for B1- (our 7T has been down for some months, slowing us down considerably).



== Sequences ==
In order to achieve the higher resolutions, we've changed the sequences a bit (i.e. recompiled the binaries after modifications) for our studies. The changes are typically minor - allowing larger encoding matrix, adding flexibility to the phase cycling scheme in FISP etc. We've shared the sequences with another site, only our 7 T system is old and runs version B17A of the software. Modifications would need to be made for VE11U (or whatever you're running on the Terra). The 3 T diffusion sequence we're running also runs on VB17A.

We have a master research agreement with Siemens and an IDEA license for the scanner. The license is required to run any custom sequences on the scanner. Then we get an addendum to the agreement for each project (such as the ex vivo imaging project) that names the source code we need from Siemens. If you want to use sequences that we've modified, we can supply them in binary form and you won't require any source code/IP agreement with Siemens - we can supply it to you and it involves a "C2P" agreement which is more of a liability agreement between Siemens, MGH and you. If you want to modify the sequences yourself i.e. if you need the source code, you'd need to negotiate directly with Siemens to get the relevant sequence and/or image reconstruction code. The procedures may be different in Europe, but this is how it works for us.

Almost all the contrast is T2* - T1s are shortened and made much more similar (gm/wm) by fixation



= Notes to sort out =
Fomblin vs. PLP, August 2013 <<BR>> Azma suggested that the reason the Edlow scan is noisier than the Christophe scan is because 1) it was in fomblin and 2) the brain was  smaller and not loading the coil as well. I'm still suspicious that  each flip angle got worse but she said given the above, that would happen.

The Edlow brain required a higher voltage compared to the Christophe  brain (141 vs. 115), the noise covariance was worse (24% vs 16%), and the  SNR was worse (10 vs 15 in optimal SNR). The AFI map also shows the  Edlow brain was getting a slightly higher flip than expected.

I tried to take a look at the previous Edlow brain we did which was also in fomblin but the data doesn't appear to be processed. Louis, do  you have that somewhere other than the expected edlow_001 directory?

Will rescanning the Edlow brain at 250um (it was done at 200um) help enough?  I'm asking Brian if we can put it in plp but I'm guessing the answer  will be no. Azma suggested padding the brain so it is at the center of  the coil instead of just laying on the bottom. If it stays in fomblin,  she also suggested 2 runs of each flip. We can also scan it in her  coil this weekend which will have a tighter fit around the brain but  we run the risk that her coil will break (since it hasn't completed testing)

Connectome woes, Jenn Mcnab's summary on where things were left off before she departed in July 2012:<<BR>> > Hi Jon,  Hi Thomas, > > I've tried everything you've suggested and more and still can't figure > out the ghosting on the 3D-SE segmented EPI sequence for ex vivo imaging > on Bay 8. > > e.g. I've tried among other things: > > -different coils > -PE turned off > -low gain setting > -long TRs > -low flip angles > -different EPI factors > -different resolutions > -different echo spacings > -PE in different orientations. > > So far I can't get rid of or even reduce the ghosting. > > What I have confirmed is that:

> 1) the ghosting is due to an offset between segments, (i.e. it does not > appear to be a problem between even and odd lines).

> 2) the online Siemens recon does not correct phase offsets between segments. However, when I do this offline, > using the raw data, it does not correct the problem. > > 3) the ghosting is least severe at the centerpoint along the partition > encoding direction and progressively worse as you get away from the > center of the partition encoding direction. This could indicate an NCO problem.  > > Any other advice/tips for investigating this further? > > JM

Also attached are some results from one debugging experiment that I ran on the "spaghetti phantom"  (I think that's what we called it).  For this experiment,  I acquired some data with the phase-encoding turned off and plotted  a slice through the middle of k-space for the "would-be PE direction vs. the freq. encoding direction" as well as the "partition-encoding direction vs. the freq.-encoding direction". When the PE is turned off we should only see signal at the center line but as you can see that's not the case (especially when the diffusion gradients are turned on).
