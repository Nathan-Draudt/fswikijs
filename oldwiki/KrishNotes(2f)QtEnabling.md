#acl LcnGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/Krish-Notes.aspx
----
<<BR>>
<<BR>>


{{{
./configure --prefix=/usr/pubsw/packages/qt/4.7.1 --no-framework
}}}

issue with no-framework in Mac
http://bugreports.qt.nokia.com/browse/QTBUG-5952

compiled it using the change above and all demos in mac work

also re: the menu problem.. the fix is just to copy qt_menu.nib to Freeview.app/Contents/Resources/


step 2 :
in my dev:
{{{
mkdir testqt
mkdir build-aux
}}}

step 3:
http://tsunanet.net/autotroll/
http://repo.or.cz/w/autotroll.git

downloaded the latest autoroll from git and copied autotroll.m4 and autotroll.mk to build-aux

changes made to autotroll.m4
added the line 
{{{
﻿﻿test -d /usr/pubsw/packages/qt/current/bin \
 && tmp_qt_paths="tmp_qt_paths:/usr/pubsw/packages/qt/current/bin
}}}

changes made to configure.in
{{{
1899a1903,1905
> # Qt enabling
> m4_include([build-aux/autotroll.m4])
> AT_WITH_QT
}}}

changed a bit of build-aux/autotroll.mk .. added this rule
{{{
ui_%.h: %.ui
        $(UIC) $< -p -o $@
}}}
{{{-p}}} option doesn't generate include guard


Writeup 
http://surfer.nmr.mgh.harvard.edu/fswiki/DevelopersGuide/QtDevelopersGuide
