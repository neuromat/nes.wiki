Some of the data stored in the database is not frequently changed and is not intended to be accessed by all the users. For theses cases, the administrator should use the administration interface. This page is divided into 3 sections:

* [[Home screen | Administration-Interface#home-screen]]
* [[Users | Administration-Interface#users]]
* [[Read-Only Data | Administration-Interface#read-only-data]]
* [[Historical Records | Administration-Interface#historical-record]]

#### Home screen

To enter the administration interface, you should type "/admin" after the base URL of NES. A login screen will be shows. Only users that has the flag _Staff member_ are able to log in (See [[Users | Administration-Interface#users]]).

![Screenshot of the login screen of the administrative interface](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/administrative_interface_login.png)

After login, the home screen will show a list of selected tables, which includes tables that store [[data that are read-only | Administration-Interface#read-only-data]] for most of the users, and [[tables whose changes are tracked | Administration-Interface#historical-record]] and stored in auxiliary tables.

![Screenshot of the home screen of the administrative interface, listing tables grouped by modules of NES](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/administrative_interface_home.png)

#### Users
Although it possible to edit most of users' data using the regular NES interface, some data can only be changed  through the administration interface:
* **Active** flag: Indicates whether the user has access to NES.
* **Staff member** flag: Indicates whether the user has access to the administration interface.
* **Superuser** flag: Indicates whether the user has access to all functionalities of the system.
* **User's permissions**: A list of permissions that the user has no matter the groups s/he is in.

#### Read-Only Data
As 

Administrator

Add user
Change user
Delete user
Attendant

Add participant
Change participant
View participant
Delete participant
Physiotherapist

Same permissions from an attendant
View medical record data
View lists of questionnaires
Add questionnaires
Change questionnaires
Delete questionnaires
Add entrance questionnaire response
Change entrance questionnaire response
View entrance questionnaire response
Delete entrance questionnaire response
Doctor

Same permissions from a physiotherapist
Add medical record data
Junior researcher

Same permissions from a physiotherapist
Add research project
Change research project
View research project
Delete research project
Add experiment
Change experiment
Delete experiment
Add experiment questionnaire response
Change experiment questionnaire response
View experiment questionnaire response
Delete experiment questionnaire response
Add participant to a group
Change subject of a group
Delete participant from a group
Senior researcher

Same permissions from a junior researcher
Change research project belonging to others
Then, the script creates options related to fields that describe a participant. This is done for 9 set of options:

Alcohol frequency

Todos os dias
Todos os finais de semana
Esporadicamente
Alcohol period

Mais de 10 anos
5-10 anos
1-5 anos
Menos de 1 ano
Amount cigarettes

Mais de 3 maços
1-2 maços
Menos de 1 maço
Flesh tone

Amarelo
Branco
Indígena
Pardo
Preto
Gender

Masculino
Feminino
Marital status

Não informado
Viúvo
Separado/Divorciado
Casado/Convive junto
Solteiro
Payment

Particular
Convênio
SUS
Religion

Budismo
Candomblé
Católica
Espírita
Evangélica
Igreja de Jesus Cristo dos Santos dos Últimos Dias
Judaismo
Protestante
Religiões Orientais
Sem religião
Testemunha de Jeová
Umbanda
Schooling

Superior completo
Médio completo
Fundamental completo
5º Ano Fundamental
Analfabeto / até 4º Ano Fundamental
Finally, the script create stimulus types:

Auditory
Gustative
Interoceptive
Olfactory
Somatosensory
Visual
Running

#### Historical Records