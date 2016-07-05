After installing NES, all you have in the database is a single user. However, there are some data that all NES databases should have, such as certain groups of users, options related to fields that describe  participants, and stimulus types. To facilitate the process of writing these data into the database, the development team has created a script. Current version of NES offers only a script that creates these data in Portuguese. An English version of the script will be available in the next version of NES. 

This page is divided into 2 sections:

* [[Initial Data Created by the Script | Script-for-creating-initial-data#initial-data-created-by-the-script]]
* [[Running the Script | Script-for-creating-initial-data#running-the-script]]

#### Initial Data Created by the Script
The first data created by the script are the groups of users, each having specific [[permissions]]. 
Six groups are created (translations of the group names are shown in parentheses):

**Administrador** (Administrator):
* _Add user_
* _Change user_
* _Delete user_

**Atendente** (Attendant):
* _Add participant_
* _Change participant_
* _View participant_
* _Delete participant_

**Fisioterapeuta** (Physiotherapist):
* Same permissions from an attendant
* _View clinical record data_
* _View lists of questionnaires_
* _Add questionnaires_
* _Change questionnaires_
* _Delete questionnaires_
* _Add entrance questionnaire response_
* _Change entrance questionnaire response_
* _View entrance questionnaire response_
* _Delete entrance questionnaire response_

**Médico** (Doctor):
* Same permissions from a physiotherapist
* _Add clinical record data_

**Pesquisador júnior** (Junior researcher):
* Same permissions from a physiotherapist
* _Add research project_
* _Change research project_
* _View research project_
* _Delete research project_
* _Add experiment_
* _Change experiment_
* _Delete experiment_
* _Add experiment questionnaire response_
* _Change experiment questionnaire response_
* _View experiment questionnaire response_
* _Delete experiment questionnaire response_
* _Add participant to a group_
* _Change subject of a group_
* _Delete participant from a group_

**Pesquisador sênior** (Senior researcher):
* Same permissions from a junior researcher
* _Change research project belonging to others_
* _Export participant_
* _Export medical record_
* _Export entrance questionnaire response_
* _View sensitive participant data_
* _Register equipment_

Then, the script creates options related to fields that describe a participant. This is done for 9 sets of options (translations of the options are shown between parenthesis):

**Alcohol consumption frequency**:
* Todos os dias (Every day)
* Todos os finais de semana (Every weekend)
* Esporadicamente (Sporadically)

**Alcohol consumption period**
* Mais de 10 anos (More than 10 years)
* 5-10 anos (5-10 years)
* 1-5 anos (1-5 years)
* Menos de 1 ano (Less than 1 year)

**Amount of cigarettes**
* Mais de 3 maços (More than 3 packs)
* 1-2 maços (1-2 packs)
* Menos de 1 maço (Less than 1 pack)

**Skin color**
* Amarelo (Yellow)
* Branco (White)
* Indígena (Indigenous)
* Pardo (Brown)
* Preto (Black)

**Gender**
* Masculino (Male)
* Feminino (Female)

**Marital status**
* Não informado (Not informed)
* Viúvo (Widower)
* Separado/Divorciado (Separated/Divorced)
* Casado/Convive junto (Married/Live together)
* Solteiro (Single)

**Payment**
* Particular (Private)
* Convênio (Health insurance)
* SUS (Brazilian public health care system)

**Religion**
* Budismo (Buddhism)
* Candomblé (Candomblé)
* Católica (Catholic)
* Espírita (Spiritist)
* Evangélica (Evangelical)
* Igreja de Jesus Cristo dos Santos dos Últimos Dias (The Church of Jesus Christ of Latter-day Saints)
* Judaismo (Judaism)
* Protestante (Protestant)
* Religiões Orientais (Oriental religions)
* Sem religião (No religion)
* Testemunha de Jeová (Jehovah's Witness)
* Umbanda (Umbanda)

**Education**
* Superior completo (Graduated)
* Médio completo (Finished high school)
* Fundamental completo (Finished secondary school)
* 5º Ano Fundamental (Finished primary school)
* Analfabeto / até 4º Ano Fundamental (Illiterate / Did not finished primary school)

Finally, the script create **stimulus types**:
* Auditivo (Auditory)
* Gustativo (Gustative)
* Interoceptivo (Interoceptive)
* Olfativo (Olfactory)
* Somatosensorial (Somatosensory)
* Visual (Visual)

#### Running the Script
To run the script, you have to run the following commands.

1. Enter the folder where the script is located:

    `cd [folder where NES is installed]/patientregistrationsystem/qdc`

1. Give execution permission to the script:

    `chmod +x add_initial_data.py`

1. Execute the script:

    `python manage.py shell < add_initial_data.py`

### Next step
   [[Administration Interface]]