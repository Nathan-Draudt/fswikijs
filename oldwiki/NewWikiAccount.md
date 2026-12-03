#acl LcnGroup:read,write,delete,revert All:

= Creating a new wiki user account =

Due to spambots creating user accounts (by the thousands), we've had to disable the ability of users to create accounts and instead create accounts for them. These are the instructions for the administrator to create a new wiki account.

 1. Log into machine Surfer (only certain NMR accounts are allowed to log into Surfer. Contact !HelpDesk if you are unable to log in.)

 1. In the following file, comment out the '''actions_excluded''' line:

 {{{
/var/www/moin/wikis/fswiki/config/wikiconfig.py
 }}}

 It should now look like this:

 {{{
# actions_excluded = DefaultConfig.actions_excluded + ['newaccount']
 }}}

 Save the file.

 1. Go to page [[https://surfer.nmr.mgh.harvard.edu/fswiki/FreeSurferWiki?action=newaccount|New Account Page]] and create an account for the the user. The name should use the 'CamelCase' format (ie. !ZekeKaufman), the password should be simple (they will change it), and email should be the users {{{<username>@mgh.harvard.edu}}} address.

 1. Once the account is successfully created, uncomment out the '''actions_excluded''' line in the wikiconfig.py file and save it. It should now look like:

 {{{
actions_excluded = DefaultConfig.actions_excluded + ['newaccount']
 }}}

 '''''Important''' The 'actions_excluded' line prevents the wiki 'newaccount' page from access. As soon as it's commented out spambots will attempt to create new spam accounts. Therefore the time spent creating the account above should be kept to a minimum. It's ok if a few account are created (you won't notice), but the {{{actions_excluded}}} line should not be left uncommented for days. A few minutes is fine.''

 1. Add user to [[WikiUserGroup]]

 1. Add user to [[LcnGroup]]

 1. Email the user their account login information. Be sure to tell the new user to change their password.

=== Cleaning up spam accounts ===

The task of hunting and eliminating spam profiles is currently automated by a daily {{{fsurfer@surfer}}} cronjob that runs {{{~/scripts/spamhunter.sh}}}. This script deletes any account assessed as spam by checking for suspicious email domains and usernames with numbers or lack of camel case. Deleted account are logged to {{{~/scripts/deleted_spam_accounts}}}. If necessary, spam cleanup can be done manually with these instructions:

The wiki user directory is located at {{{/var/www/moin/wikis/fswiki/data.181/user}}}. When a new user is created, a new file with a name like {{{1483814355.55.18307}}} is created by MoinMoin in the directory. It is a text file that you can 'cat' to view its contents.  A legitimate user will have recognizable names in the 'name' and 'email' fields, ie. somebody in the lab.  Spam generated profiles have obvious spammy-looking email addresses and name (if any). First, list the directory contents ordered by time (ls -alF).  Spam profiles tend to cluster in time (ie, ten files all having the same time of creation).  Cat the file to check for a bogus name.   Note that the file perm may have 'apache' as the owner (because MoinMoin runs as an apache process).  Ask help to change the owner of these files from 'apache' to 'fsurfer' so that the file is readable (and deletable).  Delete the files that appear to be spam.  Make note of the email address (like a .ru email extension), and then grep for other files with similar email addresses.  Check for yahoo.com email addresses, as these are often spam-created.  If the user profile name doesn't have a CamelCase user name like FredSurfansky, which is the convention that we request people follow, then it's spam and should be deleted.  If it ends-up that it wasn't a spam account, then that user will complain soon enough and a new account can be created.   This directory should be periodically 'cleaned' as it's easy to miss the creation of the spam profiles.  MoinMoin also seems to have a [[BadContent]] page, which apparently does something to prevent spam... worth checking out.
