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

To get the key onto the server, we need to temporarily allow password based log in. To do this, open the the ssh config file located at `/etc/ssh/sshd_config`. Locate the line that says `# PasswordAuthentication yes` and remove the `#` comment. The file will look like this:

```
...
# To disable tunneled clear text passwords, change to no here!
PasswordAuthentication yes
#PermitEmptyPasswords no
...
```

After that is saved, restart the ssh service with `sudo systemctl restart sshd`. In on your local computer (the one with the ssh key, not the server.) Run the following command to copy your key the ubuntu server.

```
ssh-copy-id <user>@<server-ip>
```
for example
```
ssh-copy-id nries@192.168.1.12
```

You should now be able to ssh onto the server using `ssh <username>@<ip-address>`.  Revert the change made to the `/etc/ssh/sshd_conf` file and restart the ssh service to disallow password login and require login with an ssh key. At this point, the server no longer needs to have a display and keyboard to use, as we can reach the server through ssh.

## Installing and setting up Postgres
Execute the following commands to install postgres 10 onto the system
```
sudo apt install postgresql postgresql-contrib
```
When that command completes, postgres will be running on the server. Now we will log into the PostgreSQL management database to set up the database for the application to use. Enter the following command:

```
sudo -u postgres psql
```

You will be greeted with a prompt that looks like:
```
postgres=# 
```

From here we can set up the SignOnServer Database and the Database User the application will use. Execute the following sql statements (Keep track of what password is used, we will need this to supply to the application):
```
postgres=# CREATE USER sign_in_application WITH PASSWORD '********';
CREATE ROLE
postgres=# CREATE DATABASE sign_in_db;
CREATE DATABASE
postgres=# GRANT ALL PRIVILEGES ON DATABASE sign_in_db TO sign_in_application;
GRANT
postgres=# 
```

After that is finished enter `\q` to exit the psql shell. The database has now been set up, and an application user with permissions to modify the database has been created.

## Running the Application On the Server
Now we will copy the source code (from way back at the beginning) on to the server, and run it. To run the application, the java runtime environment must be installed onto the server. This can quickly be done by executing the following command:

```
sudo apt install openjdk-8-jre-headless
```

Important! Do NOT install a version of the jre greater than 8. The application has not been tested with higher jre versions. 

After the installation completes, the command `java -version` should print out a message similar to:

```
nries@signon-server-2:~$ java -version
openjdk version "1.8.0_191"
OpenJDK Runtime Environment (build 1.8.0_191-8u191-b12-0ubuntu0.18.10.1-b12)
OpenJDK 64-Bit Server VM (build 25.191-b12, mixed mode)
```

The SignIn application can now be copied onto the server. Sign out of the server and back onto your local machine. Previously we built the application and found the jar in SignOnServer/build/libs. Change directories to that location (or wherever that jar now lives). The jar can now be copied onto the server using "secure copy". To copy the jar, run the following command:

```
scp SignOnServer-<version>.jar <usre>@<server-ip>:~/
```

for example, the command might look like

```
scp SignOnServer-0.0.1-SNAPSHOT.jar nries@192.168.1.12:~/
```

Now ssh back into the server, and the jar will be present in your home directory. We would prefer that the application code doesn't reside inside the users home directory, so instead we will move it to the /opt/ directory. Create a new directory "SignInServer" and copy the jar into it.

```
mkdir /opt/SignInServer
mv SignOnServer-<version>.jar /opt/SignInServer
```

The database credentials and other configuration needs to be passed to the application. To do this, create a config file at the location `/opt/SignInServer/environment` with the following content

```
SPRING_PROFILES_ACTIVE=staging

SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/sign_in_db
SPRING_DATASOURCE_USERNAME=sign_in_application
SPRING_DATASOURCE_PASSWORD=********

SPRING_FLYWAY_URL=jdbc:postgresql://localhost:5432/sign_in_db
SPRING_FLYWAY_USER=sign_in_application
SPRING_FLYWAY_PASSWORD=********
```

We then need to create a user which the ApplicationServer runs as. We don't want the application server running as our own user, or as root. To create the user, use the `useradd` command.

```
useradd --system --no-create-home SignInApplication
```

Please note that this is the Operating System user the application will run as and is distinct concepts from the database user that we created earlier. 

Now we need to set up systemd config file. Create the following file at `/lib/systemd/system/sign-in-server.service`

```
[Unit]
Description=Web Application providing web apis for the makerspace Sign On Application
After=postgresql.service

[Service]
Type=simple
User=SignInApplication
ExecStart=java -jar /opt/SignInServer/SignOnServer-<Version>.jar
EnvironmentFile=/opt/SignInServer/environment 
```

With this then in place, refresh the system services with the command `sudo systemctl daemon-reload`. Then run the command `sudo systemctl start sign-in-server` The command will give no indication if the application succeeded, so check the status of the application with `systemctl status sign-in-server`


## NGINX Reverse Proxy