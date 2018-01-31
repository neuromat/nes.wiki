# Tutorial to install NES using a Docker container

This tutorial includes:
* Docker installation


Docker installation

    https://www.docker.com/community-edition

Attention: if you are using on Windows, you must have the following requirements:

.aaaaa
.bbbbb
.ccccc

Otherwise...

    https://docs.docker.com/toolbox/overview/

First usage:

    docker run -dit -p 8087:80 -p 8088:81 neuromat/nes

How to use:

    https://localhost:8087
    https://localhost:8088

After a server restart, 

    docker start <container id>
