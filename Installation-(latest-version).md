### Tutorial to install the latest version of NES.

#### Important technical information
* This guide walks through an installation by using packages available through Debian 9 (code name: Stretch), but can easily be adapted to other Unix operating systems.
* Using virtualenv to install NES is recommended. This is because when you use virtualenv, you create an isolated environment with its own installation directories.
* Latest version of NES works only with Python 3.
* Before installing your software, you should first prepare a place for it to live. For demonstration purposes, we will use the /var/www directory. 

#### Initial setup

1. Before running through the steps of this tutorial, make sure that all of your repositories are up to date:

    > apt-get update

2. Install some packages:

    > apt-get install python-pip git virtualenv graphviz

3. Create the virtualenv (check the correct python version you are using):

    > virtualenv nes-system -p /usr/bin/python3.5

4. Run the following to activate this new virtual environment:

    > source nes-system/bin/activate

5. Next steps will be executed inside virtualenv.

    > cd nes-system

6. Clone the NES. Check the latest TAG version [here](https://github.com/neuromat/nes/releases):

   > git clone -b TAG-X.X https://github.com/neuromat/nes.git

7. After download the source-code, install the additional python packages using the requirements file and create a new directory, called media:

    > cd nes/patientregistrationsystem/qdc/

    > pip install -r requirements.txt

    > mkdir media

8. Now you need to install the NWB package, that is installed from the source-code:

    > cd ../../..

    > git clone https://github.com/AllenInstitute/nwb-api.git

    > cd nwb-api/ainwb

    > python setup.py install

#### Deploying NES with Apache, PostgreSQL and mod_wsgi 

1. Install the packages:

    sudo chown -R www-data media


##### Modify the wsgi.py file

Edit wsgi.py:

    nano qdc/wsgi.py

The file must contain:

    # -*- coding: utf-8 -*-

    """
    WSGI config for qdc project.
    It exposes the WSGI callable as a module-level variable named ``application``.
    For more information on this file, see
    https://docs.djangoproject.com/en/1.6/howto/deployment/wsgi/
    """
    import os
    import sys
    import site

    # Add the site-packages of the chosen virtualenv to work with
    site.addsitedir('/var/www/nes-system/lib/python3.5/site-packages')

    # Add the paths according to your installation
    paths = ['/var/www', '/var/www/nes-system', '/var/www/nes-system/nes', '/var/www/nes-system/nes/patientregistrationsystem', '/var/www/nes-system/nes/patientregistrationsystem/qdc',]

    for path in paths:
        if path not in sys.path:
            sys.path.append(path)

    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "qdc.settings")

    # Activate virtual env
    activate_env=os.path.expanduser("/var/www/nes-system/bin/activate_this.py")

    from django.core.wsgi import get_wsgi_application
    application = get_wsgi_application()


##### Create a virtual host

    sudo nano /etc/apache2/sites-available/nes.conf

After, insert the following content remembering that the paths and the ServerName provided should be changed according to your installation:

    <VirtualHost *:80>
    	ServerName nes.example.com
    	WSGIProcessGroup nes
    
    	DocumentRoot /var/www/nes-system/nes/patientregistrationsystem/qdc
    
    	<Directory />
    		Options FollowSymLinks
    		AllowOverride None
    	</Directory>
    
    	Alias /media/ /var/www/nes-system/nes/patientregistrationsystem/qdc/media/ 
    
    	<Directory "/var/www/nes-system/nes/patientregistrationsystem/qdc">
    		Require all granted
    	</Directory>
    
    	WSGIScriptAlias / /var/www/nes-system/nes/patientregistrationsystem/qdc/qdc/wsgi.py application-group=%{GLOBAL}
    	WSGIDaemonProcess nes lang='en_US.UTF-8' locale='en_US.UTF-8'

    	Alias /static/ /var/www/nes-system/nes/patientregistrationsystem/qdc/static/ 
    
    	ErrorLog ${APACHE_LOG_DIR}/nes_ssl_error.log
    	LogLevel warn
    	CustomLog ${APACHE_LOG_DIR}/nes_ssl_access.log combined
    </VirtualHost>


IMPORTANT: note the attribute 'application-group=%{GLOBAL}', which is usually not required. It is important to configure it because of the mne library, as explained [here](https://serverfault.com/questions/514242/non-responsive-apache-mod-wsgi-after-installing-scipy/697251#697251?newreg=0819baeba10e4e92a0f459d4042ea98d)

IMPORTANT-2: note the lines with the WSGIProcessGroup and WSGIDaemonProcess directives. They are important to configure the locale used by external libraries, as pydot. Without these directives, special characteres used by, for example, pydot, can not be accepted and an exception could be thrown. The tips were get [here](http://blog.dscpl.com.au/2014/09/setting-lang-and-lcall-when-using.html) and [here](http://modwsgi.readthedocs.io/en/develop/configuration-directives/WSGIDaemonProcess.html) the wsgi_mod configurations are explained. To configure the WSGIDaemonProcess directive properly, check the encode running the command "echo $LANG" in the terminal. Sometimes the server uses the "pt_BR.UTF-8", e.g.

Enable nes.conf:

    cd /etc/apache2/sites-available

    a2ensite nes

    systemctl reload apache2


#### Local settings file

Now, it is necessary to configure local settings, e.g. database configuration. For this, NES will looking for a file named `settings_local.py` in the `qdc\qdc\` folder (same directory that is located `settings.py`).

[Here](https://raw.githubusercontent.com/neuromat/nes/DEV-0.3.0/resources/settings/settings_local_template.py) you can find a template file (remembering to rename it to `settings_local.py`), where you can configure these constants:

* `DATABASES` settings: 

 | Fields    | Description                  | Example               |
 | --------- | ---------------------------- | --------------------- |
 | NAME      | Database name                | nes                   |
 | USER      | Database user name           | user_nes              |
 | PASSWORD  | Password database user name  | ne$                   |
 | HOST      | Database host name or IP     | localhost             |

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

    sudo wget https://raw.githubusercontent.com/neuromat/nes/TAG-0.12.0/resources/settings/settings_local_template.py
    
    sudo cp settings_local_template.py settings_local.py

Edit settings_local.py and change your settings (as the example show in the previous table):

    sudo nano settings_local.py

Insert the logo-institution.png file into /var/www/nes-system/nes/patientregistrationsystem/qdc/static/quiz/imgs folder of NES:

    cp <your_logo_institution> /var/www/nes-system/nes/patientregistrationsystem/qdc/static/quiz/imgs/

#### Creating database and database tables

After installing NES, it is necessary to create tables in database.

Enter PostgreSQL shell:

    sudo su - postgres


Create database user (don't forget to include the correct password and include this same information to settings_local.py, explained above:

    psql -c "CREATE USER user_nes WITH PASSWORD 'ne$';"


Create the database, using database user (again, remember to change database name and owner in the settings_local.py, if it is different from the below):

    createdb nes --owner=user_nes


Leave PostgreSQL shell and go back to terminal:

    exit

Activate virtualenv:

    cd /var/www/nes-system/
    
    source bin/activate

Change path to:
 
    cd /var/www/nes-system/nes/patientregistrationsystem/qdc

##### Create tables:

    python manage.py migrate


> Next step will ask for username and password. You have to pay attention to this information, because you will use it as the first user of NES. It will be asked the e-mail and password. 

##### Create superuser:

    python manage.py createsuperuser


#### Loading permissions initial data

    chmod +x add_initial_data.py

    python manage.py shell < add_initial_data.py

Look at [[Script for Creating Initial Data]] to see more details.


#### Loading NES initial data

    python manage.py loaddata load_initial_data.json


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

#### Translating ICD data to English

After the instructions above, you have ICD data in portuguese. To translate it to English, you have to download a zip file from the World Health Organization (WHO) website (http://www.who.int/classifications/icd/en/), that requires a registration, and run the following command:

    cd /var/www/nes-system/nes/patientregistrationsystem/qdc

    python manage.py import_icd --en <file_path>/icdClaML2016ens.xml


#### Managing static directory

    cd /var/www/nes-system/nes/patientregistrationsystem/qdc

    mkdir static

    sudo chown -R root static

    sudo nano qdc/settings_local.py


Edit the following line from file:

    STATIC_ROOT = '/var/www/nes-system/nes/patientregistrationsystem/qdc/static'


From the project directory, run the following command to collect the static files:

    python manage.py collectstatic


#### Finishing NES installation

For the changes to take effects, restart Apache running the command:

    sudo service apache2 restart

Verify NES is working:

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


#### Configuring hosts files

If you want to configure your server to find NES application, you could configure hosts file as follow:

    sudo nano /etc/hosts

Add a line to map the server to the NES application configured in Apache:

    <IP_server_or_server_name> nes.app

And reload Apache:

    sudo service apache2 reload


### Next steps 
1. [[Administration Interface]]
1. [[LimeSurvey Installation| LimeSurvey]]
1. [[Guidelines to Integrate NES and LimeSurvey]]