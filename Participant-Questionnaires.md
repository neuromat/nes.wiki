Questionnaires is the tab where you can verify questionnaire information from one specific participant.

In this page you will see:
* [[Participant Questionnaires Tab|Participant-Questionnaires#participant-questionnaires-tab]]
* [[Input Evaluation|Participant-Questionnaires#input-evaluation]]
* [[Answering a Questionnaire|Participant-Questionnaires#answering-a-questionnaire]]
* [[Editing a Questionnaire at LimeSurvey|Participant-Questionnaires#editing-a-questionnaire-at-limesurvey]]
* [[Answering Questionnaires Again Later|Participant-Questionnaires#answering-questionnaires-again-later]]
* [[Questionnaires of Experiments|Participant-Questionnaires#questionnaires-of-experiments]]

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

In this list you see 3 different information per line:

* the name of the questionnaire
* fills - date that a questionnaire started to be filled
* message - this is an indicator that informs if the participant filled the questionnaire. If the message is yellow, questionnaire is incomplete and must be filled, but if it is green, the questionnaire is completely filled. 

In the picture above, you see 2 questionnaires: 

* the first has 3 fills, 2 of them completely filled and the third is incomplete
* the second questionnaire has not been filled before, so there is no information of fills, but the message inform a lack of fill (in yellow).  

#### Viewing a Questionnaire

If the questionnaire is completely filled (green message), a link on the fills field is enabled and you can view the result of your answers to this questionnaire.

![Questionnaires Input Evaluation view](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_input_evaluation_view.png)

#### Answering a Questionnaire

When you enter the [[edition mode|Participants#creating-and-editing-participant]], a *New fill* button is made available (for users with the right [[permissions]]).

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


#### Answering Questionnaires Again Later

If some time later you want to go back to call LimeSurvey and continue filling the questionnaire you can click *Continue fill* button.

![Questionnaires Input Evaluation continue filling](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_input_evaluation_continue_filling.png)

#### Questionnaires of Experiments

![Questionnaires of Experiments list](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_of_experiments.png)