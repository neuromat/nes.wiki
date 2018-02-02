# Tutorial to install NES using a Docker container

NeuroMat prepared a Docker container that includes all you need to use NES. This tutorial includes:
* Docker installation
* Docker Toolbox installation
* First NES Docker container loading
* Using NES Docker container after first loading
* Accessing NES
* Accessing LimeSurvey
* Useful information

## Docker installation

Using the link below, you can download Docker Community Edition for several operational systems:

    https://www.docker.com/community-edition

Note: Docker for Windows requires Windows 10 Professional or Windows 10 Enterprise 64-bit. For other versions (Windows 10 Home, Windows 8, or Windows 7), you must get Docker Toolbox.

## Docker Toolbox installation

If you are using Windows and do not have the requirements to install Docker for Windows (see the topic "Docker installation"), you can install Docker Toolbox using the following link:

    https://docs.docker.com/toolbox/overview/

Note-1: in the "Select Components" installation screen, select the option "Git for Windows".

Note-2: in the "Select Additional Tasks" installation screen, select the option "Install VirtualBox with NDISS driver (default NDIS6)".

Note-3: after installation, running "Docker Quickstart Terminal", maybe Windows Firewall block the Docker loading. In this case, stop the firewall, load "Docker Quickstart Terminal", and start the firewall again.

## First NES Docker container loading

After Docker (or Docker Toolbox) installation, open the terminal (or  "Docker Quickstart Terminal" if you are using Docker Toolbox) and run the command below to download and run the NES container:


    docker run -dit -p 8087:80 -p 8088:81 neuromat/nes

## Using NES Docker container after first loading

After the first loading, NES container is already downloaded and installed in your machine. However, when you restart the machine, the container is stopped. Then, to load it again, it is necessary to known the "container id" and run the start command.

In order to know the "container id", run the command ...

    docker ps -a

... and get the "container id" related to the image "neuromat/nes". After that, run the command below using the "container id":

    docker start <container id>

## Accessing NES

After load the container, you are able to access the NES system using the port 8087, but the URL depends if you are using Docker or Docker Toolbox.

if you are using Docker (and not Docker Toolbox), you can access NES using "localhost" or the IP of your machine, e.g.:

    http://localhost:8087

However, if you are using Docker Toolbox, you will have to know the IP that the Docker Toolbox designated for this loading. To know this IP, run "Docker Quickstart Terminal" and get the IP shown in the first line. Now, you can call the URL:

    http://<docker ip>:8087

After access the login page, use the user "admin" (password "AdminNES").

## Accessing LimeSurvey

This container also contains a LimeSurvey installation. Its access is from the port 8088 and the URL depends if you are using Docker or Docker Toolbox (see the topic "Accessing NES").

    http://localhost:8088/admin

or

    http://<docker ip>:8088/admin

After access the LimeSurvey login page, use the user "admin" (password "adminN35").

## Useful information

* NeuroMat repository on Docker Hub: https://hub.docker.com/r/neuromat/
* Container NES database access: user "nes", password "nes!@#"
* Container LimeSurvey database access: user "limesurvey", password "limeN35"


