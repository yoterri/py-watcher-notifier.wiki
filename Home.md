Follow these steps to have the program up and running.  


**1)** # yum install inotify-tools  
**2)** # pip install pyinotify  
**3)** You probably will need to increase the value at file /proc/sys/fs/inotify/max_user_watches  
**4)** Open the config.py file and set your values  
**5)** run the watcher.py script. (recommend to run at startup. [How to](http://stackoverflow.com/questions/12973777/how-to-run-a-shell-script-at-startup))  
**6)** Add a cron to execute notifier.py script every 1 minute 
