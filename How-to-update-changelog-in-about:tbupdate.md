After update is installed, JonDoBrowser shows `about:tbupdate` page.  
This page contains changelog, browser icon and redirect link for further request about update.  

## Replace browser icon & redirect link  
For replacing browser icon and redirect link, please refer to [this wiki page](https://github.com/jondos/jondobrowser-torbrowser/wiki/Patching-v7.5a1#change-abouttbupdate-page--details-link).

## Editing changelog  
After update is installed, JonDoBrowser opens `about:tbupdate` page, which doesn't contain any changelog yet.  
After `about:tbupdate page` is loaded, JonDoBrowser will load `JonDoBrowser_Install_Path/Browser/JonDoBrowser/Docs/ChangeLog.txt` to fill the blanks.  
This file is a copy of [ChangeLog.txt](https://github.com/jondos/jondobrowser-build/blob/jondobrowser-7.5/projects/tor-browser/Bundle-Data/Docs/ChangeLog.txt) in this repository.  
So, in order to change the content in `about:tbupdate`, `ChangeLog.txt` should be edited.  
ChangeLog.txt contains changelogs for all versions.  
JonDoBrowser will only show the first block, which is separated by a single empty line.  
Remember **NOT TO ADD AN EMPTY** line until you are done.  