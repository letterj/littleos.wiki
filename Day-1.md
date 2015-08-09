## Set up Playground

Worked through Sections 1, 2 and 3.


**Create a VirtualBox instance**
* 2GB RAM
* 8GB VirtualDisk
* littleos shared folder
* enable bi-directional copy/paste
* install ubuntu-14.04.3-desktop-amd64.iso
* `sudo apt-get install build-essential nasm genisoimage bochs bochs-sdl`

**End Result of Section 3**

The sum_of_three C function called from loader.s puts 6 in the RAX memory location
[Screen Shot](https://github.com/letterj/littleos/blob/master/images/results-day1.png)

**Special Note**

I set up a bi-directional shared directory between my rMPB and the virtualbox vm

* Created a directory on the rMBP   
* In VirtualBox for the instance under  Settings-->Shared Folders
* Added entry for the directory `/Users/<user>/<shared directory name>`
* Added Name of the share,  called it "share"
*Selected Automount
* Start up the instance
* create a directory 
* add this line to /etc/rc.local
* `mount -t vboxsf -o rw,uid=1000,gid=1000 share /home/<user>/<directory`
