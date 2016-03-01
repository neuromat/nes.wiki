### Tutorial to prepare the homologation/production environment

#### Prerequisites

* Operational System: Ubuntu 14 or higher
* Apache 2 with mod_WSGI (version 2.4)
* PostgreSQL 9.3
* Python 2.7.6
* Django 1.6.6
* Psycopg2 (to integrate Django and PostgreSQL)
* Git
* Additional python packages - listed in 'requirements.txt' file available at NES source-code
* LimeSurvey 2.06

#### Important technical information

Before you start, you have to consider some settings that are assumed to install this version. These are suggestions only, and you can change to your specific installation.

NES root directory: `/var/www/`
We think it is important to include a virtualenv () in order to isolate the environment for NES and ensure that it will not interfere in other configurations that the machine already has.

virtualenv name:`nes-system`

We are going to indicate when the action has to be done inside the virtualenv.
 
user for installation: `nes`

database name: `nes`
database user: `user_nes`
password for database user: `ne$`


#### Apache 2 installation

Before installing Apache, update the operational system (make sure you are using a 'super' user or using sudo):

    sudo apt-get update
    sudo apt-get upgrade

Firstly, install Apache 2 using:

    sudo apt-get install apache2

If some questions asking to continue, type `yes`.

#### Apache 2 with MOD_WSGI installation

    sudo apt-get install libapache2-mod-wsgi


#### PostgreSQL installation

The PostgreSQL can be installed by downloading the last version from [PostgreSQL web site](http://www.postgresql.org/) or via apt-get as follows:

    sudo apt-get install wget ca-certificates
    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | \ ￼sudo apt-key add -
    sudo apt-get update
    sudo apt-get upgrade
    sudo add-apt-repository ppa:pitti/postgresql
    sudo apt-get install postgresql-9.3
    sudo apt-get install postgresql-server-dev-9.3

#### Preparation for Psycopg2 installation

    sudo apt-get build-dep python-psycopg2
    sudo apt-get install libpq-dev python-dev

Don't do this now (it is updated at requirements.txt, below):
    sudo apt-get install python-psycopg2


#### Pip installation

Now, it is necessary to install PIP, the Python packages installer:

    sudo apt-get install python-pip


#### Git installation 

    sudo apt-get install git


#### Virtualenv installation

     sudo pip install virtualenv

     cd /var/www

The virtualenv must be created with the correct python version:

     sudo virtualenv nes-system -p /usr/bin/python2.7


#### NES source-code and additional modules

Firstly, access the directory configured in the Apache as DocumentRoot (default is /var/www).

    cd nes-system/

Now activate virtualenv:

    source bin/activate

Next steps will be executed inside virtualenv.

And clone the NES project and checkout the current version:

    sudo git clone -b DEV-0.2.2 https://github.com/neuromat/nes.git


Change user owner in order to complete installation:

    sudo chown -R nes /var/www/nes-system/

    
After download the source-code, install the additional python packages using the requirements file:

    cd nes/patientregistrationsystem/qdc/
    pip install -r requirements.txt

Create a new directory, called media, and change its ownership:

    mkdir media

    sudo chown -R www-data media


### Create wsgi.py file (development environment)

If you are creating a development environment, you have to create the `wsgi.py` file in the sub-directory `qdc` (qdc/wsgi.py) using the code below or downloading [here](https://raw.githubusercontent.com/neuromat/nes/DEV-0.3.0/resources/wsgi/wsgi_dev_template.py) (remembering to rename it to `wsgi.py` on qdc sub-directory):

    """
    WSGI config for qdc project.
    
    It exposes the WSGI callable as a module-level variable named ``application``.
    
    For more information on this file, see
    https://docs.djangoproject.com/en/1.6/howto/deployment/wsgi/
    """
    
    import os
    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "qdc.settings")
    
    from django.core.wsgi import get_wsgi_application
    application = get_wsgi_application()


### Create wsgi.py file (production environment)

If you are installing in the production environment, you have to create the `wsgi.py` file in the sub-directory `qdc` (qdc/wsgi.py) using the code below or downloading [here](https://raw.githubusercontent.com/neuromat/nes/DEV-0.3.0/resources/wsgi/wsgi_prod_template.py) (remembering to rename it to `wsgi.py` on qdc sub-directory).

Create/Edit wsgi.py:

    sudo nano /var/www/nes-system/nes/patientregistrationsystem/qdc/qdc/wsgi.py


The file must contain:

    # -*- coding: utf-8 -*-

    """
    WSGI config for qdc project.
    It exposes the WSGI callable as a module-level variable named ``application``.
    For more information on this file, see
    https://docs.djangoproject.com/en/1.6/howto/deployment/wsgi/
    """
    # import os
    # os.environ.setdefault("DJANGO_SETTINGS_MODULE", "qdc.settings")
    # from django.core.wsgi import os
    # os.environ.setdefault("DJANGO_SETTINGS_MODULE", "qdc.settings")
    # from django.core.wsgi import get_wsgi_application
    # application = get_wsgi_application()

    import os
    import sys
    import site

    # Add the site-packages of the chosen virtualenv to work with
    site.addsitedir('/var/www/nes-system/lib/python2.7/site-packages')

    paths = ['/var/www', '/var/www/nes-system', '/var/www/nes-system/nes', '/var/www/nes-system/nes/patientregistrationsystem', '/var/www/nes-system/nes/patientregistrationsystem/qdc',]

    for path in paths:
        if path not in sys.path:
            sys.path.append(path)

    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "qdc.settings")

    # Activate virtual env
    activate_env=os.path.expanduser("/var/www/nes-system/bin/activate_this.py")

    from django.core.wsgi import get_wsgi_application
    application = get_wsgi_application()


#### Create apache's log directory for NES:

    cd /var/log/apache2
    sudo mkdir nes

#### Configuration of the MOD_WSGI as a default virtual host

Open the configuration file as follows:

    sudo nano /etc/apache2/sites-available/nes.conf

After, insert the following content remembering that the paths provided should be changed according to the configuration used in the installation:

    <VirtualHost *:80>
           ServerName servername.test
           ServerAdmin webmaster@servername.test
           DocumentRoot /var/www/nes-system/nes/patientregistrationsystem/qdc
           WSGIDaemonProcess qdc python-path=/var/www/nes-system/nes/patientregistrationsystem/qdc:/var/www/nes-system/nes/env/lib/python2.7/site-packages
           WSGIProcessGroup qdc
           WSGIScriptAlias / /var/www/nes-system/nes/patientregistrationsystem/qdc/qdc/wsgi.py
           <Directory "/var/www/nes-system/nes/patientregistrationsystem/qdc/quiz/static">
                  Order allow,deny
                  Allow from all
           </Directory>
           Alias /static/admin "/var/www/nes-system/nes/patientregistrationsystem/qdc/quiz/admin"
           <Directory "/usr/lib/python2.7/dist-packages/django/contrib/admin/static/admin">
                   Order allow,deny
                   Options Indexes
                   Allow from all
                   IndexOptions FancyIndexing
           </Directory>
           <Directory "/var/www/nes-system/nes/patientregistrationsystem/qdc">
                   Order allow,deny
                   Options Indexes
                   Allow from all
                   IndexOptions FancyIndexing
           </Directory>
           <Directory "/var/www/nes-system/nes/patientregistrationsystem/qdc/media">
               Order allow,deny
               Options Indexes
               Allow from all
               IndexOptions FancyIndexing
           </Directory>
           Alias /static/admin /var/www/nes-system/nes/patientregistrationsystem/qdc/quiz/admin
           Alias /static/ /var/www/nes-system/patientregistrationsystem/qdc/quiz/static/
           ErrorLog ${APACHE_LOG_DIR}/nes/ssl_error.log
           CustomLog ${APACHE_LOG_DIR}/nes/ssl_access.log combined
    </VirtualHost>


Enable nes.conf:

    cd /etc/apache2/sites-available

    sudo a2ensite nes

    sudo service apache2 reload


#### Local settings file

Now, it is necessary to configure local settings, e.g. database configuration. For this, NES will looking for a file named `settings_local.py` in the `qdc\qdc\` folder (same directory that is located `settings.py`).

[Here](https://raw.githubusercontent.com/neuromat/nes/DEV-0.3.0/resources/settings/settings_local_template.py) you can find a template file (remembering to rename it to `settings_local.py`), where you can configure these constants:

* `DATABASES` settings: 

 | Fields    | Description                  | Example               |
 | --------- | ---------------------------- | --------------------- |
 | NAME      | Database name                | nes                   |
 | USER      | Database user name           | user_nes              |
 | PASSWORD  | Password database user name  | ne$                   |
 | HOST      | Database host name or IP     | example.server.name   |

For our example, we are going to change the field HOST :: "localhost" for testing purposes only.

* `LIMESURVEY` settings:

 | Fields       | Description                              | Example                                 |
 | ------------ | ---------------------------------------- | --------------------------------------- |
 | URL_API      | LimeSurvey local URL for API using       | http://example.limesurvey.server.com    |
 | URL_WEB      | LimeSurvey local URL for Browser using   | http://example.limesurvey.server.com    |
 | USER         | LimeSurvey user name                     | lime_user                               |
 | PASSWORD     | LimeSurvey user password                 | lime_u$er                               |

* `E-MAIL` settings:

 Definitions of these fields can be found [here](https://docs.djangoproject.com/en/1.6/ref/settings/).

 | Fields              | Example                 |
 | ------------------- | ----------------------- |
 | EMAIL_USE_TLS       | True                    |
 | EMAIL_HOST          | smtp.example.com        |
 | EMAIL_PORT          | 587                     |
 | EMAIL_HOST_USER     | smtp.user@example.com   |
 | EMAIL_HOST_PASSWORD | smtp.user_pwd           |
 | DEFAULT_FROM_EMAIL  | smtp.user@example.com   |
 | SERVER_EMAIL        | EMAIL_HOST_USER         |

* `INSTITUTION` settings:

 | Fields              | Example                         |
 | ------------------- | -----------------------         |
 | CONTACT_INSTITUTION | Institution name                |
 | CONTACT_EMAIL       | contact at example dot com      |
 | CONTACT_URL         | https://institution_site.com    |
 | LOGO_INSTITUTION    | logo-institution.png            |


Commands to upload file and rename it to settings_local.py are:

    cd /var/www/nes-system/nes/patientregistrationsystem/qdc/qdc/

    sudo wget https://raw.githubusercontent.com/neuromat/nes/DEV-0.3.0/resources/settings/settings_local_template.py
    
    sudo cp settings_local_template.py settings_local.py

Edit settings_local.py and change your settings:

    sudo nano /var/www/nes-system/nes/patientregistrationsystem/qdc/qdc/settings_local.py

Insert the logo-institution.png file into /var/www/nes-system/nes/patientregistrationsystem/qdc/static/quiz/imgs folder of NES:

    cp <your_logo_institution> /var/www/nes-system/nes/patientregistrationsystem/qdc/static/quiz/imgs/

#### Creating database and database tables

After installing NES, it is necessary to create tables in database.

Enter PostgreSQL shell:

    sudo su - postgres


Create database user (don't forget to include the correct password and include this same information to settings_local.py, explained above:

    psql -c "CREATE USER user_nes WITH PASSWORD ’ne$’;"


Create the database, using database user (again, remember to change database name and owner in the settings_local.py, if it is different from the below):

    createdb nes --owner=user_nes


Leave PostgreSQL shell and go back to terminal:

    exit

Activate virtualenv:

    cd /var/www/nes-system/
    
    source bin/activate

Change path to:
 
    cd /var/www/nes-system/nes/patientregistrationsystem/qdc

##### IMPORTANT Information:

> Next step is going to ask for username and password. You have to pay attention to this information, because you will use it as the first user of NES.


Create tables:

    python manage.py syncdb --all

It is going to ask to create a superuser. Answer 'yes' when asked if you want to create one. Enter username or accept the suggestion, write the password and e-mail. 

    
    It is important to keep this username and password, because it is going to be the first user of NES.
    

(maybe it appears an error about creating custom_user, but this is something that won't interrupt your installation. Continue steps below.) 

    python manage.py migrate


To guarantee everything is ok, type again the command below:

    python manage.py syncdb


#### Loading initial data to NES database

    cd /var/www/nes-system/nes/patientregistrationsystem/qdc

    chmod +x add_initial_data.py

    python add_initial_data.py

Look at [[Script for Creating Initial Data]] to see more details.

#### Loading ICD data

Go to Github nes/resources/load-idc-table/ directory and see the instructions to load ICD data:

load-icd-table directory: how to load icd (International classification of diseases) table to NES.

1.  Unzip CID10CSV.zip. It contains the international classification of diseases provided by Brazilian government (http://www.datasus.gov.br/cid10/V2008/cid10.htm).
1.  Copy CID-10-CATEGORIAS.CSV and CID-10-SUBCATEGORIAS.CSV to /tmp directory.
1.  Run the postgres script inside the file cid10_etl.sql in NES database.

Commands to execute steps defined above are:

    cd /var/www/nes-system/nes/resources/load-idc-table/

    cp CID10CSV.zip /tmp/

    unzip CID10CSV.zip

Enter PostgreSQL:

    sudo su - postgres

Inside postgres shell:

    psql -d nes -a -f /var/www/nes-system/nes/resources/load-idc-table/cid10_etl.sql


If everything ran correctly, you should see the following information:

![Screenshot showing the result of running cid10_etl.sql]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/cid10_etl_sql_result.png)

Leave PostgreSQL:

    exit

Next step is [[Script for Creating Initial Data]] 

#### Managing static directory

    cd /var/www/nes-system/nes/patientregistrationsystem/qdc

    mkdir static

    sudo chown -R root static

    cd /var/www/nes-system/nes/patientregistrationsystem/qdc/qdc

    nano settings_local.py


Edit the following line from file:

    STATIC_ROOT = '/var/www/nes-system/nes/patientregistrationsystem/qdc/static'


Access the project directory (/var/www/nes-system/nes/patientregistrationsystem/qdc/) and run the following command to collect the static files:

    cd /var/www/nes-system/nes/patientregistrationsystem/qdc/

    python manage.py collectstatic


#### Finishing NES installation

For the changes to take effects, restart Apache running the command:

    sudo service apache2 restart

Verify NES is working:

    cd /var/www/nes-system/nes/patientregistrationsystem/qdc$

    python manage.py runserver


It will appear the following messages, if it is running correctly:

    Validating models...
    0 errors found
    February 05, 2016 - 18:07:22
    Django version 1.6.6, using settings 'qdc.settings'
    Starting development server at http://127.0.0.1:8000/
    Quit the server with CONTROL-C.

Go to web browser and type:

    http://127.0.0.1:8000/home

And you should see NES login screen. Login using information from [[Important Information| Installation#important-information]] section.

You can use NES for a while, without changing questionnaires, because LimeSurvey is not installed yet.

Type `CONTROL-C` at the terminal to leave the test environment.


#### References


-  [Apache2 and MOD_WSGI](https://www.digitalocean.com/community/tutorials/how-to-run-django-with-mod_wsgi-and-apache-with-a-virtualenv-python-environment-on-a-debian-vps)

-  [Virtual Hosts configuration in the Apache](https://www.digitalocean.com/community/tutorials/how-to-run-django-with-mod_wsgi-and-apache-with-a-virtualenv-python-environment-on-a-debian-vps)

-  [Git](https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-14-04)

-  [Python-PIP](https://pip.pypa.io/en/latest/installing.html#using-the-installer)

-  [Django installer](https://www.djangoproject.com/download/#.html)


### Next steps 
1. [[Administration Interface]]
1. [[LimeSurvey Installation| LimeSurvey]]
1. [[Guidelines to Integrate NES and LimeSurvey]]