
In order to load ICD (International Code Diseases) data, you will have to pay attention to different languages. In this version, only Portuguese and English versions can be installed. You have to install both of them.


#### Before loading ICD data

Before loading ICD, you have to guarantee that all migrations have been applied. First of all, 

Activate virtualenv:

    cd /var/www/nes-system/
    
    source bin/activate

Change path to:
 
    cd /var/www/nes-system/nes/patientregistrationsystem/qdc

Update migrations:

    python manage.py migrate


Deactivate virtualenv:

    deactivate

#### Loading ICD data in Portuguese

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

##### Update for translation

Activate virtualenv:

    cd /var/www/nes-system/
    
    source bin/activate

Change path to:
 
    cd /var/www/nes-system/nes/patientregistrationsystem/qdc

Update translation data:

    python manage.py update_translation_fields


Deactivate virtualenv:

    deactivate
    

#### Loading ICD data in English

1. You will have to download zip file from WHO (World Health Organization), but before of it, you have to go to "[Classifications Download  Area](http://apps.who.int/classifications/apps/icd/ClassificationDownloadNR/login.aspx?ReturnUrl=%2fclassifications%2fapps%2ficd%2fClassificationDownload%2fdefault.aspx)" and register.

1. Download the "ICD-10 2016 version" file and unzip it (icdClaML2016ens.xml).
1. Update version in English:


##### Update for translation

Activate virtualenv:

    cd /var/www/nes-system/
    
    source bin/activate

Change path to:
 
    cd /var/www/nes-system/nes/patientregistrationsystem/qdc

Update translation data:

    python manage.py shell
     > from initial_ICD import import_classification_of_diseases
     > import_classification_of_diseases("< directory_from_file >/icdClaML2016ens/icdClaML2016ens.xml")


Deactivate virtualenv:

    deactivate
 


     

