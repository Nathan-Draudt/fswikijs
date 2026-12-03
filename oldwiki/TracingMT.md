#acl ExvivoGroup:read,write,delete,revert All:
''This page is readable only by those in the ExvivoGroup.''
<<BR>>
<<BR>>

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/MT.aspx

----
<<BR>>
<<BR>>




'''Index'''
<<TableOfContents>>

= Tracing MT =
The goal of this project is to eliminate the background in the digitized and blockface images of MT. This step is necessary in order to ultimately map those images to MRI images of the same sample. 

== Cases to Work On ==
There are two cases that are currently ready to be processed. More may be ready as the summer progresses. Right now though you will work on:
 *MT3
 *MT1

in that order (because we have better information on MT3 than on MT1).

Within each case, there are two different images you will work on (which will ultimately be registered to each other):
 *histo - the digitized (aka scanned) slides that the tissue was mounted on
 *blockface - the photographs of the tissue after each slice was cut

Information on Cases
|| '''Tracer''' || '''Date''' || '''Subject''' || '''Hemi''' || '''Resolution''' || '''Coil''' || '''Number of runs/FA''' || '''original hemi''' || '''Location''' || '''Notes''' ||
|| Riddhi Jain || Summer 2009  || MT3 || lh || 120um || jean's coil || 4 (10,20,30) || FHS20 || /autofs/space/rainbow_009/users/hires/MT3_FHS_smallblock/mri/flash || fix dirs so that dir with blockface, histo, etc. has correct scans in it ||

Tracer Log
|| '''Name''' || '''Date''' || '''Subject''' || '''Original Image Location''' || '''Edited Image Location''' || '''Notes''' ||
|| Riddhi Jain || July-August 2009 || MT3 || /autofs/space/rainbow_001/users/hires/MT3_FHS/histo|| /autofs/space/rainbow_001/users/hires/MT3_FHS/manualhistoseg || If there is an ambiguous chunk that is attached to the image, make a rough estimate of what the surface would have looked like if that chunk was not there. When saving an image, make sure there is a ".tif" after the image name. Example: 120_121a.tif||
|| Riddhi Jain || July-August 2009 || MT1 || /autofs/space/erdos_003/users/lzollei/my_stuff/research/histology/experiment|| /autofs/space/erdos_003/users/lzollei/my_stuff/research/histology/experiment || Trace around the fuzzy border. When saving the image, make sure there is a "seg_" before the image name. Example: seg_histo1.JPG ||


= When saving your image: =
 1. Go to File and select Save As.
 1. A small window will open. Click the arrow beside Select File Type (By Extension) and a drop down menu will appear.
 1. Select GIMP XCF Image, change the image name, and then Save. 
 1. Once you have done this, go back to the image you were working on and Merge Down the layers.
 1. Then repeat step #1 and #2, but select TIFF image instead of GIMP XCF Image.
 1. After doing so, simply select Save.


 

= Helpful Hints =
 *Before tracing an image, do not forget to create a new layer and change the Tool to a pencil, swap the foreground and background  color to white, and set the brush to Circle (01) in The Gimp box. 
 *Make sure your image is completed before going home.
 *There is no auto save or auto recovery, so be sure to save your work periodically.
 *When using the eraser, make sure you select Hard Edge.
 *To move the image, simply press down the scroll button on your mouse and move the image.
 *Carefully trace the image, so that you do not miss a pixel. You will not be able to fill-in the background if one pixel is missed.
 *When an image is being traced, it is best if the image is magnified to 1600%.

= Histo =
== Files to work with ==
To get started on MT3 histo images, you would open a terminal window and then do:
{{{
cd /autofs/space/rainbow_001/users/hires/MT3_FHS/histo/
}}}

This will put you in the directory where the histo images for MT3 are located. If you do 'ls' in the directory, you will see several directories with names that look like this:
{{{
102408_MT3_FHS_slices_190_191
}}}

Each directory represents a different slide. What the name signifies is the date the slide was scanned (102408), the subject name (MT3_FHS), and which slices are on that digitized slide (190 and 191). *Note: There will almost always be two slices per slide. 

If you do:
{{{
ls 102408_MT3_FHS_slices_190_191
}}}

you will see several image files ending in .JPG and .tif. In order to know which image file you want to work on, please open the following document using this command:
{{{
emacs /autofs/space/rainbow_001/users/hires/MT3_FHS/blockface/correspondence2.txt &
}}}

This document lists exactly which file to work on for each slide. It might be easiest to print this document and check off each slide as you finish it. Usually, you will work on two files per slide called: 

700_i_al_a_mir_sm.tif <<BR>>
700_i_al_b_mir_sm.tif

If you notice any slides that are not on this list but are in the directory, please notify Lilla. 

== Using Gimp, the Photo Editor ==
To work on your first file on MT3, type the following:
{{{
gimp  102508_MT3_FHS_slices_144_145/700_i_al_b_mir_sm.tif &
}}}

To get that first file, I copied the first item in the ''correspondence2.txt'' (after the Image name, '''Image_0857''' in this case) and pasted it after the ''gimp'' command.

Gimp will open and you may get a message that says:
{{{
Tiff Message 
Warning:
The image you are loading has 16 bits per channel. GIMP can only handle 8 bit, so it will be converted for you. Information will be lost because of this conversion.
}}}

Click OK. If you get any other error messages, please contact Lilla. 


'''Helpful Windows'''

There are a couple useful windows to open which will guide your elimination of the background.

''window 1'')  The Navigation Window will provide an overview while you work at the pixel scale.
{{{
View > Navigation Window
}}}
''window 2'')  The Layers Window allows you to manage various image layers and change the opacity of the layer you've drawn on to check the correspondence between your work and the underlying image file.
{{{
Dialogs > Layers
or
Ctrl-L
}}}
''window 3'')  The Tool Options Window provides detailed information about your currently selected tool.
{{{
Dialogs > Tool Options
}}}


'''Method'''

To eliminate the background in our images, we will draw a layer of white around the image we wish to preserve.  Rather than drawing directly on the image, using a second layer will allow us to nondestructively make decisions and simplifies the task of undoing misguided brush strokes.

I)  Choose the Magnifying glass tool to zoom in to view your image at the pixel scale.  The Tool Options Window allows you to toggle between zooming in and out.
{{{
Tools > Magnify
}}}
II)  Create a new layer.  You'll notice two layers in your Layers Window.
{{{
Layer > New Layer
}}}
III)  a) Select the Pencil Tool.  This tool has sharp edges allowing us to clearly differentiate the background from the image of interest.
{{{
Tools > Paint Tools > Pencil
or
N
}}}
     b) Click on the box next to "Brush:" to select the brush size.  Choose from "Circle (01)" which allows you to edit single pixels up to "Circle (19)" which covers a much larger area.  Generally, it is appropriate to use a smaller brush size to outline the image of interest.

IV)  We will cover the background in white (not the default black), so switch the foreground/background colors.
{{{
Tools > Swap Colors
or
X
}}}

V)  a) In the Layers Window, your new layer should be selected.  Use the pencil tool (by clicking a given area) to trace, pixel by pixel, around the image of interest.  

    b) Since we are drawing on an independent layer, changing the Opacity (in the Layers Window) will allow you to routinely check the quality of your work.  To undo part of an errant brush stroke that may be covering the image of interest, use the Eraser.  In the Tool Options Window, be sure to check off "Hard edge" so that the tool erases completely.  You'll notice that the eraser only removes your drawing, leaving the original image alone.
{{{
Tools > Paint Tools > Eraser
or
Shift-E
}}}
     c) After the image of interest is completely traced, the rest of the background can be quickly covered by using the Bucket Fill tool over the remaining uncovered background.
{{{
Tools > Paint Tools > Bucket Fill
or
Shift-B
}}}

V)  When you have completely covered the background area, we can commit to transforming the background into our newly painted white-space by merging layers.
{{{
Layer > Merge Down
}}}
VI)  Save your new image:

Save your work frequently so you don't lose it if gimp or your computer crashes. When you are ready to save your work, click on '''File > Save As''' and you'll want to save edited histo images in:
{{{
/autofs/space/erdos_003/users/lzollei/my_stuff/research/histology/experiments/MT3_FHS/himgs/manualhistoseg
}}}

The first time you go to save your work, you will be in the directory where the unedited images are located and will have to navigate to the directory above. You can do this by clicking on the down arrow next to the directory path at the top of the '''Save Image''' window. From there, scroll down and choose where it says "/autofs/space". Under the '''Folders''' section look for where it says "erdos_003" and double click on it. Then, still under the '''Folders''' section double click on "users", then "lzollei", then "my_stuff", then "research", "histology", "experiments", "MT3_FHS", "himgs", and finally, "manualhistoseg".

Under where it says '''Selection''', change the name of the file to say the slice number and whether it is a or b. It should look something like this:
{{{
144_145b.tif
}}}

A window will pop up with choices under '''Compression'''. Choose '''None''' and hit OK. From then on out for this slide, you can save any edits you make by doing '''File > Save''' instead of Save As. 

When you have finished with that slide you can close it and open another one by to '''File > Open'''. Or close gimp by going to '''File > Quit''' and then enter the gimp command above with the next slide in the terminal window.

= Blockface =
== Files to work with: ==

To get started on MT3 Blockface images, you need to open a terminal window and type in or  copy and paste:
{{{
cd /autofs/space/rainbow_001/users/hires/MT3_FHS/blockface/Image_*JPG
}}}

After pressing enter, type in "gimp &". Once Gimp appears, select Open on "The Gimp" and the images will look like this: Image_# of image_cr.JPG. 

 *Remember to add a layer, and other important things that you did for Histo. The same rules apply!

When you are ready to save your work, click on '''File > Save As''' and save your work as both a ".tif" and ".xcf" file (just like you did with the Histo images) in:
{{{
/autofs/space/erdos_003/users/lzollei/my_stuff/research/histology/experiments/MT3_FHS/bimgs/manualblockseg
}}}

Be sure to add "seg_" before the image name. For example:seg_Image_0860_cr.xcf and seg_Image_0860_cr.tif.

 *Save your work frequently so you don't lose it if Gimp or your computer crashes!

To get started on MT1 Blockface images, you need to open a terminal window and type in or copy and paste: 
{{{
cd /autofs/space/erdos_003/users/lzollei/my_stuff/research/histology/experiments/MT1_FHS/bimgs
}}}

After pressing enter, type in "gimp &". Once Gimp appears, select Open on "The Gimp" and the images will look like this: block_1.JPG.

 *Remember to add a layer, and other important things that you did for Histo. The same rules apply!

When you are ready to save your work, go to '''File > Save As''' and save your work as both a ".tif" and ".xcf" file in:
{{{
/autofs/space/erdos_003/users/lzollei/my_stuff/research/histology/experiments/MT1_FHS/bimgs/manualblockseg
}}}

Be sure to add "seg_" before the image name. For example: seg_block_1.xcf and seg_block_1.tif.

 *Save your work frequently so you don't lose it if Gimp or your computer crashes!

= Wiki Directions =
This is how you make a box to put in commands
{{{
command goes here
}}}

If you type a line.
And then a line underneath it, they will appear on the same line.

So you can either put a space between them or <<BR>>
use those a BR flag to put one line underneath the other.

== Making Lists ==
This is how you make a list:
 1. Notice how first doing a space and then the number is important
 1. And that you don't number them yourself, you just number them all #1
 1. Like this
 1. And this


=== Another header ===
This is how you make a table:

|| '''Structure''' || '''Color''' || '''Visual Description of Structure''' || '''Location Description'''  ||
|| alveus || pink? || round; in the shape of a bean || anterior section of hippocampus; in between blank and blank; etc. ||
|| you || can't || have spaces || after the two lines at the end of this table. You must hit enter after them. ||

== Another List ==
 *This creates bullets if you prefer that (again a space is needed before the asterisk)
 *Like this
 *Voila
