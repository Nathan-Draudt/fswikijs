#acl LcnGroup:read,write,delete,revert GregTerrono:read,write,delete,revert All:

= Project Help =

Freesurfer's primary documentation is two-fold: wiki-based, and output of a script or executables '--help' flag.  However, the documentation is incomplete (many executables are undocumented) and inconsistent in formatting (compare mri_glmfit --help with mri_ca_train --help (or -u)).  Another problem is maintainability: historically the wiki-based documentation was written independent of the --help output, so keeping the two consistent was time-consuming.  Also, printed documentation, and accepted standards of documentation, like unix 'man' page format, were not supported.

The goal of ProjectHelp is to solve all of these problems:

 * each executable produces --help (-h) output that fully documents its usage, options (inputs and output), with examples, in a consistent format.
 * the underlying 'help' associated with an executable is stored in the source code development tree in such a way as to 'abstract' standard help formatting such that multiple help format are supported:
  * --help
  * auto-generation of wiki page
  * printable (latex)
  * man page
  * other future formats

For this project, the 'abstracted' help is stored in an XML file, with appropriate tags, allowing extraction of relevant help data to be output in various ways.

== Use Cases ==

 * '''--help''' - user types a command with either -h or --help flag (possibly support -u ???) and help is output in roughly 'man page' format (and as similar as possible as the format used by Doug Greve, and that used by Rudolph Pienaar)
 * '''wiki''' - user goes to wiki page for a command (say [[mri_ca_train]]) and sees exactly the same help as what is seen with --help (w/o developers having to manually keep up-to-date)
 * '''printable''' - user has available to them a PDF doc containing all the freesurfer executables
 * '''man page''' - user types 'man <command>', ie. man mri_ca_train, and gets standard 'man page' help
 * '''end-user modifications''' - the .xml files will be distributed with freesurfer (in /docs/help) allowing end-users to either create new .xml files for missing documented commands, or to edit existing ones to fix typos or add more flags, descriptions or examples.  the end-user would merely email this updated text file to the freesurfer list for public and internal incorporation into the next freesurfer release.

== Design Notes ==

In Summer 2010, G.Terrono completed work on the major elements of ProjectHelp, which included:

 * the document type definition (dtd) for our help files are contained at the start of the xml file (ex. mri_convert.help.xml).  it was based on an analysis of prior help output styles (mri_glmfit, bbregister, mris_pmake, man pages, the web). here is this dtd:
{{{
<!DOCTYPE help [
<!ENTITY lt "#38;#60;">
<!ENTITY gt "&#62;">
<!ENTITY amp "&#38;#38;">
<!ELEMENT help (name , synopsis , description , arguments+ , outputs* , example* , bugs* , reporting* , see-also*)*>
<!ELEMENT name (#PCDATA)>
<!ELEMENT synopsis (#PCDATA)>
<!ELEMENT description (#PCDATA)>
<!ELEMENT arguments (positional* , required-flagged* , optional-flagged*)*>
<!ELEMENT positional (intro* , argument* , explanation*)*>
<!ELEMENT required-flagged (intro* , argument* , explanation*)*>
<!ELEMENT optional-flagged (intro* , argument* , explanation*)*>
<!ELEMENT intro (#PCDATA)>
<!ELEMENT argument (#PCDATA)>
<!ELEMENT explanation (#PCDATA)>
<!ELEMENT outputs (output* , explanation*)>
<!ELEMENT output (#PCDATA)>
<!ELEMENT example (#PCDATA)>
<!ELEMENT bugs (#PCDATA)>
<!ELEMENT reporting (#PCDATA)>
<!ELEMENT see-also (#PCDATA)>
]>
}}}
 * the c function 'outputHelpXml' was created (by g.terrono) to run when --help is parsed, to read the <command>.help.xml file (embedded within a .c file) and print it to stdout.  here is a canonical usage of this routine:
{{{
#include "mri_convert.help.xml.h"
void usage(FILE *stream)
{
  outputHelpXml(mri_convert_help_xml,mri_convert_help_xml_len);
} /* end usage() */
}}}
 * the utility 'xxd' is used to create the .h file from the .xml file, and its usage is declared in Makefile.extra (which is included in every Makefile.am).
 * the utility 'xmlToHtml' was created (see utils/xmlToHtml.c) to reformat a .xml help file to .html format.

== Testing ==

 * the utility 'xmllint' is used for testing validity of a .help.xml file, and is run via the script 'help_xml_validate' (which is found in the 'scripts' directory) each time 'make check' is run.

== Task List ==

 * Summer 2010, G.Terrono completed: 
  * creation of the technical items described above in Design Notes
  * made sure that all commands and flags found in the [[ReconAllDevTable]] were documented

 * Summer 2014:
  * N.Schmansky updated the dev enviro Makefile.am file of each binary which had a .help.xml file to execute xmlToHtml when 'make install' is called which deposits the .html file into the $FREESURFER_HOME/docs/html directory (in dev only).
  * R.Preciado will perform the following tasks in order to complete the goals of ProjectHelp:
   * foreach .html page in $FREESURFER_HOME/docs/html, create a wiki page with a link that points (or redirects) to http://surfer.nmr.mgh.harvard.edu/pub/docs/html/<mri_convert.help.xml.html>, where <> is each .html found in docs/html
   * foreach .help.xml page found in the source code repository (which are the ones which have the prior mentioned .html files created), review the help text for quality and update the .help.xml file (using emacs) if needed before committing to CVS.
   * foreach 'popular' executable or script that does not have a .help.xml file, create a new .help.xml file (and update Makefile.am)
   * Here is a check-list for tracking progress:

||'''command'''||'''wiki updated'''||'''.help.xml reviewed/updated'''||
||mri_convert||Done.|| Done.||
|| || || ||
|| || || ||
|| || || ||

----
== Update by NJS, 7 Oct 2013,  Procedure to update .xml file ==
Using mri_convert as an example:

The file to edit is the mri_convert.help.xml file found in the cvs source code tree.  If you don not have your own checkout of the source tree, use this one:

{{{
cd /autofs/space/terrier_001/users/nicks/dev/mri_convert
}}}

Some text editors recognize xml format and have decent editing capabilities, but a basic text editor should work.  When you're done editing, run this to check it for errors:
{{{
../scripts/help_xml_validate
}}}

Have someone commit the change to CVS.

To update the .html file for the wiki page, run this:
{{{
xmlToHtml mri_convert.help.xml mri_convert.help.xml.html
}}}
which creates the .html page.  To get it onto the wiki, ssh to launchpad, then:
{{{
cd /cluster/pubftp/docs/html
cp /autofs/space/terrier_001/users/nicks/dev/mri_convert/mri_convert.help.xml.html .
}}}

Someday this step will be automated, so that this is updated each night.
----

== Instructions for creating new help file ==
Take mri_normalize directory as an example:

 * copy and edit Makefile.am (changing the binary 'mri_normalize' to the name of your binary)
 * copy mri_normalize.help.xml (to 'your_new_binary_name'.help.xml) and edit this file
 * note that mri_normalize.help.xml.html and .h are created automatically (see Makefile.am).
 * in your new binary, include this code segment:
{{{
#include "mri_normalize.help.xml.h"
static void
usage_exit(int code)
{
 outputHelpXml(mri_normalize_help_xml,mri_normalize_help_xml_len);
 exit(code);
}
}}}
and assuming the function ‘usage_exit’ is called wherever the help text should be printed (however you process flags), then it will dump the formatted content of the .xml file.


== References and Terminology ==
 * http://xmlsoft.org/examples/index.html
 * http://en.wikipedia.org/wiki/Man_page
 * http://www.w3.org/TR/xml-stylesheet/
 * http://developer.apple.com/library/mac/#DOCUMENTATION/DeveloperTools/Conceptual/HeaderDoc/mpgl/mpgl.html
