# Architecture Overview

Client -> NGINX (Reverse Proxy) -> Spring Boot App -> Postgres

# Building Server

The application server is built using gradle. Gradle provides a convenient wrapper which can be used to perform the build, which does not require the installation of any build tools. The build only requires that a java jdk 8 is installed on the build machine. Run the following command to clone and build the server:

```
git clone https://github.com/Powell-Makerspace/SignOnServer.git
cd SignOnServer/
./gradlew build
```

When the build completes, there will be a bootable jar available in build/libs/ with the name `SignOnServer-<version>.jar` This jar is the compiled application server that we will run. To test that the jar starts, use the following command.

```
cd build/libs/
java -jar SignOnServer-<version>.jar --spring.profiles.active=staging
```

The command will fallout because there is no database which to connect.


# Server Setup
The application will be installed onto a fresh installation of the ubuntu server. Ubuntu was chosen because it is a popular linux distribution with good support and a good community.

## Installing Ubuntu
Two methods of running the server are outlined: Installing to a virtual machine using VirtualBox, or installing to a physical machine using a bootable usb.  

Both installation methods involve downloading the latest ISO of ubuntu server. The ISO can be downloaded from [ubuntu's site](https://www.ubuntu.com/download/server). Make sure to download the 18.10 version and not the Long Term Support version.

### Virtual Box
This guide assumes that you have virtual box all ready installed and running properly 

Create a new virtual box by selecting the "New" button from the upper right corner. In the window that appears, fill out the following info:
* Name=SignOnServer
* Type=Linux
* Version=Ubuntu (64-bit)
and click "continue"

Allocate 4 GB of memory (4019 MB)
Use defaults for hard drive options
10 GB is perhaps a bit low for running the server, as it will host the database, although for testing the installation process, that should be more than adequate.

After the setup wizard completes, a new virtual box named "SignOnServer" will appear in the list of virtual machines in the left side.

To ensure that the virtual machine is issued an externally accessible IP address (and is therefor accessible from the host machine and elsewhere on the network) the network config needs to be set to bridged. Right click on the virtual machine and select "settings" Navigate to the Network Section. Select "Bridged Adapter" and click ok. (If you forget, this step can be done at any point in time, even with the vm running)

> #### CPU count (optional)
> By default, virtual box will create the virtual machine with only a single cpu allocated. A single cpu should be adiquit for testing. However, if you wish to increase the number of cpu's allocated to your virtual machine, right click on the machine in the menu and select "settings". Navigate to the "Systems" tab, and select the "Processor" option. Here you can adjust the cpu's to whatever you need.

The virtual machine can now be started for the first time by double clicking it in the left hand menu. Upon the first boot, you are prompted for the disk from which to boot. Select the ubuntu server ISO that was downloaded earlier. 

### Physical Server
TODO


Once in the ubuntu server boot menu, follow the prompts. Default options should be fine. When prompted with what software to install, don't install anything, we will install what we need manually later.

After following the prompts, rebooting, and losing in, you will be presented with a terminal prompt

## Setting up ssh access
SSH allows an administrator (you) to log into the server and configure it remotely. It also means we can run the server "headless" or without peripherals (display, mouse, and keyboard) attached to the server. To do that though we must set up secure access to the server.

If you do not have an ssh key yet, generate a key using the ssh-keygen command.

To get the key onto the server, we need to temporarily allow password based log in. To do this, open the the ssh config file located at `/etc/ssh/sshd_config`


