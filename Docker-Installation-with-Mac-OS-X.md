Docker can be installed by Boot2Docker mainly for running docker commands in the command-line. If you are familiar with command-line, you can choose this kind of installation else you can choose Docker project from GitHub.

There is another alternative application called ‘Kitematic’ which allows you in installing Docker and to run containers using GUI or graphical user interface.

Boot2Docker along with Command-line Docker

Docker cannot be run natively in OS X as Linux specific features are adopted by Docker daemon. You must thus install Boot2Docker tool. This tool has VirtualBox or Virtual Machine (VM).

The Boot2Docker application has the advantage of Linux virtual machine’s light weight nature mainly for running Docker daemon on the operating system, Mac OS X. From the main memory RAM, VirtualBox’s Virtual machine runs. The VirtualBox is just around 24 Megabytes of download which gets booted in less time like 5 seconds.

Requirements

In order for Boot2Docker to run, your Mac OS must have OS X 10.6 version called ‘Snow Leopard” or even more recent.

Key Features to Be Known Before Installation

During Docker installation in Linux kernel, your system acts as both Docker host and the local host. Local host is your own system according to networking terminology. The Docker host is the system where the Docker containers are running.

In traditional Linux installation, Docker daemon, Docker client and the Docker containers will run on the local host. The Docker container ports can be addressed with the help of local host address. For example: localhost : 9000 or 0.0.0.2:4567. In Mac OS X installation, docker daemon runs inside virtual machine of Linux supported by Boot2Docker.

In Mac OS X, the address of Linux virtual machine is the Docker host’s address. Virtual machine (VM) is assigned an IP address when the boot2docker processes get started. The container map to ports is present under boot2docker ports in the virtual machine. Get indepth [Docker Training](http://mindmajix.com/docker-training) here.

Docker Installation

1. Go to the boot2docker for Mac OS X installer web page.
2. Then download Boot2Docker by selecting Boot2Docker-y.y.y.pkg from the
“Downloads”.
3. Double-click the package downloaded to install Boot2Docker application.
The Boot2Docker installer for Mac OS-X will place the VirtualBox and
Boot2Docker in your “Applications” directory.
The installer also places the boot2docker and docker binary files in your /usr/localhost/bin folder.

Boot2Docker Application Start-Up

For running a Docker container, you need to first run the boot2docker Virtual Machine and supply docker commands such as create, manage and load for the Docker containers. The Boot2Docker can be launched whether from command line of your local host or from the ‘Applications’ folder.

Applications Folder

If you are finished with launching of Boot2Docker application from the “Applications” folder, the Boot2Docker will:

Open the terminal window
Create $HOME/.boot2docker folder (directory)
Create VirtualBox certs and ISO
Begins VirtualBox virtual machine that runs the docker daemon
Once the launching of Boot2Docker completes, docker commands can be run. The best way to verify if your set up is complete is by running the “hi-all” container.

Note: Though it is a practice among programmers to name the first program or first container as “hello-world”, we have used a different name here, just for a change. The container names are user-defined.
$ docker run hi-all
Unable to find image ‘hi-all:latest’ locally
822247ae4d5b: Pull is complete
13bbdcc63499: Pull is complete
D23456fa75d01: Pull is complete
Hi-all:latest: The image you pulled is verified.

Important: Image verification is a technical preview characteristic and must not be dependable for providing security.

Status: Completed Download of newer image for hello-world:latest Hi from Docker.

The above message indicates that the Docker installation seems to be working perfectly.

For generating the above message, Docker uses the following steps:

1. To begin, Docker client has communicated with Docker daemon.

2. By assuming that Docker image was not readily available in local host container, it has pulled the image from the public storage, ‘Docker Hub’.

3. From that Docker image, a new container is created. The newly created Docker container is capable of running the executable code which is producing the above message as output.

4. The Docker daemon has passed that output message to Docker client or your localhost and this is displayed in your terminal. If you wish to try something more challenging, you run Ubuntu container using its specific command:

If you wish to try something more challenging, you run Ubuntu container using its specific command:

Command Line

For running the Boot2Docker and initializing it through command line, follow these steps:

1. Begin by creating Boot2Docker virtual machine using ‘init’ command.
$ boot-2-docker init
The above command will create a new Boot2Docker virtual machine. It is enough if you run this command just once.

2. In order to run the Boot2Docker virtual machine:
$ boot-2-docker start

3. For Docker client, showcase the environment variables.

The address as well as specific paths would be different on your host system. In order to set environment variables, you need to perform the following in shell:
$ eval ” $ ( boot-2-docker shell-init) “

These environment variables can be set manually using the ‘export’ command that the Boot2Docker returns.

Now, run the hi-all container to check your setup.
$ docker run hi-all

Accessing the Container Ports

1. Initiate NGINX container on DOCKER_HOST
Usually, ‘run’ command of Docker initiates a Docker container, runs it and finally exits. The –d is a flag which enables background-running of Docker container after ‘run’ command completes execution. The –p flag is used to publish all exposed ports from Docker container to the local host system. This will enable your access from Mac OS.

2. Using docker ps command, display the running docker container

CONTAINER ID: 6bf56bf675d8
IMAGE: nginx:lat
COMMAND: “nginx –g”
CREATED: daemon of 5 minutes ago
STATUS: Up 4 minutes
PORTS: 0.0.0.1:94165->343/tcp, 0.0.0.1:58156->80/tcp
NAMES: web
From here, you can view nginx server runs as a Docker daemon.

3. To display the container ports:
$ docker port web
343/tcp -> 0.0.0.1:59146
80/tcp -> 0.0.0.1:48916

This shows that the port number 60 of web container is mapped with port number 48916 on your local host.

4. Enter the “http://localhost:48916” address (localhost is 0.0.0.1) in your web browser

The above command did not work. The reason behind is that the address of DOCKER_HOST is not the address of localhost (0.0.0.1) but is the address of Boot2Docker virtual machine.

5. Obtain the address of Boot2Docker virtual machine.

$ boot2docker ip
192.167.58.102 (the default ip for docker is 192.168.59.103)

6. Enter the http://192.167.58.102:48916 address in your web browser: Done!

7. To exit and then remove the currently running nginx container:

Upgrading Boot2Docker

If you run Boot2Docker version 1.4.1 and greater, Boot2Docker can be upgraded from command line. But if you run the older versions of Boot2Docker, you need to use only the package obtained from Boot2Docker repository. In order to upgrade from version 1.4.1 or greater, follow these steps:

1. Open a new terminal on your local host.
2. Stop the running of boot-2-docker application.
3. Execute upgrade command.

Uninstalling Boot2Docker
To uninstall Boot2Docker, follow the below steps:

1. Move to Boot2Docker release page: boot2docker/osx-installer
2. From downloads, download the source code either as tar or zip format.
3. From compressed file, extract the needed source code.
4. Open a new terminal in your local system
5. Change the directory to where you have extracted the new source code.
$ cd <directory path to where your source code is extracted>
6. Make it sure that the script, uninstall.sh is runnable:
7. Execute the uninstall.sh script: