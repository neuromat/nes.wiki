For a questionnaire created in LimeSurvey can be used on the NES system, it is necessary that this questionnaire has certain properties defined at the time of creation and activation of the questionnaire. These properties are:

* Have [[persistence answers based on access codes | Guidelines-to-Integrate-NES-and-LimeSurvey#persistence-answers-based-on-access-codes]]
* Have a [[group of hidden questions called NESIdentification | Guidelines-to-Integrate-NES-and-LimeSurvey#group-of-hidden-questions-called-nesidentification]]
* Use [[access codes to control the fill permissions | Guidelines-to-Integrate-NES-and-LimeSurvey#access-codes-to-control-the-fill-permissions]]

To assign these three properties to a questionnaire, follow the instructions presented in the following sections.

#### Persistence Answers based on Access Codes

![LimeSurvey Edit text elements](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_edit.png)

* Open the questionnaire for editing in LimeSurvey (`Survey Properties|Edit text elements`)

![LimeSurvey General Settings](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_general_settings.png)

* Enter `General Settings` menu, and then `Tokens` tab 

![LimeSurvey Enable Token](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_enable_token.png)

* Choose `Yes` to option `Enable token-based response persistence?`
* Click the `Save` button at the bottom of page


#### Group of Hidden Questions Called `NESIdentification`

This group must contain three questions with the same codes and the following defined types: 
* Participant Identification number → field code: `subjectid`
* Responsible Identification number → field code: `responsibleid`
* Acquisition date → field code: `acquisitiondate`

You can easily include this group of questions in a questionnaire through the functionality of *Group Import* available in LimeSurvey. To import the `NESIdentification` group to a questionnaire, follow these steps:

* Download the file [[NESIdentification.lsg|https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/NESIdentification.lsg]]

* Open the questionnaire for editing in LimeSurvey (`Survey Properties|Edit text elements`)

![LimeSurvey Add new group](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_add_new_group.png)

* Enter `Add new group to survey` menu and then `Import question group` tab

![LimeSurvey Import question group](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_import_question_group.png)

* At the `Select question group file (*.lsg):` field, select `NESIdentification.lsg` file downloaded before
* Click the `Import question group` button at the bottom of the page

#### Access Codes to Control the Fill Permissions

:eyeglasses: For a questionnaire that has been activated:
* Open the questionnaire for editing in LimeSurvey (`Survey Properties|Edit text elements`)

![LimeSurvey Token management](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_token_management.png)

* Enter the “Token management” menu and then click the `Initialise tokens` button

![LimeSurvey Initialise tokens](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_initialise_tokens.png)

* On the next screen, click the `Continue` button

![LimeSurvey continue](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_continue.png)


***


:eyeglasses: For a questionnaire that has not been activated, the use of access codes to control the fill permissions can be enabled at the time of questionnaire activation:

![LimeSurvey Activate Survey](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_activate_survey.png)

* After the questionnaire is ready for use, enter the `Activate this Survey` menu and then click the `Save / Activate survey` button

![LimeSurvey Save Active Survey](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_save_activate_survey.png)

* On the next screen, click the `Switch to closed-access mode` button

![LimeSurvey Switch to closed-access mode](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_switch_closed_access_mode.png)

* On the next screen, click the `Initialise tokens` button

![LimeSurvey Initialise tokens](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_initialise_tokens.png)

* On the next screen, click the `Continue` button

![LimeSurvey continue](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/limesurvey_continue.png)