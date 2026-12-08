||Up to TkMeditGuide||Back to [[../TkMeditCommandLineOptions| TkMeditCommandLineOptions]]||

#  Crash Recovery 

If tkmedit segfaults (makes a memory access violation), and it will, and the user has edited the Main volume, the volume will be saved in the /tmp directory. This can be reloaded by loading the volume from that directory, i.e.

'''''tkmedit -f /tmp'''''
