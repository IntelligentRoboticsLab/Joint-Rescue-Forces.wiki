# Installation Instructions #

The optimal chain is not defined yet, so at the end only a subset of these packages will be used. We are researching for instance the following the following chains:

* Scratch -> ROS -> Gazebo
* Blocky -> Python -> ROS -> Webots
* Matlab Live Script -> ROS -> Gazebo

## Webots ##

https://cyberbotics.com/#download (Windows / Mac / Linux)

## Ubuntu 16.04 ##

If you have already Linux, you could skip this step.

* Download an image from http://releases.ubuntu.com/16.04/
* Follow [the instructions](http://www.ubuntu.com/download/desktop/install-ubuntu-desktop) to install Ubuntu. 
* If your version of Ubuntu is older (i.e. 14.04 LTS), you could upgrade with the command do-release-upgrade or apt-get dist-upgrade (all these installation commands are executed as super-user by adding sudo command in front). If upgrading fails, search for held installations with the command dpkg --get-selections | grep hold, followed by apt-get remove PACKAGE, apt-get update and apt-get autoremove. If upgrading still fails, search for broken installations with the command grep Broken /var/log/dist-upgrade/apt.log, followed by apt-get remove PACKAGE and apt-get autoremove. 
* If your version of Ubuntu is newer (i.e. 18.04 LTS), you should lay down and wait for instructions. Seriously, according to [Gazebo](http://gazebosim.org/tutorials?tut=ros_wrapper_versions) the combination 18.04 - ROS Melodic - Gazebo 9.x is probably your best choice (but not yet tested).



