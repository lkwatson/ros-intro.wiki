# Setup

Let's get your system setup to run ROS! If you're on Linux, you should follow the fairly straightforward instructions directly on the [ROS Wiki](http://wiki.ros.org/kinetic/Installation/Ubuntu). Select "Desktop-Full Install".

If you're on Windows or Mac, you have the option of using a virtual machine or Docker. A virtual machine gives you a nice GUI and is a bit more user-friendly to setup. We'll be using VirtualBox here because it's free. Docker gives you a little more power, and isn't too difficult to get running.

## VirtualBox

Start by installing VirtualBox to your machine: [VirtualBox download page](https://www.virtualbox.org/wiki/Downloads).

Then, head to the [Ubuntu downloads page](http://releases.ubuntu.com/16.04/) and download the "64-bit PC (AMD64) desktop image".

Open VirtualBox:
* In the top left of the toolbar, select "New".
* Name your new VM, and select Type: "Linux" and Version: "Ubuntu (64-bit)".
* Follow the next steps, allocating 2GB (2048 MB) and 10.00 GB (or more, to your preference).
* In the main VirtualBox window, select your new VM and hit "Start" in the top bar.
* It will ask for a disk image, select the Ubuntu ".iso" image you downloaded. 
* Your VM should launch in a new window. Follow the steps to install Ubuntu on your new VM. You may select the defaults it provides.

Once your VM is all setup, we can now install ROS!
* Follow the steps outlined in the [ROS Wiki](http://wiki.ros.org/kinetic/Installation/Ubuntu) using Terminal. Install "Desktop-Full Install".

Congrats, ROS is now installed!

It's recommended you also follow instructions to install [rosbash](https://github.com/HumaRobotics/rosbash) which adds some nifty shortcuts to bash for ROS. It's not required, but rosbash commands are used in this guide.
