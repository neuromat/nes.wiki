# Tutorial to install NES using a Docker container

NeuroMat prepared a Docker container that includes all you need to use NES. This tutorial includes:
* Docker installation
* Docker Toolbox installation
* First NES Docker container loading
* Using NES Docker container after first loading
* Accessing NES

## Docker installation

Using the link below, you can download Docker Community Edition for several operational systems.

    https://www.docker.com/community-edition

Note: Docker for Windows requires Windows 10 Professional or Windows 10 Enterprise 64-bit. For other versions (Windows 10 Home, Windows 8, or Windows 7), you must get Docker Toolbox.

## Docker Toolbox installation

If you are using Windows and do not have the requirements to install Docker for Windows (see the topic above), you can install Docker Toolbox using the following link:

    https://docs.docker.com/toolbox/overview/

Note-1: in the "Select Components" installation screen, select the option "Git for Windows".
Note-2: in the "Select Additional Tasks" installation screen, select the option "Install VirtualBox with NDISS driver (default NDIS6)"
Note-3: after installation, running "Docker Quickstart Terminal", maybe Windows Firewall block the Docker loading. In this case, stop the firewall, load "Docker Quickstart Terminal", and start the firewall again.

## First NES Docker container loading

    docker run -dit -p 8087:80 -p 8088:81 neuromat/nes

## Using NES Docker container after first loading

After the first loading, NES container is already downloaded and installed in your machine. Then, to load it again, it is necessary to known the "container id" and run the start command.

In order to know the "container id", run the command ...

    docker ps -a

... and get the "container id" related to the image "neuromat/nes". After that, run the command below using the "container id":

    docker start <container id>

## Accessing NES

After load the container, you are able to access the NES system using the port 8087, but the URL depends if you using Docker or Docker Toolbox.

if you are using Docker (and not Docker Toolbox), you can access NES using "localhost" or the IP of your machine, e.g.:

    http://localhost:8087

However, if you are using Docker Toolbox, you will have to know the IP that the Docker Toolbox designated for this loading. To know this IP, run "Docker Quickstart Terminal" and get the IP shown in the first line. Now, you can call the URL:

    http://<docker ip>:8087
