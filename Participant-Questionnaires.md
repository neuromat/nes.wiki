Questionnaires is the tab where you can view or add participant's answers to questionnaires (fills).

In this page you will see:
* [[Participant Questionnaires Tab | Participant-Questionnaires#participant-questionnaires-tab]]
  * [[List of Entrance Evaluations | Participant-Questionnaires#list-of-entrance-evaluations]]
     * [[Viewing a Questionnaire | Participant-Questionnaires#viewing-a-questionnaire]]
     * [[Deleting a Questionnaire | Participant-Questionnaires#deleting-a-questionnaire]]
     * [[Answering a Questionnaire | Participant-Questionnaires#answering-a-questionnaire]]
     * [[Including a New Fill | Participant-Questionnaires#including-a-new-fill]]
     * [[Editing a Questionnaire | Participant-Questionnaires#editing-a-questionnaire]]
     * [[Finishing a Questionnaire | Participant-Questionnaires#Finishing-a-questionnaire]]
  * [[List of Experiment Questionnaires | Participant-Questionnaires#list-of-experiment-questionnaires]]
     * [[Viewing a Questionnaire of Experiment | Participant-Questionnaires#viewing-a-questionnaire-of-experiment]]
     * [[Deleting a Questionnaire of Experiment | Participant-Questionnaires#deleting-a-questionnaire-of-experiment]]

#### Participant Questionnaires Tab

You can view the [[Participants]] page to understand how to navigate between tabs.

![Screenshot of the screen that shows the questionnaire fills of a participant]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_data.png)

Participant Questionnaires tab is divided into 2 sections:

* [[List of Entrance Evaluations | Participant-Questionnaires#list-of-entrance-evaluations]]
* [[List of Experiment Questionnaires | Participant-Questionnaires#list-of-experiment-questionnaires]]

These questionnaires types are discussed in the [[Questionnaires]] page.

#### List of Entrance Evaluations

This section shows a list of all entrance evaluations, indicating the ones that the participant has already answered and the ones that the participant still must answer. 

![Screenshot of part of the screen that shows the list of entrance evaluations]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_entrance_evaluation.png)

In this list you see 3 different fields per line:
* Questionnaire - the name of the questionnaire;
* Fills - the date that the participant filled the questionnaire (default value is the date you started giving the answers);
* Message - this is an indicator that informs if the participant filled the questionnaire. The message is yellow if the questionnaire is incomplete and must be filled, and it is green if the participant completely filled the questionnaire at least once. 

As an example, in the image above, you see 2 questionnaires: 
* the first questionnaire has 3 fills, the first two fills are completed and the third is incomplete
* the second questionnaire has not been filled before, so there is no information of fills, but the message that informs a lack of fill (in yellow).  

#### Viewing a Questionnaire

If the questionnaire is completely filled (green message), the _Fills_ field becomes a link that takes you to the screen that shows the answers given by the participant.

![Entrance Evaluation view](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_entrance_evaluation_view.png)

#### Deleting a Questionnaire

While viewing a questionnaire fill, if you have the right [[permissions]], you can delete the questionnaire by clicking the red *Delete* button.

![Screenshot of the pop-up that asks confirmation to delete a questionnaire fill]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_entrance_evaluation_survey_del.png)

Click either *Delete* button to confirm deletion of the questionnaire or *Cancel* button if you don't want to delete it.

#### Answering a Questionnaire

When you enter the [[edition mode|Participants#creating-and-editing-participant]], different actions can be taken:

* If the fill status is complete (green message) - you can view the questionnaire fill (see [[Viewing a Questionnaire|Participant-Questionnaires#viewing-a-questionnaire]]). In this case, you will not be able to change the questionnaire fill.

* If the fill status is incomplete (yellow message) - you can click _Fill_ field link and access the questionnaire once more (see [[Editing a Questionnaire|Participant-Questionnaires#editing-a-questionnaire]]).

* Start a new fill - you can see [[Including a New Fill|Participant-Questionnaires#including-a-new-fill]], for more information.

#### Including a New Fill

A *New fill* button is available for users with the right [[permissions]]. You can include as many fills as you want.

![Screenshot of the screen that allows to edit an entrance evaluation fill]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_entrance_evaluation_edit.png)

Please look at the special section on [[Managing a Questionnaire Fill | Managing-a-Questionnaire-Fill#including-a-new-fill]] to see procedures on including a new questionnaire fill.

#### Editing a Questionnaire

Please look at the special section on [[Managing a Questionnaire Fill|Managing-a-Questionnaire-Fill#editing-a-questionnaire]] to see procedures on editing a questionnaire fill.

#### Finishing a Questionnaire

Please look at the special section on [[Managing a Questionnaire Fill|Managing-a-Questionnaire-Fill#Finishing-a-questionnaire]] to see procedures on finishing a questionnaire fill.

***

#### List of Experiment Questionnaires

![Screenshot of part of the screen that shows the list of experiment questionnaires]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_of_experiments.png)

This list is a bit different from the list of entrance evaluations, because it shows specific information about questionnaires that are used within experiments.

The questionnaire of experiments section lists the following fields (sorted by date):
* [[Study | Studies]]
* [[Experiment | Experiments]]
* [[Group | Group of Participants]]
* [[Questionnaire | Managing-Steps-for-Experimental-Protocol#questionnaire]]
* Date (date that a questionnaire was filled)
* message (indicator that informs if the participant filled the questionnaire, as explained [[here | Participant-Questionnaires#list-of-entrance-evaluations]])

Even if you are in the [[edition mode | Participants#creating-and-editing-participant]] you can only see information here. If you want to add/continue/remove an experiment questionnaire fill, see [[Questionnaires of the Experimental Protocol | Group-of-Participants#questionnaires-of-the-experimental-protocol]].

#### Viewing a Questionnaire of Experiment

When the questionnaire is completely filled, a link at the _Date_ field is enabled and you can see the details of the questionnaire fill.

![Screenshot of the screen that shows a questionnaire fill of an experiment questionnaire]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_of_experiments_view.png)

This image show 2 different sections: 

* Questionnaire information - questionnaire name, participant who answered the questionnaire, responsible for it, and date that questionnaire was filled.

* Questionnaire details - this changes from one questionnaire to another. It shows answers to the specific questionnaire.

#### Deleting a Questionnaire of Experiment

You can delete a questionnaire of experiment if you have the right [[permissions]]. Click *Delete* button and a confirmation message will show up:

![Screenshot of the pop-up asking a confirmation for deleting a fill of an experiment questionnaire]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_questionnaires_of_experiments_questionnaire_del.png)

Click either *Delete* button to confirm deletion of the questionnaire or *Cancel* button if you do not want to delete it.