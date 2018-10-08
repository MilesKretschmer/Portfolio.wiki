I spent this week working on the Kernel module. I started by finding a way to cleanly shut down
from Kernel space, the one problem from the previous week I had yet to solve. At this point, I
could install the module, and press a button, sending a signal to a GPIO pin, which would trigger
an interrupt, and cause the Raspberry Pi to instantly shut down. Once I implemented this, I
began work on getting the module to install on the Raspberry Pi booting up. I found that I needed
to include the name of the module in a list, but after doing so, found that the Raspberry Pi did not
cleanly boot, and showed errors installing Kernel modules. I spent a while trying to figure out
whether the name of the module was different from the file name, based on looking at other
modules on the list, but was unable to find anything. After some more work, I found that I needed
to copy the files for the module into a special location where they could be accessed on boot in
order to be installed. This did not immediately work, and required a fair amount of trial and error,
as well as cleaning up other changes I had made, to get it to work properly. This was ultimately
successful, and the module installed on boot. I then uploaded the code to GitHub, and began
working on a readme file describing a procedure to install the module on other Raspberry Pis. I
developed a series of commands that I intended to copy all the files to the correct locations and
update the list of modules to be installed on boot. I then tested these commands, and booting
the original image on a Raspberry Pi that was connected to the external battery. I found in these
tests that the commands did not allow the Raspberry Pi to boot cleanly and install the module,
and that the module would shut down the Raspberry Pi during boot. I began working on these
problems the next week.
![Raspberry Pi](https://cdn.sparkfun.com//assets/parts/1/2/8/2/8/14643-Raspberry_Pi_3_B_-02.jpg)