#acl AdminGroup:read,write,delete,revert

FreeDiffusion

= BMath =
Math utility.

== usage ==
Synopsis
     bmath <instem> <--operation> <arguments> <outstem>

Arguments
     --add <value>
        add <value>

     --multiply <value>
        mutliply by <value>

     --binarize
        set value to 1 if value != 0 and 0 otherwise

     --extract <valuelist>
        set value to 1 if value is in <valuelist> and 0 otherwise

     --smooth <size> <sd>
        3D Gaussian smooth w/ kernel width <size> and
        standard deviation <sd>, both in pixels

     --smoothwmask <size> <sd>
        same as above except preserve volume's mask

Outputs
     <outstem> - output

Example
     bmath f --extract 2 4 --add 1 --multiply 5 out

== Detailed Summary ==
- detailed summary (maybe a few enumerated steps of how the algorithm works on a general level)

== Notes ==
- extra notes

== References ==
- references
