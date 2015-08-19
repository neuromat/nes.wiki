After installing NES, all you have in the database is a single user. However, there are some data that all NES databases should have, such as certain group of users, options related to fields that describe a participant, and stimulus types.

To facilitate the process of writing these data into the database, the development team has created a script. To run the script, you have to follow these steps:

1. To enter the folder where the script is located

    cd [folder where NES is installed]/patientregistrationsystem/qdc

1. To give execution permission to the script

    chmod +x add_initial_data.py  