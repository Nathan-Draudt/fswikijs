#acl LcnGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/FSCourse-Website-Notes.aspx
----
<<BR>>
<<BR>>


= FSCourse Website Notes =

The basic idea is

- When someone invokes any course-related cgi-based webpage, say surfer.nmr.mgh.harvard.edu/cgi-bin/fsurfer/register.cgi.. the webserver (surfer) executes the register.cgi script

- This cgi script is written in Python because it's a very good modern scripting language. Knowledge of Python is needed. Python has a cgi module which eases things for us. Familiarity with this module is recommended.  

- The cgi script outputs a HTML page which is displayed to the user. 

- Once the user enters all the information in the form and presses Submit, we utilize the sqlite Python module to write the form details to a sqlite database. (`sqlite` is a lightweight SQL-like database)

- Internally, we have other scripts to read the database information through a web interface. The URLs suffix look like `/fsurfer/internal/attendees.cgi`

With this in mind, there are a couple of directories in 'surfer' of note:

- `/var/www/cgi-bin/fsurfer/` (and the internal scripts `/var/www/cgi-bin/fsurfer/internal/` )
  The .cgi scripts are stored in this directory. 
- `/var/www/cgi-data/fsurfer/db`
  The sqlite databases are stored in this directory. 

These are the steps to create a new course website in a nutshell:

1. Copy register.2248.cgi to register.XXXX.cgi where XXXX is a 4-digit random number. This is needed because there were instances were users 'guessed' the correct registration page URL before the email was sent out by Allison.

2. Change content.py to reflect the changes. It has details about the course dates and other registration details.

3. Copy fscourse_apr12.db to fscourse_XXXYY.db where XXX is the 3-alphabet month and YY is the 2-digit year. Clear the copied database. 
If new fields are needed in the registration form, the process is a bit more involved in that all the three files - register.XXXX.cgi, content.py and dblink.py have to be changed to accommodate the changes. Also, the database's schema has to be changed. 

= Detailed description =

== Creating a registration page ==

Let's assume that a registration page for a new course in Sept 2012 is needed. Let's also assume that a new form field 'Country' is needed for this course which captures the country the user is from.

Change directory to `/var/www/cgi-bin/fsurfer/`

=== Change content.py ===

This file contains most of the text which is displayed in the registration page.

1. "Header" variable contains the text for the HTML header. Relevant details like the date is changed here.

2. Similarly, change the contents of the variables like Coursedata, Slotsdata with information about the current course. 

3. "Formdata" variable is important in the sense it serves the data for the form. 
- The important thing to change is the `<form class=sheet" action="register.XXXX.cgi" method="POST">`. Change the `register.XXXX.cgi` to the relevant cgi page.
- Since we need to add a 'Country' field, just copy the two lines of the 'address' field and replace the relevant contents. It will look like
{{{
          <label for="country">Country</label>
          <input type="text" name="country" /><br />
}}}

4. The variables at the end which end in "map" are dictionary variables. These are needed if you have a field which expects radiobox inputs. The different numerical values are mapped to their meaning. For example, in the familiarity map, if the user selects the "Successfully run a recon" option, internally the mapped value '3' is sent to the cgi script.i.e note the familiarity field in "Formdata" variable to understand about it more. 

=== Change register.XXXX.cgi ===
  
Where XXXX is some 4 digit random number of your choosing. 

When no new database field is added, you needn't do any modifications to this file. However, since we are adding 'Country' field in the hypothetical example, we need to modify this file.

1. The entry 'country':'Country' is added to the variable 'mapname2field_required' since it's a required field. (or in 'mapname2field_opt' if it's an optional field i.e. the user need not necessarily fill that field)

2. validateform() function contains logic on whether the entries are sane and follow the structure we need (like email fields matching)

3. printformdict() is called to print the fields the user entered. The 'Country' information can be added here, for example.

=== Change dblink.py ===

1. point DB variable to the actual sqlite database (we haven't created one yet). dblink.py is the engine which speaks to the database through 'sqlite' python module's functions. 

2. MAXATTENDEES contains the number of attendees for the course.

3. The three functions of note are update(), updatewaitlisted() and updateinterested(). Add a['country'] entry to the ttuple variable of all three functions in exactly the same position it was inserted into the database.i.e if the Country field in the database occurs after the Address field in the database, add a['country'] after a['address'] in attuple.

== Creating a Registration Database ==


change directory to `/var/www/cgi-data/fsurfer/db'

Since we are adding a new field, we just can't copy fscourse_apr12.db to fscourse_sep12.db. So,
create a sqlite db
{{{
sqlite3 fscourse_sep12.db
}}}
and inside the prompt, type
{{{
CREATE TABLE attendees (number INTEGER PRIMARY KEY, name TEXT, address TEXT, country TEXT, phone TEXT, email TEXT, institute TEXT, position TEXT, fundingsrc TEXT, payment TEXT, paymenttype TEXT, feedback TEXT, comment TEXT, PaidFlag TEXT, waitlisted TEXT, familiarity TEXT, admincomments TEXT);
}}}
and type `.exit` to exit the sqlite3 interactive prompt. (Note the `country` field)

Make sure the fscourse_sep12.db file has the same permissions as the other .db files.

(Here's how I found out how to create the table. I opened up 'fscourse_apr12.db and typed in '.schema'. That's going to give me the command one needs to give to create a table with the same schema as the current table)

If the database you are creating need not be changed in terms of any fields, you can copy the old database to the new one 
cp fscourse_apr12.db fscourse_sep12.db 

and inside the sqlite3 environment,
{{{ 
delete from attendees;
}}}
where attendees is usually the name of the table.

To make changes to the table (to delete someone or move someone to the waitinglist etc.), use the program 'sqlitebrowser' installed in 'surfer'. For example,
{{{
sqlitebrowser fscourse_apr12.db 
}}}
This brings up a GUI where you can easily make modifications to the database.

Please see `NOTES-MGH.txt` in that directory for more database information.

== Modifying the internal pages ==


There must be a way to view all the attendees information as they are registering real-time and at the end of the registration. These scripts are inside `/var/www/cgi-bin/fsurfer/internal` folder. 

=== Viewing the course database ===

attendees.cgi achieves this. The URL which internal lab members use is https://surfer.nmr.mgh.harvard.edu/cgi-bin/fsurfer/internal/attendees.cgi ( the https is important). 
This file can be similarly modified depending on the fields added etc. 

== FSQuestions ==


During the course, we have a system where the course takers can visit 
http://surfer.nmr.mgh.harvard.edu/cgi-bin/fsurfer/questions.cgi 
and enter any random question they can think of.

Usually, at around the final day, Doug and Bruce answer all the questions asked by the attendees. 
The database is stored in `/var/www/cgi-data/fsurfer/db/fsquestions_jul10.db`. This database needs to be cleared before every course. 

The URL where the questions can be accessed from a webpage (for internal use) is https://surfer.nmr.mgh.harvard.edu/cgi-bin/fsurfer/internal/questionslist.cgi
