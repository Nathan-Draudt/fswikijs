#acl ExvivoGroup:read,write,delete,revert JeanAugustinack:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''

<<BR>>
== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Exvivo-Coils.aspx
----
<<BR>>
<<BR>>



'''Index''' <<TableOfContents>>

== Coils ==
 * Circle coil - 8.5 cm in diameter
 * Square coil aka Jean's coil
 * 2-turn solenoid ("Big Solenoid") (used for cerebellum) - 10.5 cm in length; 6.5 cm inner diameter
 * 3-turn solenoid ("Small Solenoid") - 4.5 cm in length; 3 cm inner diameter
 * 4-turn solenoid (Andre/Nadine use)
 * 7 channel ec coil array
 * 8 channel MT coil array
 * 2 channel array - 9cm in diameter; 2 cm overlap between array elements; 16 cm total length
 * 4 channel array
 * 32 channel Opt SNR Birdcage Coil - 12 cm length, outer diameter 19.7 cm, 19.3 cm inner diameter
 * New birdcage coil (doen't work) - 18cm length, outer diameter 12.6 cm, 12 cm inner diameter
 * 9.4 T
  * Caravan coil - birdcage coil. 20cm length, outer diameter 11.3cm, inner diameter ~3.4cm
  * Volume coil - volume transmit (?). 28.5 cm length.
  * mouse spine surface coil - 4 channel receive (?). Total coil element length 3.4cm x width 2.7 cm
  * other mouse surface coil #1 - 4 channel (receive)
  * other mouse surface coil #2 


== Coil Code Plugs ==
Maximum voltages that the coil code plugs allow are:

 * 200V for the 30mm small solenoid plug
 * 300V for the 65mm large solenoid plug

== Scan QA Values ==
 * Noise Covariance & scale - lower is better (less than 25% or 2.5 to continue)
 * RSS & Opt SNR - higher is better
 * T2* - higher is better
 * FWHM - lower is better
 * Opt SNR birdcage - should be 7 for the 32 ch exvivo birdcage with a brain & holder inside (but receiving with the birdcage). Anything less than this is a sign of a problem and Azma should be alerted.

Definitions:

 * COV represents the noise levels
 * COF represents noise coupling
  * If a channel shuts off, COV & COF go down
  * If a channel is noisy, COV & max noise level increases but COF may stay the same
  * If the solution used isn't loading the coil, the max noise level will drop while COV & COF will go up
 * RSS & Opt SNR  can be compared to measure noise coupling as the two values would be very different if noise coupling was high
 * Note: If wanted to collect/record the minimum numbers needed, would want COF mag, max noise level, & opt SNR

Values for past scans can be found at:  http://martinos.org/lcngroup  or in the charts below for older coils.

== Voltage Limits ==
The max voltage in bay 5 is 549.393V. The max voltage in bay 8  is ~603.6V. To check this, click in the box for the pulse voltage (in the System tab under the Transmit/Receive tab) and you can see the allowable range of voltages (look at the bar on the bottom of the System box to see how how it can go). You must stay below this max in order to avoid RF clipping which would result in you collecting a flip angle lower than you requested.

In addition to a scanner max voltage, each coil may also have a maximum voltage it can take before it breaks. For the solenoid coils, this is limited when you use the coil plugs. Max values for each coil are listed below:

Coil - max voltage <<BR>>

 * small solenoid - 200V
 * large solenoid - 300V
 * 7 channel ec coil - ?
 * 8 channel MT coil - ?
 * 32 channel exvivo coil - ?
 * 32 channel invivo coil - ?
 * 9.4 coils - ?


== 30mm solenoid coil ==
 * There is a small arrow on the top of the tube where you place the falcon tube. This indicates which way you should slide in the falcon tube
 * When you place the coil in the scanner, the arrow should be pointing left (if you are looking at the bore). This also means that the electronics/wires are closer to the inside of the bore
 * Landmark on the arrow

== EC Coil Scan Data ==
=== 2011 Scans ===
||'''Date''' ||'''Case''' ||'''Birdcage Used''' ||'''Transmit Voltage''' ||'''Noise Covariance''' ||'''Max Noise Level (scale)''' ||'''Averag SNR (rss)''' ||'''T2* of shim''' ||'''FFT scale Factor''' ||'''FWHM''' ||'''Scan Quality''' ||'''Notes''' ||
||2/25/11 ||FHS41_LH ||32ch invivo bc ||232.6V ||1.40e-11 ||3.39e+12 ||tra=9.99/12.79 ||9 ||1.0 ||87.5 || || ||
||3/18/11 ||FHS42_RH ||32ch invivo bc ||250.4V ||1.00e-10 ||7.25e+11 ||tra=6.48/9.25 ||11 ||1.0 ||67.1 || || ||
||4/8/11 ||I34_RH ||32ch invivo bc ||200.8V ||6.70e-11 ||1.11e+12 ||tra=9.74/13.06 ||12 ||1.0 ||128.9 || || ||
||4/22/11 ||I35_RH ||32ch invivo bc ||206.8V ||1.08e-11 ||1.42e+13 ||tra=11.52/14.61 ||7 ||1.0 ||79.2 || || ||
||5/6/11 ||I32_LH ||32ch invivo bc ||169.1V ||6.20e-11 ||3.34e+12 ||tra=14.17/18.35 ||6 ||1.0 ||105.4 || || ||
||5/20/11 ||FHS42_RH ||32ch invivo bc ||299.4V ||8.42e-11 ||2.25e+12 ||tra=29.37/24.29 ||8 ||1.0 ||106.2 || || ||
||6/10/11 ||I33_LH ||32ch invivo bc ||191.4V ||5.34e-11 ||3.27e+12 ||tra=12.20 ||7 ||1.0 ||90.8 || || ||
||6/24/11 ||FHS43_RH ||32ch invivo bc ||251.6V ||7.52e-11 ||2.44e+12 ||sag=23.33/27.83 ||12 ||1.0 ||105.2 || || ||
||7/1/11 ||I33_LH ||32ch invivo bc ||216.3V ||6.27e-11 ||3.52e+12 ||tra=10.70 ||7 ||1.0 ||74.9 || || ||
||10/21/11 ||FHS44_LH ||"mars" ||134.2V ||1.01e-11 ||1.36e+13 ||tra=10.68/13.72 ||8 || ||77.9 ||bad ||first scan with new birdcage "mars" ||
||11/4/11 ||FHS44_LH ||"mars" ||119.9V ||7.13e-11 ||1.88e+12 ||tra=10.92 (opt) ||6 ||1.0 ||102 ||bad || ||
||11/11/11 ||FHS44_LH ||"mars" ||200V ||6.02e-11 ||3.53e+12 ||tra=9.21 (opt) ||5 ||1.0 ||97.6 ||good || ||


=== 2010 Scans ===
||'''Date''' ||'''Case''' ||'''Birdcage Used''' ||'''Transmit Voltage''' ||'''Noise Covariance''' ||'''Max Noise Level (scale)''' ||'''Averag SNR (rss)''' ||'''T2* of shim''' ||'''FFT scale Factor''' ||'''FWHM''' ||'''Scan Quality''' ||'''Notes''' ||
||1/2/10 ||FHS36_LH ||uncovered bc ||270.9V ||2.05e-10 ||4.38e+11 || ||9 ||0.5 ||65.4 || ||ch 7 not working, turned off and scanned with other channels ||
||1/22/10 ||FHS37_RH ||uncovered bc ||321.1V ||4.91e-11 ||2.64e+12 ||tra=7.06, sag=14.59, cor=8.24 ||7 ||0.5 ||64.5 || || ||
||2/5/10 ||FHS38_LH ||uncovered bc ||379.9V ||2.20e-10 ||4.93e+11 ||tra=7.28, sag=15.10, cor=8.71 ||9 ||0.5 ||58.5 || || ||
||2/12/10 ||FHS39_LH ||uncovered bc ||380V ||3.85e-10 ||3.51e+11 ||tra=9.14, sag=18.68, cor=10.49 ||8 ||0.5 ||61.3 || || ||
||2/26/10 ||I_ellen ||uncovered bc ||256V ||1.33e-10 ||5.65e+11 ||tra=10.59, sag=16.96, cor=11.89 ||5 ||0.5 ||82.9 || || ||
||3/5/10 ||FHS39_LH ||uncovered bc ||314.4V ||1.65e-10 ||4.61e+11 ||tra=8.78, sag=17.73, cor=9.16 ||9 ||0.5 ||81.5 || || ||
||3/12/10 ||I_ellen ||uncovered bc ||269.3V ||2.40e-10 ||5.07e+11 ||tra=9.54, sag=16.57, cor=10.98 ||10 ||0.5 ||65.9 || || ||
||4/9/10 ||FHS38_LH ||uncovered bc ||284.2V ||2.46e-10 ||5.44e+11 ||tra=7.15, sag=14.47, cor=9.28 ||8 ||0.5 ||64.4 || || ||
||7/30/10 ||I30_LH ||uncovered bc ||194.9V ||2.31e-10 ||6.54e+11 ||tra=7.05/10.27 (rss/opt) ||5 ||0.5 ||160.5 || || ||
||8/26/10 ||I30_LH ||uncovered bc ||174.9V ||9.99e-11 ||1.06e+12 ||tra=11.12/14.11 ||12 ||0.5 ||52.3 || || ||
||11/5/10 ||FHS40 ||uncovered bc ||224.4V ||1.17e-10 ||6.69e+11 ||tra=7.77/1029 ||3 ||0.5 ||109.3 || || ||


=== 2009 Scans ===
||'''Date''' ||'''Case''' ||'''Birdcage Used''' ||'''Transmit Voltage''' ||'''Noise Covariance''' ||'''Max Noise Level (scale)''' ||'''Averag SNR (rss)''' ||'''T2* of shim''' ||'''FFT scale Factor''' ||'''FWHM''' ||'''Scan Quality''' ||'''Notes''' ||
||3/13/09 ||I29 ||regular bc ||144.6V ||1.83e-10 ||6.62e+11 ||tra=11.98, sag=19.13, cor=13.12 ||6 ||0.1 ||105.6 || || ||
||7/17/09 ||FHS29_LH ||uncovered bc ||315.7V ||1.76e-10 ||7.08e+11 ||tra=8.48, sag=18, cor=11.46 ||12 ||0.5 ||46.8 || || ||
||7/31/09 ||FHS30_RH ||uncovered bc ||320.7V ||2.35e-10 ||9.75e+11 ||tra=8.53, sag=19.79, cor=11.18 ||6 ||0.5 ||85.5 || || ||
||8/14/09 ||FHS31 ||uncovered bc ||235.5V ||2.91e-10 ||9.20e+11 ||tra=8.98, sag=19.32, cor=12.66 ||7 ||0.5 ||91.6 || || ||
||9/25/09 ||FHS32_LH ||uncovered bc ||278.6V ||1.98e-10 ||7.29e+11 ||tra=8.12, sag=17.13, cor=9.91 ||7 ||0.5 ||69.7 || ||News: covered birdcage is worse than uncovered birdcage ||
||10/23/09 ||FHS33_LH ||uncovered bc ||258.6V ||2.22e-10 ||3.69e+11 ||tra=6.01, sag=12.15, cor=8.27 ||6 ||0.5 ||90.9 || || ||
||11/20/09 ||FHS34_LH ||uncovered bc ||239.4V ||3.00e-10 ||4.66e+11 ||tra=7.21, sag=13.24, cor=8.06 ||6 ||0.5 ||71.5 || || ||
||12/4/09 ||FHS35_RH ||uncovered bc ||342.9V ||2.20e-10 ||4.5e+12 ||tra=7.55, sag=17.15, cor=9.81 ||13 ||0.5 ||93.3 || || ||
||12/18/09 ||FHS37_RH ||uncovered bc ||285.3V ||2.77e-10 ||3.70e+11 ||tra=5.41, sag=12.86, cor=8.57 ||4 ||0.3 ||206.5 || || ||
||12/20/09 ||FHS34_LH ||uncovered bc ||290V ||2.24e-10 ||5.07e+11 ||tra=8.9, sag=17.56, cor=9.29 ||6 ||0.5 ||82.5 || || ||
||12/31/09 ||FHS36_RH ||uncovered bc ||292.4V ||2.72e-10 ||3.24e+11 ||tra=6.84, sag=11.22, cor=7.01 ||3 ||0.5 ||214.8 || || ||


=== 2008 Scans ===
||'''Date''' ||'''Case''' ||'''Birdcage Used''' ||'''Transmit Voltage''' ||'''Noise Covariance''' ||'''Max Noise Level (scale)''' ||'''Averag SNR (rss)''' ||'''T2* of shim''' ||'''FFT scale Factor''' ||'''FWHM''' ||'''Scan Quality''' ||'''Notes''' ||
||3/14/08 ||FHS18 ||regular bc ||267.7V || || || ||11 ||0.1 ||47.6 || || ||
||3/28/08 ||FHS19 ||regular bc ||284V ||8e-11 || ||tra=15, sag=31, cor=21 ||4 ||99 || || || ||
||4/11/08 ||FHS19_thalamus ||regular bc ||280V ||8.32e-11 ||1.41e+12 ||tra=5.06, sag=2.74, cor=2.75 ||7 ||0.1 ||74.1 || || ||
||4/13/08 ||FHS18_thalamus ||regular bc ||280V ||7.65e-11 ||1.51e+12 ||tra=13.42, sag=6.95, cor=2.88 ||9 ||0.1 ||62.9 || || ||
||4/18/08 ||FHS19 ||regular bc ||277.4V ||1.31e-10 ||4.38e+11 ||tra=13, sag=15, cor=18 ||11 ||0.26 ||53.3 || || ||
||6/6/08 ||G7_RH ||regular bc ||259.8V ||8.25e-11 ||1.55e+12 ||tra=16.18, sag=25.76. cor=18.22 ||11 ||2.0 ||52.5 || || ||
||6/20/08 ||I27_LH ||regular bc ||273.6V ||1.33e-10 ||7.10e+12 ||tra=13, sag=21.69, cor=15.64 ||10 ||2.0 ||66.9 || || ||
||7/18/08 ||FHS20 ||regular bc ||182.6V ||1.38e-10 ||7.82e+11 ||tra=12.38, sag=24.81, cor=17.46 ||11 ||0.1 ||50.8 || || ||
||7/21/08 ||FHS20 ||regular bc ||191.6V ||7.97e-9 ||2.57e+10 ||tra=4.30, sag=5.10, cor=3.15 ||8 || ||60.3 || || ||
||8/2/08 ||I28_LH ||regular bc ||376.1V ||2.3e-10 ||5.98e+11 ||tra=11.77, sag=22.54, cor=16.52 ||2 || ||237.6 || || ||
||8/15/08 ||I28_LH ||regular bc ||216.9V ||1.02e-10 ||1.03e+12 ||tra=11.41, sag=16.69, cor=12.59 ||8 ||0.1 ||87.2 || ||bad scan, probably due to broken interface box ||
||9/9/08 ||I28_RH ||regular bc ||220.4V ||1.13e-10 ||1.06e+12 ||tra=9.25, sag=16.34, cor=11.16 ||10 ||0.1 ||57.2 || || ||
||9/12/08 ||I29_RH ||regular bc ||225.9V ||1.27e-10 ||8.17e+11 ||tra=9.99, sag=13.19, cor=10.21 ||6 ||0.1 ||85.5 || || ||
||9/14/08 ||FHS21 ||regular bc ||215.9V ||1.15e-10 ||1.04e+12 ||tra=13.14, sag=25.31, cor=17.89 ||7 ||0.5 ||80.4 || || ||
||10/3/08 ||FHS22 ||regular bc ||192.2 ||1.34e-10 ||9.76e+11 ||tra=11.32, sag=19.94, cor=14.64 ||7 ||0.1 ||81.9 || || ||
||10/17/08 ||I28_RH ||regular bc ||188.1V ||1.49e-10 ||4.57e+11 ||tra=8.76, sag=15.07, cor=10.47 ||11 ||0.1 ||52.4 || || ||
||10/24/08 ||I29_RH ||regular bc ||173.4V ||9.53e-11 ||7.90e+11 ||tra=10.34, sag=13.77, cor=11.04 ||9 ||0.1 ||66.9 || || ||


== MT Single Channel Circle Coil Scan Data ==
||'''Date''' ||'''Case''' ||'''Match''' ||'''Transmit Voltage''' ||'''Noise Covariance (COVmtx_mag)''' ||'''Max Noise Level (scale)''' ||'''Average SNR (average/max)''' ||'''T2* of shim''' ||'''FWHM''' ||'''FFT scale Factor''' ||'''Scan Quality''' ||'''Notes''' ||
||5/7/10 ||MT13_FHS38 ||-26dB ||69.8V ||3.57e-10 ||2.80e+12 ||5.51/168.44 ||5 ||116.6 || ||a bit blurry, separating echoes when creating pmaps will help ||started plugging TR switch into bottom plug of interface box ||
||9/24/10 ||MT12_FHS37 ||-22.5dB ||40.8V ||9.66e-10 ||1.03e+12 ||3.16/120.53 ||7 ||76.9 ||0.5 ||good; pia left on for scan || ||
||10/22/10 ||MT7_MGH ||-23dB ||35.4V ||7.74e-10 ||1.29e+12 ||4.79/215.94 ||7 ||143.4 ||0.5 ||excellent || ||
||12/17/10 ||MT13_FHS38 ||-25dB ||48.1V ||2.39e-10 ||4.19e+12 ||1.21/72.04 ||7 ||176.5 ||1.0 ||good; some artifacts, probably caused by the bag ||use FFT of 1.0 on MT scans from now on ||
||1/14/11 ||MT14_MGH ||-34dB ||36.5V ||4.06e-10 || ||4.78/236.82 ||4 ||141.7 ||1.0 ||good; some bubbles and bag artifacts || ||
||1/28/11 ||MT12_FHS37 ||-11.7dB ||42.9V ||4.13e-10 ||2.42e+12 ||3.92/174.10 ||3 ||100.4 ||1.0 || || ||
||2/11/11 ||MT13_FHS38 ||-32dB ||28.5V ||2.67e-10 || ||3.90/227.91 ||7 ||116.2 ||1.0 ||cannot allocate memory when trying to open in freeview || ||
||7/15/11 ||MT15_FHS42 ||-11.8dB ||49.4V ||2.16e-10 ||4.64e+12 ||4.24/140.47 ||10 ||60.4 ||1.0 ||fair; more noisy than previous scans || ||
||8/25/11 ||MT16_I27 ||-16dB ||41.3V ||2.62e-10 ||3.82e+12 ||7.82/256.39 ||3 ||121.2 ||1.0 ||good || ||
||9/9/11 ||MT17_I12 ||-38dB ||149.4V ||1.55e-10 ||5.40e+12 ||4.40/155.32 ||3 ||125.2 ||1.0 ||fair; not much contrast to see MT ||bandwidth: 160 to 170 ||
||11/18/11 ||MT16_I27 ||-14.8dB ||89.7V ||3.04e-12 ||3.29e+14 ||5.50/266.08 ||18 ||70.5 ||1.0 ||poor; data unusable ||runs were noisy ||


== Large (2 turn) Solenoid Scan Data (7T) ==
||'''Date''' ||'''Case''' ||'''Match''' ||'''Transmit Voltage''' ||'''Noise Covariance (COVmtx_mag)''' ||'''Max Noise Level (scale)''' ||'''Average SNR''' ||'''T2* of shim''' ||'''FWHM''' ||'''FFT scale Factor''' ||'''Scan Quality''' ||'''Notes''' ||
||5/9/08 ||FHS_MT2 ||-23dB ||108V ||5.40e-10 ||1.85e+12 ||tra=12.23, sag=9.56, cor=12.32 (rss) ||7 ||108.8 || || || ||
||7/3/08 ||I26_RT ||-20dB ||104.7V ||n/a ||n/a ||n/a ||3 ||816.0 ||0.1 || || ||
||8/19/08 ||FHS_MT3 ||-23dB ||60.6V ||n/a ||n/a ||n/a ||6 ||108.8 || || || ||
||8/29/08 ||FHS_MT3 ||-17dB ||107.9V ||n/a ||n/a ||tra=9.49, sag=9.06, cor=11.24 ||n/a ||n/a ||0.1 || || ||
||9/19/08 ||FHS_MT4 ||-24dB ||74.4V ||n/a ||n/a ||n/a ||n/a ||n/a ||0.5 || || ||
||4/24/09 ||I29_RT ||-24.5dB ||92V ||n/a ||n/a ||tra=10.78, sag=11.37, cor=7.81 (rss) ||2 ||325.8 ||0.1 || || ||
||6/5/09 ||I29_RT ||-17.9dB ||102.4V ||n/a ||n/a ||tra=11.25, sag=9.66 , cor=12.30 (rss) ||8 ||138.7 ||0.1 || || ||
||6/17/09 ||A21 ||-18dB ||136.2V ||n/a ||n/a ||tra=5.71, sag=7.64, cor=4.08 ||10 ||885.2 ||0.1 || || ||
||1/29/10 ||Twin A ||-35dB ||101.2V ||n/a ||n/a ||tra=11.35, sag=9.69, cor=9.53 (rss) ||6 ||91.4 ||0.2 || ||in fomblin ||
||2/19/10 ||Twin A ||-31dB ||37.5V ||n/a ||n/a ||tra=7.57, sag=9.36, cor=8.40 (opt) ||11 ||151.3 ||0.5 || ||in fomblin ||
||4/21/10 ||MT11 ||-15dB ||86.1V ||n/a ||n/a ||tra=6.62, sag=7.04, cor=7.30 ||2 ||153.3 ||1.0 || || ||
||4/23/10 ||MT11 ||-15dB ||91.5V ||n/a ||n/a ||tra=7.56, sag=9.53, cor=8.44 ||5 ||229.5 ||1.0 || || ||
||5/13/10 ||allen_19wg ||-15.5dB ||82.9V ||n/a ||n/a ||n/a ||6 ||197.2 ||1.0 || || ||
||5/21/10 ||allen_22wg ||-36.5dB ||43.9V ||n/a ||n/a ||n/a ||n/a ||n/a ||0.2 || || ||
||5/28/10 ||allen_19wg ||-35dB ||26V ||n/a ||tra=119.50, sag=126.67, cor=132.12 ||tra=11.81, sag=9.73, cor=9.12 ||8 ||92.7 ||0.2 || || ||
||6/4/10 ||allen_22wg ||-19dB ||45.2V ||n/a ||tra=126.22, sag=133.05, cor=88.84 ||tra=9.0, sag=8.49, cor=8.65 ||5 ||88.9 ||0.2 || || ||
||6/5/10 ||allen_22wg ||-19dB ||47.1V ||n/a ||tra=125.09, sag=128.36, cor=83.72 ||tra=8.81, sag=7.80, cor=7.96 ||5 ||87.1 ||0.2 || || ||
||6/20/10 ||allen_19wg ||-36dB ||24.6V ||8.35e-11 ||1.20e+13 ||tra=9.56 ||n/a ||n/a ||0.2 || || ||
||7/9/10 ||MT13_FHS38 ||-14.9dB ||31.5V ||n/a ||n/a ||tra=9.18, sag=8.52, cor=9.97 ||3 ||124 ||0.5 || || ||
||7/23/10 ||allen_22wg ||-16.3dB ||53.6V ||6.89e-11 ||1.45e+13 ||tra=10.70 ||10 ||58.7 ||0.2 || || ||
||9/2/10 ||MT13 ||-35dB ||34.4V ||1.02e-10 ||9.85e+12 ||tra=8.53 ||6 ||162.9 ||1.0 || || ||
||9/7/10 ||allen_21wg ||-30dB ||71.3V ||7.12e-11 ||1.40e+13 ||tra=11.21 ||10 ||58.9 ||1.0 || ||in agarose ||
||10/8/10 ||allen_20wg ||-50dB ||36.2V ||9.18e-11 ||1.09e+13 ||tra=8.82 ||9 ||71.5 ||0.2 || || ||


== Small Solenoid Scan Data ==
=== 2011 Scans ===
||'''Date''' ||'''Case''' ||'''Match''' ||'''Transmit Voltage''' ||'''Noise Covariance (COVmtx_mag)''' ||'''Max Noise Level (scale)''' ||'''Average SNR''' ||'''T2* of shim''' ||'''FWHM''' ||'''FFT scale Factor''' ||'''Scan Quality''' ||'''Notes''' ||
||1/19/11 ||I12_mtl ||-23dB ||5.7V || || ||tra=5.40 ||19 ||33.8 ||3 || || ||
||1/26/11 ||A51_mtl ||-32dB ||8.8V || || ||tra=5.36 ||20 ||50.1 ||3 || || ||
||2/03/11 ||A45_mtl ||-34dB ||8V || || ||tra=5.51 ||20 ||43.6 ||3 || || ||
||2/16/11 ||A44_mtl ||-37dB ||6.2V || || ||tra=8.68 ||24 ||23.1 ||3 || || ||
||3/09/11 ||A45_mtl ||-32dB ||7V || || ||tra=8.15 ||12 ||44.6 ||3 || || ||
||2/23/11 ||A40_mtl ||-32dB ||7.2V || || ||tra=5.87 ||23 ||25.6 ||3 || || ||
||3/02/11 ||A46_mtl ||-32dB ||6.4V || || || ||22 ||54.2 ||3 || || ||
||3/08/11 ||A52_mtl ||-31dB ||6.9V || || ||tra=7.83 ||20 ||40.6 ||3 || || ||
||3/16/11 ||A53_mtl ||-32dB ||7.1V || || ||tra=7.86 ||20 ||31.8 ||3 || || ||
||3/23/11 ||I26 ||-10dB ||4.5V || || ||tra=7.7 ||14 ||46.3 ||3 || || ||
||3/30/11 ||I26 ||-10dB ||4.6V || || ||tra=6.76 ||20 ||158.2 ||3 || || ||
||4/01/11 ||I27 ||-9dB ||3.9V || || ||tra=5.06 ||21 ||34.4 ||3 || || ||
||4/06/11 ||I31_mtl ||-24dB ||5.9V || || ||tra=8.34 ||19 ||36 ||3 || || ||
||4/20/11 ||A52 ||-32dB ||7.4V || || ||tra=6.95 ||21 ||34.9 ||3 || || ||
||4/27/11 ||I34_mtl ||-33dB ||6.5V || || ||tra=5.19 ||20 ||72.6 ||3 || || ||
||5/04/11 ||A51 ||-32dB ||7.3V || || ||tra=7.03 ||21 ||71.8 ||3 || || ||
||5/05/11 ||A53 ||-41dB ||7.8V || || ||tra=6.24 ||21 ||37.2 ||3 || || ||
||5/09/11 ||A53 ||-42dB ||6.9V || || ||tra=7.40 ||20 ||37.2 ||3 || || ||
||5/18/11 ||I34 ||-34dB ||5.9V || || ||tra=9.59 ||20 ||70.4 ||3 || || ||
||5/25/11 ||I34 ||-34dB ||5.9V || || ||tra=7.94 ||20 ||63.7 ||3 || || ||
||6/01/11 ||A55_mtl ||-32dB ||7.4V || || ||tra=5.62 ||20 ||71.2 ||3 || || ||
||6/08/11 ||A55 ||-32dB ||7.6V || || ||tra=7.78 ||21 ||33.1 ||3 || || ||
||6/15/11 ||A54_mtl ||-32dB ||7.1V || || ||tra=8.87 ||20 ||81.7 ||3 || || ||
||6/22/11 ||A54 ||-32dB ||7.7V || || ||tra=7.21 ||21 ||30.7 ||3 || || ||
||6/30/11 ||I34_mtl ||-12dB ||4.9V || || ||tra=6.85 ||20 ||31.7 ||3 || || ||
||7/06/11 ||I31_mtl ||-12dB ||4.8V || || ||tra=6.06 ||20 ||36.9 ||3 || || ||
||7/12/11 ||I31 ||-33dB ||6.5V || || ||tra=4.46 ||20 ||39.7 ||3 || || ||
||7/20/11 ||A56_mtl ||-28dB ||6.9V || || ||tra=7.35 ||21 ||80 ||3 || || ||
||7/27/11 ||A56 ||-28dB ||6.8V || || ||tra=7.07 ||21 ||88.6 ||3 || || ||
||8/03/11 ||A45 ||-32dB ||7.0V || || ||tra=5.91 ||21 ||40.7 ||3 || || ||
||8/10/11 ||A38 ||-36dB ||7.4V || || ||tra=8.11 ||21 ||43.2 ||3 || || ||
||8/11/11 ||A54_mtl ||-22dB ||2.7V ||1.43e-10 ||7.01e+12 ||tra=2.95 ||20 ||47.5 ||3 || || ||
||8/17/11 ||A38 ||-27dB ||3.1V || || ||tra=2.73 ||19 ||35 ||3 || || ||
||8/26/11 ||I30 ||-32dB ||6.4V || || ||tra=7.26 ||20 ||59.1 ||3 || || ||
||8/31/11 ||I20 ||-39dB ||6.6V || || ||tra=5.89 ||20 ||37.3 ||3 || || ||
||9/07/11 ||A56 ||-21.3dB ||3.4V || || ||tra=4.58 ||22 ||31.9 ||3 || || ||
||9/14/11 ||A52 ||-22dB ||4V || || ||tra=5.80 ||21 ||63.9 ||3 || || ||
||9/21/11 ||A17 ||-30.1dB ||6.9V || || ||tra=8.13 ||20 ||108.3 ||3 || || ||
||9/28/11 ||A21 ||-27dB ||6.9V || || ||tra=8.98 ||6 ||86.1 ||3 || || ||
||10/12/11 ||A46 ||-31dB ||6.2V ||4.28e-11 ||2.33e+13 ||tra=9.43 ||20 ||87.6 ||3 || || ||
||10/18/11 ||G10_RH ||-20dB ||2.7V ||2.46e-9 ||4.06e+11 ||tra=1.71 ||20 ||54.4 ||3 || || ||
||10/19/11 ||G10_RH ||-34dB ||6.1V ||1.28e-9 ||7.81e+11 ||tra=1.53 ||21 ||60.1 ||3 || || ||
||10/26/11 ||A47_mtl ||-37dB ||6.8V ||7.56e-9 ||1.32e+11 ||tra=.75 ||20 ||84.5 ||3 || || ||
||11/02/11 ||A47_mtl ||-30dB ||6V ||1.01e-10 ||9.95e+12 ||tra=1.55 ||15 ||70.3 ||3 || || ||
||11/09/11 ||A57_mtl ||-30dB ||36V ||5.36e-11 ||1.87e+13 ||tra=8.52 ||21 ||67.1 ||3 || || ||
||11/15/11 ||A61_mtl ||-33dB ||41.1V ||8.11e-11 ||1.23e+13 ||tra=5.63 ||21 ||64.1 ||3 || || ||
||11/16/11 ||A58 ||-30dB ||35.5V ||5.32e-11 ||1.88e+13 ||tra=7.68 ||21 ||84.3 ||3 || || ||


=== 2010 Scans ===
||'''Date''' ||'''Case''' ||'''Match''' ||'''Transmit Voltage''' ||'''Noise Covariance (COVmtx_mag)''' ||'''Max Noise Level (scale)''' ||'''Average SNR''' ||'''T2* of shim''' ||'''FWHM''' ||'''FFT scale Factor''' ||'''Scan Quality''' ||'''Notes''' ||
||1/06/10 ||IA596_mtl ||-9dB ||10.1V ||n/a ||n/a ||tra=8.48, sag=5.34, cor=8.15 ||12 ||169.6 ||0.2 || || ||
||1/07/10 ||IA610_mtl ||-8dB ||7.4V ||n/a ||n/a ||tra=4.66, sag=3.80, cor=4.57 ||5 ||294 ||0.2 || || ||
||1/08/10 ||IA600_mtl ||-7dB ||12V ||n/a ||n/a ||tra=7.64, sag=5.56, cor=6.76 ||5 ||95 ||0.2 || || ||
||1/08/10 ||IA579_mtl ||-7dB ||11V ||n/a ||n/a ||tra=7.04, sag=5.41, cor=6.97 ||10 ||187.6 ||0.2 || || ||
||1/09/10 ||IA586_mtl ||-11dB ||10V ||n/a ||n/a ||tra=6.27, sag=4.70 ||1 ||151.7 ||0.2 || || ||
||1/09/10 ||IA585_mtl ||-12dB ||7.7V ||n/a ||n/a ||tra=6.01, sag=5, cor=6.65 ||9 ||62.3 ||0.2 || || ||
||1/13/10 ||IA621_mtl ||-10dB ||10.2V ||n/a ||n/a ||tra=5.63, sag=3.79, cor=4.95 ||5 ||196.1 ||0.2 || || ||
||1/13/10 ||IA591_mtl ||-9dB ||11V ||n/a ||n/a ||tra=3.97, sag=3.82, cor=3.91 ||7 ||72.2 ||0.2 || || ||
||1/14/10 ||IA685_mtl ||-8dB ||14V ||n/a ||n/a ||tra=6.89, sag=5.05, cor=6.70 ||4 ||228.1 ||0.2 || || ||
||1/15/10 ||I26_V2 ||-9dB ||13V ||n/a ||n/a ||tra=5.35, sag=4.07, cor=9.01 ||6 ||84.4 ||0.2 || || ||
||1/20/10 ||IA436_mtl ||-13dB ||17.6V ||n/a ||n/a ||tra=4.86, sag=4.82, cor=5.52 ||12 ||118.3 ||0.2 || || ||
||1/27/10 ||IA635_mtl ||-9.5dB ||9.9V ||n/a ||n/a ||tra=3.40, sag=3.14, cor=3.28 ||6 ||94.8 ||0.2 || || ||
||2/03/10 ||IA436_mtl ||-10dB ||14V ||n/a ||n/a ||tra=4.91, sag=5.35, cor=6.05 ||4 ||102.7 ||0.2 || || ||
||3/03/10 ||A35_mtl ||-28dB ||20.6V ||n/a ||n/a ||tra=9.23, sag=5.48, cor=9.07 ||15 ||36.3 ||0.2 || || ||
||3/10/10 ||A35_mtl ||-32dB ||17.3V ||n/a ||n/a ||tra=8, sag=6.19, cor=7.65 ||10 ||50.4 ||0.2 || || ||
||3/24/10 ||I26_mtl ||-30dB ||14.6V ||n/a ||n/a ||tra=6.34, sag=4.13, cor=6.51 ||7 ||71.5 ||0.2 || || ||
||4/07/10 ||I21_mtl ||-19dB ||8.2V ||n/a ||n/a ||tra=5.94, sag=3.10, cor=4.99 ||10 ||55.6 ||0.2 || || ||
||4/14/10 ||I27_mtl ||-14dB ||12V ||n/a ||n/a ||tra=2.05, sag=1.20, cor=2.15 ||13 ||40.1 ||0.2 || || ||
||4/28/10 ||I29_mtl ||-18dB ||8.3V ||n/a ||n/a ||tra=6.94, sag=5.02, cor=8.12 ||6 ||90.6 ||0.2 || || ||
||5/05/10 ||I20_mtl ||-11dB ||10.9V ||n/a ||n/a ||tra=6.26, sag=3.45, cor=5.0 ||6 ||75.1 ||0.2 || || ||
||5/12/10 ||I20_mtl ||-27dB ||10.7V ||n/a ||n/a ||tra=8.69, sag=5.22, cor=7.92 ||10 ||53.5 ||0.2 || || ||
||5/19/10 ||A36_mtl ||-20dB ||14.4V ||n/a ||n/a ||tra=8.28, sag=5, cor=8.13 ||13 ||37.3 ||0.2 || || ||
||5/26/10 ||MT10_FHS_block3 ||-13dB ||7.2V ||n/a ||n/a ||tra=7.09, sag=4.75, cor=7.53 ||9 ||60.6 ||0.2 || ||connected the transmitter part of the coil to the bottom connector of the 8ch interface box instead of the usual blue taped connector ||
||6/02/10 ||I28_mtl ||-21dB ||6.5V ||n/a ||n/a ||tra=8.30, sag=4.62, cor=8.44 ||9 ||64 ||0.2 || || ||
||6/23/10 ||I10 ||-27dB ||6.8V ||n/a ||n/a ||tra=7.52, sag=4.40, cor=6.70 ||6 ||81.4 ||0.2 || || ||
||7/10/10 ||I11 ||-33dB ||6.7V ||n/a ||n/a ||tra=7.28, sag=4.16, cor=6.32 ||7 ||75.2 ||0.2 || || ||
||7/21/10 ||I27 ||-23dB ||3.8V ||8.43e-11 ||1.17e+13 ||tra=1.20 ||9 ||761.6 ||0.2 || || ||
||7/28/10 ||A37_mtl ||-26dB || ||n/a ||n/a ||tra=6.35 ||11 ||53.7 ||0.2 || || ||
||8/03/10 ||I29 ||-12dB || ||n/a ||n/a ||tra=5.50 ||6 ||72.6 ||0.2 || || ||
||8/10/10 ||I9 ||-37dB ||10.2V ||n/a ||n/a |||tra=3.70 ||12 ||49 ||0.2 || || ||
||8/25/10 ||I9 ||-18dB ||6.3V ||n/a ||n/a ||tra=6.06 || || ||0.2 || || ||
||9/01/10 ||A27_mtl ||-26dB ||10.8V ||n/a ||n/a ||tra=9.45 ||15 ||37 ||0.2 || || ||
||9/8/10 ||A26_mtl ||-20dB ||8.1V ||n/a ||n/a || ||20 ||25.5 ||0.1 || || ||
||9/15/10 ||I30_mtl ||-30dB ||7.4V ||n/a ||n/a ||tra=5.29 ||6 ||76.8 ||0.2 || || ||
||9/22/10 ||I23_mtl ||-29dB ||9.4V ||n/a ||n/a ||tra=5.49 ||12 ||41.3 ||0.2 || || ||
||9/29/10 ||I23_mtl ||-13dB ||5.9V ||n/a ||n/a ||tra=5.37 ||8 ||65.2 ||0.2 || || ||
||10/6/10 ||I27 ||-15dB ||8.3V ||n/a ||n/a ||tra=2.60 ||7 ||70.1 ||0.2 || || ||
||10/13/10 ||I23 ||-29dB ||3.8V ||n/a ||n/a ||tra-7.58 ||9 ||59.5 ||0.2 || || ||
||10/20/10 ||I29 ||-23dB ||11V ||n/a ||n/a ||tra=2.02 ||7 ||67.4 ||0.2 || || ||
||10/27/10 ||I30 ||-29dB ||4.8V ||n/a ||n/a ||tra=4.53 ||7 ||75.3 ||0.2 || || ||
||11/3/10 ||I30_mtl ||-23dB ||9.9V ||n/a ||n/a ||tra=3.46 ||4 ||96.6 ||0.2 || || ||
||11/10/10 ||A38_mtl ||-16dB ||8.7V ||n/a ||n/a ||tra=6.20 ||6 ||76 ||0.2 || || ||
||12/08/10 ||I12_mtl ||-28dB ||9V ||n/a ||n/a ||tra=5.16 || || ||4 || || ||
||12/15/10 ||A50_ant_mtl ||-18dB ||7V ||n/a ||n/a |||tra=6.18 || || ||3 || || ||
||12/22/10 ||A50_pos_mtl ||-32dB ||7V ||n/a ||n/a ||tra=7.33 || || ||3 || || ||


=== 2009 Scans ===
||'''Date''' ||'''Case''' ||'''Match''' ||'''Transmit Voltage''' ||'''Noise Covariance (COVmtx_mag)''' ||'''Max Noise Level (scale)''' ||'''Average SNR''' ||'''T2* of shim''' ||'''FWHM''' ||'''FFT scale Factor''' ||'''Scan Quality''' ||'''Notes''' ||
||1/16/08 ||I26_mtl ||-15.7dB ||11.6V ||n/a ||n/a ||tra=9.96, sag=6.83, cor=10.53 (opt) ||10 ||60.3 ||0.2 || || ||
||2/5/09 ||I26_mtl ||-29dB ||15.6V ||n/a ||n/a ||tra=12.42, sag=8.19, cor=12.48 (opt) ||9 ||56.6 ||0.1 || || ||
||2/11/09 ||AD1352_mtl ||-29dB ||14.1V ||n/a ||n/a ||tra=5.54, sag=4.45, cor=5.77 (opt) ||9 ||65.3 ||0.2 || || ||
||3/11/09 ||A23_mtl ||-30dB ||14.6V ||n/a ||n/a ||tra=7.89, sag=6.24, cor=7.69 (opt) ||14 ||40 ||0.2 || || ||
||3/18/09 ||A24_mtl ||-31dB ||15V ||n/a ||n/a ||tra=6.56, sag=5.35, cor=7.8 (opt) ||7 ||84.4 ||0.2 || || ||
||3/25/09 ||A24_mtl ||-21dB ||15V ||n/a ||n/a ||tra=7.01, sag=5.36, cor=6.80 ||6 ||85.8 ||0.2 || || ||
||4/1/09 ||A23_mtl ||-25dB ||15.9V ||n/a ||n/a ||tra=4.99, sag=4.58, cor=5.99 (opt) ||6 ||127.7 ||0.2 || || ||
||4/8/09 ||A25_mtl ||-30dB ||15.6V ||n/a ||n/a ||tra=5.82, sag=3.88, cor=6.19 (opt) ||16 ||33.7 ||0.2 || || ||
||5/20/09 ||A29_mtl ||-27dB ||12V ||n/a ||n/a ||tra=7.08, sag=5.45, cor=8.16 (opt) ||9 ||58.7 ||0.3 || || ||
||6/10/09 ||A30_mtl ||-36dB ||14.1V ||n/a ||n/a ||tra=7.65, sag=4.96, cor=6.92 (opt) ||14 ||35.3 ||0.2 || || ||
||6/24/09 ||A31_mtl ||-30dB ||14.4V ||n/a ||n/a ||tra=5.78, sag=5.25, cor=6.48 ||12 ||62.2 ||0.2 || || ||
||7/1/09 ||A32_mtl ||-29dB ||14V ||n/a ||n/a ||tra=5.17, sag=4.53, cor=4.80 ||6 ||94.9 ||0.2 || || ||
||7/8/09 ||A33_mtl ||-25dB ||14.3V ||n/a ||n/a ||tra=5.13, sag=5, cor=5.76 ||5 ||138.8 ||0.2 || || ||
||7/22/09 ||A28_mtl ||-23dB ||15.8V ||n/a ||n/a ||tra=7.06, sag=4.88, cor=7.25 ||7 ||149.8 ||0.2 || || ||
||7/29/09 ||A21_mtl ||-31dB ||20V ||n/a ||n/a ||tra=90.4, sag=3.53, cor=4.95 ||7 ||175.7 ||0.2 || || ||
||8/5/09 ||I27_mtl ||-32dB ||20.4V ||n/a ||n/a ||tra=8.19, sag=5.24, cor=7.83 ||13 ||154.1 ||0.2 || || ||
||8/12/09 ||I21_mtl ||-24dB ||14V ||n/a ||n/a ||tra=8.05, sag=4.80, cor=7.56 ||1 ||135.5 ||0.2 || || ||
||8/19/09 ||I21_mtl ||-24dB ||14.8V ||n/a ||n/a ||tra=7.92, sag=4.58, cor=7.68 ||13 ||44.2 ||0.2 || || ||
||8/26/09 ||MT4 ||-25dB ||19.1V ||n/a ||n/a ||tra=6.31, sag=4.61, cor=7.01 ||12 ||44.8 ||0.2 || || ||
||9/2/09 ||A22_mtl ||-26dB ||16.2V ||n/a ||n/a ||tra=7.99, sag=4.87, cor=7.76 ||13 ||40 ||0.2 || || ||
||9/9/09 ||MT4 ||-19dB ||17.1V ||n/a ||n/a ||tra=7.44, sag=5.33, cor=8.74 ||16 ||102.4 ||0.2 || || ||
||9/17/09 ||A22_mtl ||-32dB ||17.2V ||n/a ||n/a ||tra=8.24, sag=4.85, cor=7.70 ||15 ||38 ||0.2 || ||scan stopped after 1st run because of shim error ||
||9/23/09 ||A22_mtl ||-32dB ||19.9V ||n/a ||n/a ||tra=5.99, sag=4.23, cor=6.04 ||12 ||123.7 ||0.2 || || ||
||10/01/09 ||MT8_MGH ||-24dB ||16.2V ||n/a ||n/a ||tra=8.02, sag=4.76, cor=7.39 ||13 ||42.9 ||0.2 || || ||
||10/7/09 ||A21_mtl ||-31dB ||22.8V ||n/a ||n/a ||tra=7.35, sag=3.91, cor=6.66 ||14 ||108.3 ||0.2 || || ||
||10/14/09 ||MT9_MGH ||-26dB ||16.3V ||n/a ||n/a ||tra=7.69, sag=4.62, cor=7.62 ||25 ||112.6 ||0.2 || || ||
||10/21/09 ||A34_mtl ||-30dB ||16V ||n/a ||n/a ||tra=8.06, sag=5.22, cor=8.00 ||1 ||111.1 ||0.2 || || ||
||10/28/09 ||MT5_MGH ||-22dB ||19.8V ||n/a ||n/a ||tra=9.6, sag=5.7, cor=9.12 ||14 ||39.7 ||0.2 || || ||
||11/04/09 ||MT6_MGH ||-15dB ||16.6V ||n/a ||n/a ||tra=8.06, sag=4.85, cor=7.70 ||12 ||44.9 ||0.2 || || ||
||11/11/09 ||I29_mtl ||-23dB ||25V ||n/a ||n/a ||tra=2.49, sag=1.65, cor=2.55 ||6 ||96.3 ||0.2 || ||force applied 25V, TX adjust map showed a higher voltage ||
||11/18/09 ||I29_mtl ||-25dB ||16.5V ||n/a ||n/a ||tra=7.40, sag=5.14, cor=8.06 ||6 ||134 ||0.2 || || ||
||12/02/09 ||I26_mtl ||-23dB ||17V ||n/a ||n/a ||tra=7.11, sag=4.20, cor=6.08 ||n/a ||n/a ||1.0 || ||diffusion ||
||12/10/09 ||IA621_mtl ||-8.9dB || ||n/a ||n/a ||tra=6.81, sag=4.13, cor=6.32 ||n/a ||n/a ||0.2 || || ||
||12/10/09 ||IA621_mtl ||-8.9dB ||8.8V ||n/a ||n/a ||tra=6.49, sag=4.38, cor=6.68 ||6 ||152.9 ||0.2 || || ||
||12/11/09 ||IA597_mtl ||-8dB ||8.7V ||n/a ||n/a ||tra=5.59, sag=4.07, cor=5.82 ||7 ||72.3 ||0.2 || || ||
||12/16/09 ||IA475_mtl ||-8dB ||12.8V ||n/a ||n/a ||tra=8.94, sag=5.65, cor=9.37 ||25 ||148.4 ||0.2 || || ||
||12/23/09 ||IA626_mtl ||-8dB ||11.2V ||n/a ||n/a ||tra=7.72, sag=5.66, cor=7.90 ||3 ||142.6 ||0.2 || || ||
||12/30/09 ||IA603_mtl ||-10dB ||12.6V ||n/a ||n/a ||tra=4.60, sag=3.17, cor=4.16 ||2 ||252.8 ||0.2 || || ||


== 8 channel MT coil ==
=== 2011 Scans ===
||'''Date''' ||'''Case''' ||'''Birdcage Used''' ||'''Transmit Voltage''' ||'''Noise Covariance''' ||'''Max Noise Level (scale)''' ||'''Averag SNR''' ||'''T2* of shim''' ||'''FFT scale Factor''' ||'''FWHM''' ||'''Scan Quality''' ||'''Notes''' ||
||4/15/11 ||T1 ||32ch invivo bc ||201.3V ||9.8e-11 ||2.39e+12 ||rss=8.88, opt=11.44 ||7 ||2 ||84 || || ||
||8/12/11 ||I25_LH ||32ch invivo bc ||202V ||8.32e-11 ||1.77e+12 ||rss=10.19, opt=12.90 ||8 ||.5; 2 for 8e high bandwidth scans ||72.7 || || ||
||9/23/11 ||I25_LH ||"mars" ||136.1V ||7.58e-11 ||1.89e+12 ||rss=14.37, opt=17.09 ||11 ||.5; 2 for 8e high bandwidth scans ||50.8 || || ||
||11/01/11 ||I25 ||"mars" ||130V || || || ||n/a ||0.5 ||n/a || || ||


=== 2009 Scans ===
||'''Date''' ||'''Case''' ||'''Birdcage Used''' ||'''Transmit Voltage''' ||'''Noise Covariance''' ||'''Max Noise Level (scale)''' ||'''Averag SNR''' ||'''T2* of shim''' ||'''FFT scale Factor''' ||'''FWHM''' ||'''Scan Quality''' ||'''Notes''' ||
||8/18/09 ||HD005 ||covered bc ||150V ||2.37e-9 ||2.82e+11 ||tra=2.2, sag=3.3, cor=3.6 ||7 ||1.0 ||75.3 || || ||


=== 2008 Scans ===
||'''Date''' ||'''Case''' ||'''Birdcage Used''' ||'''Transmit Voltage''' ||'''Noise Covariance''' ||'''Max Noise Level (scale)''' ||'''Averag SNR''' ||'''T2* of shim''' ||'''FFT scale Factor''' ||'''FWHM''' ||'''Scan Quality''' ||'''Notes''' ||
||8/28/08 ||HD2 ||regular bc ||143V ||2.96e-10 ||1.21e+12 ||tra=11.92, sag=6.41, cor=18.51 || ||1.0 || || || ||
||9/03/08 ||HD_003_lh ||regular bc ||200V || || || ||10 ||1.0 ||53.6 || || ||
||10/10/08 ||FHS22 ||regular bc ||184V ||2.99e-10 ||1.22e+12 ||tra=11.72, sag=9.66, cor=9.28 ||13 ||1.0 ||39.9 || || ||


== Snapshots ==
=== TR-switch ===
If you are in a jam there is another TR-switch we can use (it's on the shelf in the scanner room of bay 5) but we would need an adapter to use it.  The RF lab has the proper adapter we would need.  See Boris Keil (keil@nmr) for details.

{{attachment:TR_switch_1.jpg}} {{attachment:TR_switch_2.JPG}} {{attachment:TR_switch_3.jpg}}

=== 7 channel EC coil (7T) ===
{{attachment:EC_side2.jpg}} {{attachment:EC_end.jpg}} {{attachment:EC_side.jpg}} {{attachment:EC_end2.jpg}} {{attachment:EC_under.jpg}} {{attachment:EC_cables.jpg}}

=== 30mm solenoid coil (7T) ===
{{attachment:30mm_solenoid.jpg}} {{attachment:30mm_solenoid _top.jpg|30mm_solenoid _top.jpg}} {{attachment:30mm_solenoid _top2.jpg|30mm_solenoid _top2.jpg}} {{attachment:30mm_solenoid _close.jpg|30mm_solenoid _close.jpg}}

=== MT single channel circle coil (7T) ===
{{attachment:MT_circle_coil.jpg}} {{attachment:MT_circle_coil_close.jpg}} {{attachment:MT_circle_coil_under.jpg}} {{attachment:MT_circle_coil_under2.jpg}}

=== 65mm solenoid coil (7T) ===
{{attachment:65mm_solenoid_side.jpg}} {{attachment:65mm_solenoid_side2.jpg}} {{attachment:65mm_solenoid_close.jpg}} {{attachment:65mm_solenoid_close2.jpg}}

=== 8 channel MT coil (7T) ===
{{attachment:MT_coil_side.jpg}} {{attachment:MT_coil_side2.jpg}} {{attachment:MT_coil_under.jpg}} {{attachment:MT_coil_under2.jpg}}

=== 15mm & 30mm Andre's solenoid coils(7T) ===
{{attachment:andre_solenoids.jpg}} {{attachment:andre_solenoids_base.jpg}} {{attachment:30mm_andre_solenoid.jpg}} {{attachment:30mm_andre_solenoid_close.jpg}} {{attachment:30mm_andre_solenoid_close2.jpg}} {{attachment:15mm_MC_solenoid.jpg}} {{attachment:15mm_MC_solenoid_close.jpg}}

=== 4 channel coil (7T) ===
{{attachment:4ch_coil.jpg}} {{attachment:4ch_coil2.jpg}} {{attachment:4ch_coil_under.jpg}} {{attachment:4ch_coil_under2.jpg}}

=== 4 turn solenoid coil (3T) ===
{{attachment:4turn_solenoid.jpg}} {{attachment:4turn_solenoid2.jpg}} {{attachment:4turn_solenoid_side3.jpg}} {{attachment:4turn_solenoid_side2.jpg}} {{attachment:4turn_solenoid_close2.jpg}} {{attachment:4turn_solenoid_close.jpg}} {{attachment:4turn_solenoid_plug.jpg}}

== 32 channel invivo coil ==
brain lays down, superior side down; anterior in (head direction). Previous attempts to put the brain on an angle or in proper head supine position haven't looked stable enough or like they gain anything in terms of coil coverage, though this method remains unexplored.

May related to the old 32 ch invivo coil:
Channels 3 & 5 are noisier than the others. Boris did a test (3/26/12) and tested that the current phantom scans look good and are the same as the previous phantom scans so these noisy channels are particular to our exvivo scans (probably because we do not completely load the coil)

=== 32channel exvivo coil (7T) ===
Hemis lay lateral side down, with the medial wall taped flush with the rim of the brain holder with underpads underneath, posterior side in. Refer to TraumaProject page to see how EXC whole brains go in. 

Example of how a brain hemisphere packed in a bag can be packed in the brainholder and reduce or eliminate bag artifacts.  Medial side was down with a folded piece of foam underneath.  May be best to tape the foam to the brainholder next time.  Hemi was slightly tilted along the A-P axis so that the shallow part of the brainholder top would not put pressure on the tissue.  The edges of the bag were taped to the edge of the bottom brainholder piece to minimize bag artifacts.  The anterior and posterior poles of the hemi were still affected by bag artifacts though.  The top of the brainholder was not screwed down all the way, just partially. More pictures: /autofs/cluster/exvivo/I40_rh_32exvivo/brainholder_pics

{{attachment:32chExvivo_brainholder1.jpg||height="1096",width="1469"}} {{attachment:32chExvivo_brainholder2.jpg||height="1096",width="1469"}} {{attachment:32chExvivo_brainholder3.jpg||height="1096",width="1469"}}


=== Foiled van der Coil (7T) ===
5-turn Large solenoid coil for the 7T scanner. Does not require a T/R switch. Has a plug that goes directly into the scanner bed. Andre helped put the foil on this coil which Azma later said caused its imperfections. The coil was redone. Emma Boyd named it van der Coil. Andre added the first name, "Foiled". First used around November 2016.

{{attachment:vandercoil.jpg||height="1096",width="1469"}}

=== 9.4 T coils ===
==== Caravan coil ====
Birdcage transmit/receive coil for the 9.4 T scanner, custom built by Boris for Peter Caravan's lab. The dimensions are: length 20cm, outer diameter 11.3cm, inner diameter 3.4cm. The active area inside the coil is about 2cm along the bore (it was originally thought to be 4cm, but this is incorrect). This coil is built to fit a 50 or 60ml falcon tube. It perfectly fits inside the large gradient insert, which has an inner diameter or 11.4cm and an outer diameter of 19.8cm. 
 {{attachment:caravan_coil.jpeg||height="1096",width="1469"}} {{attachment:insidecoil1.jpg||height="1096",width="1469"}} {{attachment:insidecoil2.jpg||height="1096",width="1469"}}

==== New Boris coil ====
Same dimensions as the 'Caravan coil', above, and looks the same externally except that it is marked 'AY' with tape. This coil was built in May 2019 for Anastasia (but other groups are allowed to use it). It was built with a longer active area, so that AY could scan samples up to 4cm in length (along the bore). Currently, this coil is suffering some SNR issues and is not being used until Boris troubleshoots it.

==== Volume coil ====
Volume transmit (?) coil used for both in vivo and ex vivo acquisition. Needs to be paired with a surface coil. Attached to the coil is a long bed to support the sample. Tuning elements run down the side of the 'bed' and out the bore for access. 
 {{attachment:volume_coil1.jpeg||height="1096",width="1469"}} {{attachment:volume_coil2.jpeg||height="1096",width="1469"}}

==== Surface coils ====
There are 3 coils that can be paired with the volume coil for in vivo or ex vivo acquisition. Each coil is curved to fit along a mouse body part (spine or brain, for instance). The spine surface coil (see images below) also fits a 50ml or 60ml falcon tube. The other mouse surface coil #1 (see images) fits a 50 or 60 ml falcon tube. The other mouse surface coil #2 (see images) fits a 15 ml falcon tube. Each of these surface coils have the channels together in one particular section, with plastic surrounding and extending for ease of placement on the sample (I assume). The plastic surroundings click in to several plastic holders to be used for in vivo mouse scanning. Below are dimensions for visible coil elements and the plastic part of the coils.

Mouse spine surface coil:
length, width, height of plastic: 11cm, 4.1 or 6cm, 2.4cm
length, width of coil elements: 3.4cm, 2.7cm
 {{attachment:spine_surface_coil.JPG||height="800",width="600"}} {{attachment:spine_surface_coil2.JPG||height="800",width="600"}}

Other mouse surface coil #1
length, width, height of plastic: 7cm, 5.8cm, 2.5cm
length, width of coil elements: not visible
 {{attachment:mouse_surface_coil1.JPG||height="800",width="600"}} {{attachment:mouse_surface_coil1_2.JPG||height="800",width="600"}} {{attachment:mouse_surface_coil1_3.JPG||height="800",width="600"}}

Other mouse surface coil #2
length, width, height of plastic: 10.4cm, 2.4 or 6cm, 2.5cm
length, width of coil elements: 2.1cm, 1.8cm
 {{attachment:mouse_surface_coil2.JPG||height="800",width="600"}} {{attachment:mouse_surface_coil2_2.JPG||height="800",width="600"}} 


=== Coil names up for grabs ===
 * Holden Coilfield (Lee Tirrell)
 * Carl (Andrew Hoopes)
 * Chester (Emma Boyd)
 * Coil McCoilface (Lee Tirrell)
 * Sir Arthur Donan Coyle (Andre van der Kouwe)
 * Bernie, the midnight coil (Andre van der Kouwe)
