For a questionnaire created in LimeSurvey can be used on the NES system, it is necessary that this questionnaire has certain properties defined at the time of creation and activation of the questionnaire. These properties are:

* Have persistence answers based on access codes
* Have a group of hidden questions called `NESIdentification`
* Use access codes to control the fill permissions

To assign these three properties to a questionnaire, follow the instructions presented in the following sections.

#### Persistence Answers based on Access Codes

* Open the questionnaire for editing in LimeSurvey (Survey Properties|`Edit text elements`)

![LimeSurvey General Settings](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_general_settings.png)

* Enter `General Settings` menu, and then `Tokens` tab 

![LimeSurvey Enable Token](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_enable_token.png)

* Choose `yes` to option `Enable token-based response persistence?`
* Click `Save` button at the bottom of page


#### Group of Hidden Questions Called `NESIdentification`

This group must contain three questions with the same codes and the following defined types: 
* Número identificador do participante do estudo → field code: `subjectid`
* Número identificador do avaliador → field code: `responsibleid`
* Fill date → field code: `acquisitiondate`

You can easily include this group of questions in a questionnaire through the functionality of *Group Import* available in LimeSurvey. To import the `NESIdentification` group to a questionnaire, follow these steps:

* Download the file `NESIdentification.lsg` available at [[https://github.com/neuromat/nes/|https://github.com/neuromat/nes/]]

* Open the questionnaire for editing in LimeSurvey (Survey Properties|`Edit text elements`)

![LimeSurvey Add new group](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_add_new_group.png)

* Enter `Add new group to survey` menu and then `Import question group` tab

![LimeSurvey Import question group](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_import_question_group.png)

* At the `Select question group file (*.lsg):` field, select `NESIdentification.lsg` file downloaded before
* Click `Import question group` button at the bottom of the page

#### Access Codes to Control the Fill Permissions

Para um questionário que foi ativado:
* Abra o questionário para edição no LimeSurvey
* Entrar no menu “Gerenciamento de códigos de acesso” e depois clicar no botão “Inicializar códigos de acesso”

Para um questionário que ainda não foi ativado, o uso de códigos de acesso para controlar as permissões de preenchimento pode ser habilitado no momento da ativação do questionário:
* Depois que o questionário estiver pronto para uso, entrar no menu `Ativar questionário` e depois clicar no botão `Salvar / Ativar pesquisa`
* Na tela seguinte, clicar no botão `Mudar para modo de acesso restrito`
* Na tela seguinte, clicar no botão `Inicializar códigos de acesso`
* Na tela seguinte, clicar no botão `Continuar`