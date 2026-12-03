Here is a simple introduction on scripting. This will get you started on writing a script to open a series of overlay files and take screen shots of them.

First of all, the scripting langugage for tkmedit and tksurfer is Tcl, so
you should get an introduction to Tcl on the web or from a book. The syntax
is pretty simple.

You will start up tksurfer from the command line normally, so you can load
your subject and surface from there. Then, you pass the script you want to
run with the -tcl option. For example:

{{{
tksurfer bert lh inflated -tcl my_script.tcl}}}

my_script.tcl would be a text file with your script commands.

Every tksurfer script must start with the command:

{{{
open_window
}}}

To turn on the color bar:

{{{
set colscalebarflag 1}}}

To read a .w file, use the commands:

{{{
set val <filename>
sclv_read_from_dotw <field>
}}}

Where <filename> is the .w file name and <field> is 0-9, signifying which
overlay layer you want to load this into. If you load an overlay into a
layer that is already filled, it will replace what's there.

You will need to force a redraw of the screen after loading an overlay, so
use this command:

{{{
redraw}}}

To save an rgb image:

{{{
set rgb <filename>
save_rgb
}}}

Where <filename> is the name of the RGB file you want to create.

There are different kinds of loops available, but if you want to loop over a
series of elements in a list, such as file names to load, you can use:

{{{
foreach <varname> <list> {

}
}}}

This will iterate over all the elements in <list>, setting <varname> to
each. For example:

{{{
open_window

set colscalebarflag 1
foreach file_name { overlay1.w overlay2.w overlay3.w } {

        set val $file_name
        sclv_read_from_dotw 0
        redraw

        set rgb ${file_name}-capture.rgb
        save_rgb
}
}}}

This will load overlay1.w and create overlay1.w-capture.rgb, then overlay2.w
and create overlay2.w-capture.rgb, and so on.

You may need to use full file names if you don't want to load everything
from the current directory and save all the RGBs there. Tcl has a nice set
of functions in the file command to do stuff like join paths, extract file
names, and chop off extensions, e.g.:

{{{
set path [file join path to my data]
}}}
- path becomes /path/to/my/data

{{{
set file_name [file tail /path/to/my/data/overlay1.w]
}}}
- file_name becomes overlay1.w

{{{
set simple_file_name [file name overlay1.w]
}}}
- simple_file_name becomes overlay1

So:

{{{
        set base_directory [file join path to my data]
        set file_name overlay1.w
        set val [file join $base_directory $file_name]
...
        set rgb_directory [file join path to my rgbs]
        set rgb [file join $rgb_directory [file tail [file name $val]]].rgb
}}}

This will set val to /path/to/my/data/overlay1.w, and rgb to
/path/to/my/rgbs/overlay1.rgb

There's a lot here, so I would suggest starting out with an introduction to
Tcl, then creating a simple script to load and display an overlay file, then
gradually add to it.
