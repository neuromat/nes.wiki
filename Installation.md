### Tutorial to prepare the homologation/production environment

#### Prerequisites

* Operational System: Ubuntu 13.10 or higher
* Apache 2 with mod_WSGI
* PostgreSQL 9.1.13
* Python 2.7.6
* Django 1.6.6
* Psycopg – integração de Django com o PostgreSQL
* Git
* Additional modules - requirements.txt file from the NES project


#### Django 1.6.5 installation

Firstly, it is necessary to install PIP, the Python packages installer:

    sudo apt-get install python-pip

Now, Django can be installed:

    pip install Django==1.6.5


#### Apache 2 installation

Before installing Apache, update the operational system (make sure you are using a 'super' user or using sudo):

    apt-get update
    ￼apt-get upgrade

Now, install the Apache 2 using:

    apt-get install apache2


#### Apache 2 with MOD_WSGI installation

    apt-get install libapache2-mod-wsgi


#### Git installation 

    apt-get install git


#### PostgreSQL installation

The PostgreSQL can be installed by downloading the last version from [PostgreSQL web site](http://www.postgresql.org/) or via apt-get as follows:

￼    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | \ ￼sudo apt-key add -
    sudo apt-get update
    sudo add-apt-repository ppa:pitti/postgresql
    apt-get install postgresql-9.3


#### Psycopg2 installation

    sudo apt-get install libpq-dev python-dev
    sudo apt-get install python-psycopg2





