# Tutorial to install NES using a Docker container

This tutorial includes:
* Docker installation
* Installing NES Docker container
* First access to the NES
* Accessing NES after the first access 

## Docker installation

Using the link below, you can download Docker Community Edition for several operational systems.

    https://www.docker.com/community-edition

Note: Docker for Windows requires Windows 10 Professional or Windows 10 Enterprise 64-bit. For other versions (Windows 10 Home, Windows 8, or Windows 7), you must get Docker Toolbox using the link below:

    https://docs.docker.com/toolbox/overview/




First usage:

    docker run -dit -p 8087:80 -p 8088:81 neuromat/nes

How to use:

    https://localhost:8087
    https://localhost:8088

After a server restart, 

    docker start <container id>
