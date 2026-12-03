#acl LcnGroup:read,write,delete,revert All:

== THIS PAGE HAS BEEN MOVED TO SHAREPOINT! ==
Please refer to this site/make edits here for the most updated information: https://partnershealthcare.sharepoint.com/sites/LCN/SitePages/FS-Issues.aspx
----
<<BR>>
<<BR>>


= FS Issues =

FS.Issues is a bug/feature-tracking system mainly for use by FS developers. This page details the setup. 

== Backend ==

FS.Issues is essentially an instance of [[http://www.redmine.org/|Redmine]]. It's a ruby program. 

The directory where the program and data are stored is `/Library/redmine-0.7/` in `hima`. It's essential that one has admin account there to change anything. 

All the configuration are stored in `yml` files in `/Library/redmine-0.7/config/`. 

`database.yml` is especially important.

== Launchctl ==

We need FS.Issues to be automatically loaded once hima gets rebooted and we need to make sure that the process is kept alive. OSX's launchctl takes care of that. (essentially the next version of crond)

The configuration for different programs to be launched by launchd are typically found in `.plist` files in `/Library/LaunchDaemons`. Take a look at the different files to get an idea.

The file relevant to us is `com.hima.RedmineServer.plist`. It looks like this:
{{{
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
        <key>KeepAlive</key>
        <true/>
        <key>Label</key>
        <string>com.hima.RedmineServer</string>
        <key>ProgramArguments</key>
        <array>
                <string>/Applications/redmine_server_init.sh</string>
        </array>
        <key>RunAtLoad</key>
        <true/>
</dict>
</plist>
}}}

The format is XML. `KeepAlive` is True which means even if the program is inadvertently killed, it's restarted. `RunAtLoad` runs the program when launchd is loaded. And the program which is run is `/Applications/redmine_server_init.sh` which looks like this:

{{{
cd /Library/redmine-0.7
ruby script/server -e development -p 3000
}}}

Essentially it calls ruby to run `script/server` in the redmine directory which starts FS.Issues. And the port is 3000. To access it from web, we issue
{{{
hima:3000
}}}
in the URL bar. 
