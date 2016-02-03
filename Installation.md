### Tutorial to prepare the homologation/production environment

#### Prerequisites

* Operational System: Ubuntu 13.10 or higher
* Apache 2 with mod_WSGI
* PostgreSQL 9.1.13
* Python 2.7.6
* Django 1.6.6
* Psycopg2 (to integrate Django and PostgreSQL)
* Git
* Additional python packages - listed in 'requirements.txt' file available at NES source-code
* LimeSurvey 


#### Django 1.6.6 installation

Firstly, it is necessary to install PIP, the Python packages installer:

    sudo apt-get install python-pip

Now, Django can be installed:

    pip install Django==1.6.6


#### Apache 2 installation

Before installing Apache, update the operational system (make sure you are using a 'super' user or using sudo):

    apt-get update
    apt-get upgrade

Now, install Apache 2 using:

    apt-get install apache2


#### Apache 2 with MOD_WSGI installation

    apt-get install libapache2-mod-wsgi


#### Git installation 

    apt-get install git


#### PostgreSQL installation

The PostgreSQL can be installed by downloading the last version from [PostgreSQL web site](http://www.postgresql.org/) or via apt-get as follows:

    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | \ ￼sudo apt-key add -
    sudo apt-get update
    sudo add-apt-repository ppa:pitti/postgresql
    apt-get install postgresql-9.1


#### Psycopg2 installation

    sudo apt-get install libpq-dev python-dev
    sudo apt-get install python-psycopg2


#### NES source-code and additional modules

Firstly, access the directory configured in the Apache as DocumentRoot (default is /var/www).

Now, clone the NES project and checkout the current version:

    git clone -b DEV-0.2.1 https://github.com/neuromat/nes.git

After download the source-code, install the additional python packages using the requirements file:

    cd nes/patientregistrationsystem/qdc/
    pip install -r requirements.txt


#### Configuration of the MOD_WSGI as a default virtual host

Open the configuration file as follows:

    nano /etc/apache2/sites-available/nes.conf

After, insert the following content remembering that the paths provided should be changed according to the configuration used in the installation:

    <VirtualHost *:80>
           ServerName servername.test
           ServerAdmin webmaster@servername.test
           DocumentRoot /var/www/nes/patientregistrationsystem/qdc
           WSGIDaemonProcess qdc python-path=/var/www/nes/patientregistrationsystem/qdc:/var/www/nes/env/lib/python2.7/site-packages
           WSGIProcessGroup qdc
           WSGIScriptAlias / /var/www/nes/patientregistrationsystem/qdc/qdc/wsgi.py
           <Directory "/var/www/nes/patientregistrationsystem/qdc/quiz/static">
                  Order allow,deny
                  Allow from all
           </Directory>
           Alias /static/admin "/var/www/nes/patientregistrationsystem/qdc/quiz/admin"
           <Directory "/usr/lib/python2.7/dist-packages/django/contrib/admin/static/admin">
                   Order allow,deny
                   Options Indexes
                   Allow from all
                   IndexOptions FancyIndexing
           </Directory>
           <Directory "/var/www/nes/patientregistrationsystem/qdc">
                   Order allow,deny
                   Options Indexes
                   Allow from all
                   IndexOptions FancyIndexing
           </Directory>
           <Directory "/var/www/nes/patientregistrationsystem/qdc/media">
               Order allow,deny
               Options Indexes
               Allow from all
               IndexOptions FancyIndexing
           </Directory>
           Alias /static/admin /var/www/nes/patientregistrationsystem/qdc/quiz/admin
           Alias /static/ /var/www/nes/patientregistrationsystem/qdc/quiz/static/
           ErrorLog /var/www/nes/logs/error.log
           CustomLog /var/www/nes/logs/access.log combined
    </VirtualHost>


#### Local settings

Now, it is necessary to configure local settings, e.g. database configuration. For this, NES will looking for a file named `settings_local.py` in the `qdc\qdc\` folder (same directory that is located `settings.py`).

[Here](https://raw.githubusercontent.com/neuromat/nes/DEV-0.3.0/resources/settings/settings_local_template.py) you can find a template file (remembering to rename it to `settings_local.py`), where you can configure these constants:

* `DATABASES` settings: 

 | Fields    | Description                  | Example               |
 | --------- | ---------------------------- | --------------------- |
 | NAME      | Database name                | nes                   |
 | USER      | Database user name           | user_nes              |
 | PASSWORD  | Password database user name  | ne$                   |
 | HOST      | Database host name or IP     | example.server.name   |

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

You have to insert the logo-institution.png file into .../nes/quiz/nes/patientregistrationsystem/qdc/quiz/static/quiz/imgs folder of NES.

#### Creating database and database tables

After installing NES, it is necessary to create tables in database.

To create the database, enter PostgreSQL shell:

    createdb <database_name> --owner=<database_user_name>


Leave PostgreSQL shell and go to terminal:

    python manage.py syncdb

It is going to ask to create a superuser. Answer 'yes' when asked if you want to create one. Enter username or accept the suggestion, and write the password. (maybe it appears an error about creating custom_user, but this is something that won't interrupt your installation. Continue steps below.) 

    python manage.py migrate


To guarantee everything is ok, type again the command below:

    python manage.py syncdb


#### Loading ICD data

Go to Github nes/resources/load-idc-table/ directory and see the instructions to load ICD data:

load-icd-table directory: how to load icd (International classification of diseases) table to NES.

1.  Unzip CID10CSV.zip. It contains the international classification of diseases provided by Brazilian government (http://www.datasus.gov.br/cid10/V2008/cid10.htm).
1.  Copy CID-10-CATEGORIAS.CSV and CID-10-SUBCATEGORIAS.CSV to /tmp directory.
1.  Run the postgres script inside the file cid10_etl.sql in NES database.

See the command:

    psql -d <database_name> -a -f <directory_where_file_is_located>/cid10_etl.sql


If everything ran correctly, you should see the following information:

![Screenshot showing the result of running cid10_etl.sql]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/cid10_etl_sql_result.png)



Next step is [[Script for Creating Initial Data]] 


#### Finishing NES installation

Access the project directory (/var/www/`project_name`) and run the following command to collect the static files:

    python manage.py collectstatic

For the changes take effects, restart Apache running the command:

    service apache2 restart


#### References

Apache2 and MOD_WSGI:

    https://www.digitalocean.com/community/tutorials/how-to-run-django-with- mod_wsgi-and-apache-with-a-virtualenv-python-environment-on-a-debian-vps

Virtual Hosts configuration in the Apache:

    http://httpd.apache.org/docs/trunk/pt- br/vhosts/examples.html

Git:

    https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-14-

Python-PIP:

    https://pip.pypa.io/en/latest/installing.html#using-the-installer

Django installer:

    https://www.djangoproject.com/download/#.html




### Next steps 
1. [[Script for Creating Initial Data]]
1. [[Administration Interface]]