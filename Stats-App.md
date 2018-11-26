# The Stats App
There is a Directory in ITC-136 called Stats-App, which contains all of the files related to an app called stats.
* Stats-App url: https://github.com/Nat-Reid/ITC-136/tree/master/Stats-App 

__*The stats app displays some basic statistics about the current state of your machine in a new terminal window.*__ 

It is currently designed to run on a machine running a recent version of Ubuntu.
***


## Contents of the Stats App
These are the three files in the Stats-App directory, and where they should be located on an Ubuntu machine:
* stats.desktop  
  * This is the app itself. It is a .desktop file which specifies that it is an application, and refers to the other two files for its content.
  * This file should be located in the /usr/share/applications directory so that you can find it with other apps
  * It can also be put in the ~/Desktop directory so it can be accessed from your desktop 

* stats.sh
  * This is the executable script that the stats.desktop app runs
  * This file must be located in the /usr/local/bin directory for the app to reference it and run properly.

* spider-web.png
  * This is the icon that for the desktop app
  * This file must be located in the ~/Documents directory for the app to have this icon

