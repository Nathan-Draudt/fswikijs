##language:en
#acl WikiUserGroup:read,write,delete,revert All:read

'''>>>>>>>''' [[https://surfer.nmr.mgh.harvard.edu/fswiki/UserPreferences?action=newaccount|Click here to create new account]] '''<<<<<<<'''

= NOTICE: Due to spam-bot activity, we had to temporarily disable new account creation.  Please contact fswiki DASH help AT nmr DOT mgh DOT harvard DOT edu if you would like to create a new wiki account. =

Admin note: new account access controlled by last line of /var/www/moin/wikis/fswiki/wikiconfig.py

<<Anchor(CreatingUserProfile)>>
= Creating a User Profile =
 1. In the form above, please enter your '''<<GetText(Name)>>''', '''<<GetText(Password)>>''', '''<<GetText(Password repeat)>>''' and '''<<GetText(Email)>>''', where '''<<GetText(Name)>>''' is your WikiUserName. For security reasons, your wiki password should be different from your NMR Center password. Your email is needed for you to be able to receive notifications on page changes and to recover lost login data.

 1. Click on '''<<GetText(Create Profile)>>''', and a user profile will be created for you. (Note that a common mistake is to press '''Login''' instead of '''Create Profile''' when trying to create a profile.)

Please feel free to email <<MailTo(fswiki DASH help AT nmr DOT mgh DOT harvard DOT edu, fswiki-help)>> if you have any questions or encounter any difficulties.

= NOTE =
'''Always login and edit pages using the https url (not http), as the https url bypasses the [[VarnishSurfer|page accelerator]] that is running (which doesnt play nicely with logins and edits).'''

= Logging in =
If want to login, enter your '''<<GetText(Name)>>''' and '''<<GetText(Password)>>''' and click on '''<<GetText(Login)>>'''. If you forgot your password, provide your email address and click on '''<<GetText(Mail me my account data)>>'''.

= Changing settings =
'''<<GetText(Save)>>''' updates your profile (stored on the wiki server).

= Logging out =
'''<<GetText(Logout)>>''' clears the cookie created at login.

= The Cookie =
/!\ The "ID", shown in the response page, gets saved as a cookie in your browser for the system to temporarily recognize you. It will expire next midnight - except if you choose '''<<GetText(Remember login information forever)>>''' (after being logged in), then the cookie won't expire.
