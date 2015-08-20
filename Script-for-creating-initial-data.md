After installing NES, all you have in the database is a single user. However, there are some data that all NES databases should have, such as certain group of users, options related to fields that describe a participant, and stimulus types. To facilitate the process of writing these data into the database, the development team has created a script. This page is divided into 2 sections:

* [[Initial data created by the script | Script-for-creating-initial-data#initial-data-created-by-the-script]]
* [[Running the script | Script-for-creating-initial-data#running-the-script]]

#### Initial data created by the script
The first data created by the script are the groups of users, each having specific [[permissions]]. 6 groups are created:

**Administrator**
* _Add user_
* _Change user_
* _Delete user_

**Attendant**
* _Add participant_
* _Change participant_
* _View participant_
* _Delete participant_

**Physiotherapist**
* Same permissions from an attendant
* _View medical record data_
* _View lists of questionnaires_
* _Add questionnaires_
* _Change questionnaires_
* _Delete questionnaires_
* _Add entrance questionnaire response_
* _Change entrance questionnaire response_
* _View entrance questionnaire response_
* _Delete entrance questionnaire response_

**Doctor**
* Same permissions from a physiotherapist
* _Add medical record data_

**Junior researcher**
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

**Senior researcher**
* Same permissions from a junior researcher
* _Change research project belonging to others_

Then, the script creates options related to fields that describe a participant. This is done for 9 set of options:

**Alcohol frequency**
* Todos os dias
* Todos os finais de semana
* Esporadicamente

**Alcohol period**
* Mais de 10 anos
* 5-10 anos
* 1-5 anos
* Menos de 1 ano

**Amount cigarettes**
* Mais de 3 maços
* 1-2 maços
* Menos de 1 maço

**Flesh tone**
* Amarelo
* Branco
* Indígena
* Pardo
* Preto

**Gender**
* Masculino
* Feminino

**Marital status**
* Não informado
* Viúvo
* Separado/Divorciado
* Casado/Convive junto
* Solteiro

**Payment**
* Particular
* Convênio
* SUS

**Religion**
* Budismo
* Candomblé
* Católica
* Espírita
* Evangélica
* Igreja de Jesus Cristo dos Santos dos Últimos Dias
* Judaismo
* Protestante
* Religiões Orientais
* Sem religião
* Testemunha de Jeová
* Umbanda

**Schooling**
* Superior completo
* Médio completo
* Fundamental completo
* 5º Ano Fundamental
* Analfabeto / até 4º Ano Fundamental

Finally, the script create **stimulus types**:
* Auditory
* Gustative
* Interoceptive
* Olfactory
* Somatosensory
* Visual

#### Running the script
To run the script, you have to run the following commands.

Enter the folder where the script is located:

    cd [folder where NES is installed]/patientregistrationsystem/qdc

Give execution permission to the script

    chmod +x add_initial_data.py

Execute the script:

    ./add_initial_data.py