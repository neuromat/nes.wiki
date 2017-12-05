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

    > apt-get install apache2 libapache2-mod-wsgi-py3 postgresql build-dep python-psycopg2 libpq-dev python-dev

2. Create user and database (you will set this user/password/database at the settings_local.py file)

    > su - postgres

    > createuser nes --pwprompt --encrypted

    > createdb nes --owner=nes

    > exit

3. Create tables:

    > cd /var/www/nes-system/nes/patientregistrationsystem/qdc

    > python manage.py migrate

4. Create superuser:

    > python manage.py createsuperuser

5. Modify the wsgi.py file

    > nano qdc/wsgi.py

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

6. Create a virtual host

    > nano /etc/apache2/sites-available/nes.conf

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

##### IMPORTANT: 
* note the attribute 'application-group=%{GLOBAL}', which is usually not required. It is important to configure it because of the mne library, as explained [here](https://serverfault.com/questions/514242/non-responsive-apache-mod-wsgi-after-installing-scipy/697251#697251?newreg=0819baeba10e4e92a0f459d4042ea98d)
* note the lines with the WSGIProcessGroup and WSGIDaemonProcess directives. They are important to configure the locale used by external libraries, as pydot. Without these directives, special characteres used by, for example, pydot, can not be accepted and an exception could be thrown. The tips were get [here](http://blog.dscpl.com.au/2014/09/setting-lang-and-lcall-when-using.html) and [here](http://modwsgi.readthedocs.io/en/develop/configuration-directives/WSGIDaemonProcess.html) the wsgi_mod configurations are explained. To configure the WSGIDaemonProcess directive properly, check the encode running the command "echo $LANG" in the terminal. Sometimes the server uses the "pt_BR.UTF-8", e.g.

7. Enable the virtual host:

    > cd /etc/apache2/sites-available

    > a2ensite nes

    > systemctl reload apache2


8. Edit local settings file to configure the database

    > cd /var/www/nes-system/nes/patientregistrationsystem/qdc

    > nano qdo/settings_local.py

* `DATABASES` settings: 

 | Fields    | Description                  | Example               |
 | --------- | ---------------------------- | --------------------- |
 | NAME      | Database name                | nes                   |
 | USER      | Database user name           | nes                   |
 | PASSWORD  | Password database user name  | your_password         |
 | HOST      | Database host name or IP     | localhost             |


9. Loading initial data

    > chmod +x add_initial_data.py

    > python manage.py shell < add_initial_data.py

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