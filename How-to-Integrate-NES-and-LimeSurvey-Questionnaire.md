A questionnaire created in LimeSurvey can only be used on the NES system if it has certain properties, defined at the creation and activation times of the questionnaire. These properties are:

* The questionnaire must have [[token-based response persitence | How-to-Integrate-NES-and-LimeSurvey-Questionnaire#persistence-answers-based-on-access-codes]]
* The questionnaire must have a [[group of hidden questions called NESIdentification | How-to-Integrate-NES-and-LimeSurvey-Questionnaire#group-of-hidden-questions-called-nesidentification]]
* The questionnaire must use [[token-based access control | How-to-Integrate-NES-and-LimeSurvey-Questionnaire#access-codes-to-control-the-fill-permissions]]

To assign these three properties to a questionnaire, follow the instructions presented in the following sections.

#### Token-based response persistence

![LimeSurvey Edit text elements](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_edit.png)

* Open the questionnaire for editing in LimeSurvey (`Survey Properties|Edit text elements`)

![LimeSurvey General Settings](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_general_settings.png)

* Enter `General Settings` menu, and then `Tokens` tab 

![LimeSurvey Enable Token](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_enable_token.png)

* Choose `Yes` to option `Enable token-based response persistence?`
* Click the `Save` button at the bottom of page


#### Group of Hidden Questions Called `NESIdentification`

This group must contain three questions with the codes and types defined in the following: 
* Participant Identification number → question code: `subjectid`; question type: `numerical input`
* Responsible Identification number → question code: `responsibleid`; question type: `numerical input`
* Acquisition date → question code: `acquisitiondate`; question type: `date/time`

You can easily include this group of questions in a questionnaire through the functionality of *Group Import* available in LimeSurvey. To import the `NESIdentification` group to a questionnaire, follow these steps:

* Download the file [[NESIdentification.lsg|https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/NESIdentification.lsg]]

* Open the questionnaire for editing in LimeSurvey (`Survey Properties|Edit text elements`)

![LimeSurvey Add new group](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_add_new_group.png)

* Enter `Add new group to survey` menu and then `Import question group` tab

![LimeSurvey Import question group](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_import_question_group.png)

* At the `Select question group file (*.lsg):` field, select `NESIdentification.lsg` file downloaded before
* Click the `Import question group` button at the bottom of the page

#### Token-based access control

:eyeglasses: For a questionnaire that has been activated:
* Open the questionnaire for editing in LimeSurvey (`Survey Properties|General Settings`)

![LimeSurvey Token management](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_token_management.png)

* Enter the “Token management” menu and then click the `Initialise tokens` button

![LimeSurvey Initialise tokens](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_initialise_tokens.png)

* On the next screen, click the `Continue` button

![LimeSurvey continue](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_continue.png)


***


:eyeglasses: For a questionnaire that has not been activated yet, the use of tokens to control the access to the questionnaire can be enabled when the questionnaire is activated:

![LimeSurvey Activate Survey](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_activate_survey.png)

* After the questionnaire is ready for use, enter the `Activate this Survey` menu and then click the `Save / Activate survey` button

![LimeSurvey Save Active Survey](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_save_activate_survey.png)

* On the next screen, click the `Switch to closed-access mode` button

![LimeSurvey Switch to closed-access mode](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_switch_closed_access_mode.png)

* On the next screen, click the `Initialise tokens` button

![LimeSurvey Initialise tokens](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_initialise_tokens.png)

* On the next screen, click the `Continue` button

![LimeSurvey continue](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_continue.png)