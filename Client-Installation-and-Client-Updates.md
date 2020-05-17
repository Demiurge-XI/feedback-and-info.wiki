## Client Installation
If you need help or are looking for installation assistance, please visit the [DSP Client Install Guide](https://wiki.dspt.info/index.php/Configuring_Your_Client)

Basic outline of steps include
* Installing the game from the CDs or the online install file
* Updating the game files for the first time
* Preforming the Check Files on FFXI (not PoL) and patching
* Setting up a way to connect to the server via [Ashita or Windower](https://github.com/Demiurge-DSP/feedback-and-info/wiki/Configuring-your-client-launcher-(Ashita-or-Windower)) 
* Downloading your copy of the xiloader. 
  * Making sure you have installed the MSVC 2015 Runtimes x86 version for the xiloader

You may also run into some errors if this is your first time. So make sure you check the [DSP Client Install Guide](https://wiki.dspt.info/index.php/Configuring_Your_Client#Common_Errors) for the three Dynamic Link Library files listed.  Chances are if Windower or Ashita are not working and you have already used the **r-click** -> **run as admin** steps, you may need the three **.dll** files found in the Common Errors section of the linked page. 

## Client patch steps (using POL)
* Step 1.<br>Open playonline viewer (NOT ashita/windower - open POL directly).

* Step 2.<br>Select "Check Files" but and then "Final Fantasy XI" don't begin yet. If an installer window comes up, just cancel it.

[[images/Setup_Step_2.jpg|alt=step_2|width=320|height=241]]
<br>

* Step 3.<br>Browse into your FFXI install directory, will look something like
Code:
\PlayOnline\SquareEnix\FINAL FANTASY XI
Now browse into ROM, then into a directory just named the number 0

[[images/Setup_Step_3.jpg|alt=step_3|width=640|height=210]]
<br>

* Step 4.<br>Delete, yes DELETE, 0.dat (again, that is a zero)

* Step 5.<br>Go back to that POL viewer you still have open (You DO still have it open, don't you? If not, slap yourself and return to step 1 ! :smile:). Start the file check. It will check your local files, see 0.dat is missing, then report that it found 1 problem and ask to fix it. Go ahead and ok that, and it will recheck your files AGAIN except this time against the latest version on SE's servers. When that finishes it will finally begin updating. Ain't SE's update system grand? /sarcasm.

**DISCLAIMER: Removing rom/0/0.dat has worked for thousands of people without issue. Not all files get found and replaced by the updater process, so do not listen to anyone telling you to delete a different file. These instructions have always worked if they were followed correctly. I cannot be held responsible if you screw up your client and have to reinstall from scratch. :smile:**


## ROM Sets

If you are looking for the ROM sets, please visit [this page for the most recent files](http://9994.jumpingcrab.com/xi.html)