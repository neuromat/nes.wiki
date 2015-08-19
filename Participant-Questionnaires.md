Questionnaires is the tab where you can verify questionnaire answers (fills) from one specific participant.

In this page you will see:
* [[Participant Questionnaires Tab|Participant-Questionnaires#participant-questionnaires-tab]]
  * [[Input Evaluation Questionnaires List|Participant-Questionnaires#input-evaluation-questionnaires-list]]
     * [[Viewing a Questionnaire|Participant-Questionnaires#viewing-a-questionnaire]]
     * [[Deleting a Questionnaire|Participant-Questionnaires#deleting-a-questionnaire]]
     * [[Answering a Questionnaire|Participant-Questionnaires#answering-a-questionnaire]]
     * [[Including a New Fill|Participant-Questionnaires#including-a-new-fill]]
     * [[Editing a Questionnaire|Participant-Questionnaires#editing-a-questionnaire]]
     * [[Finishing a Questionnaire|Participant-Questionnaires#Finishing-a-questionnaire]]
  * [[Questionnaires of Experiments List|Participant-Questionnaires#questionnaires-of-experiments-list]]
     * [[Viewing a Questionnaire of Experiment|Participant-Questionnaires#viewing-a-questionnaire-of-experiment]]
     * [[Deleting a Questionnaire of Experiment|Participant-Questionnaires#deleting-a-questionnaire-of-experiment]]

####Participant Questionnaires Tab

You can view the [[Participants]] to understand how to navigate the page.

It is possible to view, update, and create new information.

You may also delete the participant if you have  the right [[permission|Permissions]]. The *Delete* button will show up in this case (in red, at the bottom of the page), but won't appear if you are at the [[edition mode|Participants#creating-and-editing-participant]].

![Questionnaires list](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_data.png)

Participant Questionnaires tab is divided into 2 sections:

* [[Input Evaluation Questionnaires List|Participant-Questionnaires#input-evaluation-questionnaires -list]]
* [[Questionnaires of Experiments List|Participant-Questionnaires#questionnaires-of-experiments-list]]

These are questionnaires types discussed in the [[Questionnaires]] page.

#### Input Evaluation Questionnaires List

This section shows a list of all input evaluation questionnaires that must be answered by the participant. 

![Questionnaires Input Evaluation list](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_input_evaluation.png)

In this list you see 3 different fields per line:

* Questionnaire - the name of the questionnaire
* Fills - date that a questionnaire started to be filled
* message - this is an indicator that informs if the participant filled the questionnaire. If the message is yellow, questionnaire is incomplete and must be filled, but if it is green, the questionnaire is completely filled. 

As an example, in the picture above, you see 2 questionnaires: 

* the first has 3 fills, 2 of them completely filled and the third is incomplete
* the second questionnaire has not been filled before, so there is no information of fills, but the message that informs a lack of fill (in yellow).  

#### Viewing a Questionnaire

If the questionnaire is completely filled (green message), a link on the Fills field is enabled and you can view the result of your answers to this questionnaire. You can also delete the questionnaire (*Delete* red button).

![Questionnaires Input Evaluation view](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_input_evaluation_view.png)

#### Deleting a Questionnaire

If you have the right [[permissions]], you can delete the questionnaire:

![Questionnaires Input Evaluation delete questionnaire](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_input_evaluation_survey_del.png)


Click either *Delete* button to confirm deletion of the questionnaire or *Cancel* button if you don't want to delete it.

#### Answering a Questionnaire

When you enter the [[edition mode|Participants#creating-and-editing-participant]], different actions can be taken, according to the fill status:

* complete - if status is complete fill (green message), you can view the questionnaire (see [[Viewing a Questionnaire|Participant-Questionnaires#viewing-a-questionnaire]]). In this case, you won't be able to change the questionnaire fill.

* incomplete - if status is incomplete fill (yellow message), you can click Fill field link and access the questionnaire once more (see [[Editing a Questionnaire|Participant-Questionnaires#editing-a-questionnaire]]).

* start a new fill - you can see [[Including a New Fill|Participant-Questionnaires#including-a-new-fill]], for more information.

You can include as many fills as you want to.

#### Including a New Fill

A *New fill* button is made available (for users with the right [[permissions]]).

![Questionnaires Input Evaluation list](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_input_evaluation_edit.png)

If you click *New fill* button, the following information is shown:

![Questionnaires Input Evaluation fill](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_input_evaluation_new_fill.png)

* Questionnaire name
* Participant name
* User responsible 

Information above is read-only: user cannot change, but
* Date of questionnaire fill

can be changed by the user. By default, date is filled with current date.

if you click *New fill* button on this screen, you will be redirected to a [[LimeSurvey]] questionnaire, that can be answered by the participant (see [[Answering a LimeSurvey Questionnaire]], for details).

When finished with LimeSurvey questionnaire inclusion, you can go to [[Finishing a Questionnaire|Participant-Questionnaires#finishing-a-questionnaire]].

#### Editing a Questionnaire

If some time later you want to go back to call LimeSurvey and continue filling the questionnaire you can click *Continue fill* button. You will be redirected to a [[LimeSurvey]] questionnaire, that can be answered by the participant (see [[Answering a LimeSurvey Questionnaire]], for details).

![Questionnaires Input Evaluation continue filling](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_input_evaluation_continue_filling.png)

When finished with LimeSurvey questionnaire update, you can go to [[Finishing a Questionnaire|Participant-Questionnaires#finishing-a-questionnaire]].

#### Finishing a Questionnaire

![Questionnaires Input Evaluation questionnaire end](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_input_evaluation_questionnaire_end.png)

Once you changed or included a new fill and closed the LimeSurvey tab, you can click *Back* button in order to see the Input Evaluation Questionnaires List updated.

![Questionnaires Input Evaluation questionnaire edit](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_input_evaluation_questionnaire_list_edit.png)

You can now click *Save* button to leave the [[edition mode|Participants#creating-and-editing-participant]].

***

#### Questionnaires of Experiments List

![Questionnaires of Experiments list](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_of_experiments.png)

This list is a bit different from Evaluation Input list, because it shows specific information about questionnaires that are used with experiments.

The questionnaire of experiments section lists the following fields (sorted by date):
* Study
* Experiment
* Group
* Questionnaire
* Date
* status

You can see details about the information above at ____

The [[edition mode|Participants#creating-and-editing-participant]] doesn't work here: you can only see information. If you want to change the questionnaire of experiment, see ____

When the questionnaire is completely filled, a link at the Date field is enabled and you can see the questionnaire fill details.

#### Viewing a Questionnaire of Experiment

Click Date field link to see questionnaire details:

![Questionnaires of Experiments list](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_of_experiments_view.png)

This image show 2 different sections: 

* Questionnaire information - questionnaire name, participant who answered the questionnaire, responsible for it, and date that questionnaire was filled.

* Questionnaire details - this changes from one questionnaire to another. It shows answers to the specific questionnaire.

#### Deleting a Questionnaire of Experiment

You can delete a questionnaire of experiment if you have the right [[permissions]]. Click *Delete* button and a confirmation message will show up:

![Questionnaires of Experiments list](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_of_experiments_questionnaire_del.png)

Click either *Delete* button to confirm deletion of the questionnaire or *Cancel* button if you don't want to delete it.

