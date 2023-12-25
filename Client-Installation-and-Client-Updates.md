## Client Installation
#### Prerequisites
* An archive opening program, such as [7-zip](http://www.7-zip.org/download.html).
* MSVC x86 version runtimes - even if your OS is 64bit (if you get errors about a missing DLL, you are missing a runtime) <br> As time goes on and programs get updated, the version required can change: 2015, 2017, etc. <br> Generally searching the error message will tell you which version the program is expecting. <br> Depending on what operating system you use, you may already have a newer version of these runtimes.
* A compatible version of the loader.<br>One comes with Ashita - this will not work until the Ashita dev updates it. You need LSB's [xiloader](https://github.com/Demiurge-XI/xiloader/releases/).
* If a fresh install that has never updated, you will need to either sign into the official game first (trial account works) or [this patch](https://disk.yandex.com/d/Z4wEvbGClusvKA).

#### Basic outline of steps include
* Installing the game from the CDs or the online install file
* Updating the game files for the first time
* Preforming the Check Files on FFXI (not POL) and patching
* Downloading your copy of [xiloader](https://github.com/LandSandBoat/server/wiki/Client-Setup-Windows#4-xiloader)
* Make sure your profile in Windower or Ashita uses `xiloader.exe`, ***not*** `pol.exe` It is recommended to place xiloader in its own sub folder that is not on your desktop or inside "program files". `C:\xiloader\xiloader.exe` works fine. **See [this link](https://github.com/LandSandBoat/server/wiki/Client-Setup-Windows#6-launcher-configuration) for profile configuration details.**

You may also run into some errors if this is your first time. So make sure you check the [LSB Client Install Guide](https://wiki.LSBt.info/index.php/Configuring_Your_Client#Common_Errors) for the three Dynamic Link Library files listed.  Chances are if Windower or Ashita are not working and you have already used the **r-click** -> **run as admin** steps, you may need the three **.dll** files found in the Common Errors section of the linked page.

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


## ROM/dat Sets
If you are looking for ROM/dat file sets, please visit ~~[9994.jumpingcrab.com](http://9994.jumpingcrab.com/xi.html)~~ or [tehkrizz.net](http://tehkrizz.net/FFXI/downloads.php) 

_As of November 8th 2022, the cloud host that jumpingcrabs files were on mass deleted the files without warning. At present, tehkrizz is now the only place to reliably find romdat sets._
