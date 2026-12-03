#pragma section-numbers on

<<Navigation(children)>>

''' Index '''
<<TableOfContents>>

== Templates ==
The wiki uses the following Templates
 * HomepageTemplate: Outline for Homepages.
 * CommandTemplate: Style specification for commands.
 * ReferenceTemplate: Citation style.
 * WorkFlowTemplate: Outline for WorkFlows.

<<Anchor(Formatting)>>
== Formatting ==
 * Acronyms in WikiName``s should ''not'' be capitalized. For example, 
   '''Right''': Calculate``Roi``Statistics <<BR>>
   '''Wrong''': Calculate``ROI``Statistics <<BR>>
 Words containing acronyms are actually not CamelCase.

 * However, acronyms alone should be capitalized. For example,
   '''Right''': ROI <<BR>>
   '''Wrong''': Roi <<BR>>

 * Commands should use the same case as that of the actual command.  For example,
   '''Right''': [[mri_convert]] <<BR>>
   '''Wrong''': Mri``Convert <<BR>>
 There are some cases where a term is both an application and a command. For example, TkMedit refers to the application and [[tkmedit]] refers to the actual command. Use CamelCase or not depending on whether you are referring to the application or the command.

 * Use CamelCase for subtopics related to a command. For example,
   '''Right''': TkMeditGuide <<BR>>
   '''Wrong''': tkmeditguide or tkmeditGuide

 * Use '''bold''' font for menu commands. For example,
   '''Right''': '''File->Load Overlay data''' <<BR>>
   '''Wrong''': File->Load Overlay data

 * The citation style for attached references is described in detail in the [[References]] section.

<<Anchor(Graphics)>>
== Graphics ==
 * Adding graphics to a page is simple. Go to the page you want to add the graphics to. Click on Attach``File and upload the graphics file. Then add the line `attac``hment:filename.ext` in the source for the page. 
 
 * You should not incorporate graphics by linking to an http address, even if the address is located inside the wiki. 

 * If you think a graphic may be valuable to other pages, for example, if it's a commonly used icon, then you can add it to a central page. For example, see [[Icons]]. Other users can then link to that image using the wiki address, e.g., `attachment:WikiPage/filename.ext`.


== Linking ==
 * With the exception of the ToDo page and your WikiHomePage, please do not link to documentation in your personal homepages. Rather, you are encouraged to incorporate your documentation into the wiki. 

== Modifications ==
 * Please provide a comment with any modifications.  

== Page Layout ==
 * Use subpages (see HelpOnEditing/SubPages) to organize material which cannot fit on a single page.

== Encyclopedias ==
To create an encyclopedia reference, create a page for the term, e.g., [[fMRI]], and then link to the encyclopedia reference from that page.

'''Mathematics''' <<BR>>
Mathworld<<BR>>
[[http://www.mathworld.com]] <<BR>>
<<BR>>
'''MR Physics''' <<BR>>
Amersham Health Medcyclopaedia <<BR>>
[[http://www.amershamhealth.com/medcyclopaedia]] <<BR>>


