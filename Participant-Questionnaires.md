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

These are questionnaires types discussed in [[Questionnaires]].



#### Input Evaluation Questionnaires List

This section shows a list of all input evaluation questionnaires that must be answered by the participant. 

![Questionnaires Input Evaluation list](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_input_evaluation.png)

In this list you see 3 different information:

* the name of the questionnaire
* fill - how many questionnaires of that type must be filled and how many of them were effectively answered
* message - this is an indicator that informs if the participant filled the questionnaire. If the message is yellow, it must be filled, but if it is green, the questionnaire is completely filled. 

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

if you click *New fill* button on this screen, you will be redirected to a [[LimeSurvey]] questionnaire, that can be answered by the participant.


#### Editing a Questionnaire at LimeSurvey

This is an example of a LimeSurvey questionnaire:

![LimeSurvey Questionnaire](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_limesurvey_questionnaire.png)

Click *Exit and clear survey* button if you want to exit LimeSurvey and every answer will be deleted. Important to say that this is not going to delete the fill in NES, it will take effect only in LimeSurvey.

If you click *Next* button, you will start answering the questionnaire at LimeSurvey.

According to each different type of questionnaire, you may click the desired answer and one of this actions may be taken:

* Resume later - you can stop answering and go back to the questionnaire later. If you click here, NES indicates that your questionnaire is not filled.
* Before, Next - go to before or next page and continue answering
* Submit - when you answered all questions you can send your answers and finish the questionnaire. This indicates that your questionnaire is complete at NES.
* Exit and clear survey - it has been already explained above 

![LimeSurvey Questionnaire answer](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_limesurvey_answer.png) 

You have to pay attention to obligatory questions (indicated with a red '*'), because you won't continue answering the questionnaire unless all of these were filled.

![LimeSurvey Questionnaire error](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_limesurvey_answer_error.png) 


When the process is finished, a message showing this is presented:
![LimeSurvey Questionnaire end](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_limesurvey_answer_end.png) 


#### Answering Questionnaires Again Later

If some time later you want to go back to call LimeSurvey and continue filling the questionnaire you can click *Continue fill* button.

![Questionnaires Input Evaluation continue filling](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_input_evaluation_continue_filling.png)

#### Questionnaires of Experiments

![Questionnaires of Experiments list](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_of_experiments.png)