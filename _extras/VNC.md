---
title: Setting up a VNC
permalink: VNC_setup
keypoints:
setting up a lightweight VNC
--- 



### initial setup

Hint:  Consider making your terminals different colors so you can tell them apart.

| On your local machine | On a gpvm |
| :---------------------------------- | :----------------------------------- |
| Install TigerVNC  | |  
| `kinit -f` to get kberberos | |  
| open 2 terminals | |
| | `ssh -Y` to dunegpvm0X |   
| | (X is a number from 1-10)  |    
|  | Follow the [instructions for gpvm setup](https://wiki.dunescience.org/wiki/DUNE_Computing/Using_VNC_Connections_on_the_dunegpvms#Prerequisite:_Setting_up_your_window_manager_on_the_dunegpvms_) |
|                                    | write down that 8-character password!!! |
|                                    | Once you have done the basic setup:
|                                    | Run the setup script `source /nashome/d/dbrailsf/setupVNCNew.sh` |
|                                    | It will tell you go back to you local machine and edit `.ssh/config` |
|                                    | Log out of the gpvm |
| add the following to  `.ssh/config`             | |
| (<sshpord> is substituted in the instructions from the gpvm)| |
| Host dunegpvm?? | |
| HostName %h.fnal.gov| |
| User <you>>| |
| ForwardAgent yes| |
| ForwardX11 yes| |
| ForwardX11Trusted yes| |
| GSSAPIAuthentication yes| |
| GSSAPIDelegateCredentials yes| |
| LocalForward 5901 |localhost:<sshport>| |
| | |
|  You should only have to change <sshport> | |


### each time you start a work session and need to launch a VNC

| On your local machine | On a gpvm |
| :---------------------------------- | :----------------------------------- |
| remember to kinit | | 
| Start a new terminal window | |
| ssh dunegpvm0X # note no fnal.gov | |
| | source /nashome/d/dbrailsf/setupVNCNew.sh |
| Start a new terminal window | |
| Mac: open vnc://localhost:5901 | | 
| Other: use the VNC to connect tolocalhost:5901 | |
| You should now see a VNC window| | 
| | Start working | 

### if your X window loses connection

Try redo-ing `ssh dunegpvm0X` on your local machine.

If your kerberos ticket expires (26 hr default) you may have to renew it and restart the window entirely.

### cleanup

Do not leave your VNC process lying around once you are done as sooner or later it will go rogue and start eating up CPU. 