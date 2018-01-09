Questionnaires are a very flexible way to collect data from a participant. In NES, a questionnaire may be part of an experiment or may be completely independent of an experiment. Experiment questionnaires are configured as a step in the experimental protocol of a [[group | Group-of-Participants]]. Questionnaires that are independent of an experiment are called Entrance Evaluation and are useful to collect data that are not foreseen in the [[participant's section | Participants]]. The same questionnaire can have both functions.

In this section, you will find the following information:
* [[Questionnaires List | Questionnaires#questionnaires-list]]
* [[Inserting a New Questionnaire | Questionnaires#inserting-a-new-questionnaire]]
* [[Viewing a Questionnaire | Questionnaires#viewing-a-questionnaire]]
    * [[Questionnaire title and type | Questionnaires#questionnaire-title-and-type]]
    * [[Answered as Entrance Evaluation | Questionnaires#answered-as-entrance-evaluation]]
    * [[Use in Experiments | Questionnaires#use-in-experiments]] 
* [[Deleting a Questionnaire | Questionnaires#deleting-a-questionnaire]]
* [[Setting sensitive questions | Questionnaires#setting-sensitive-questions]]

#### Questionnaires List

In order to access all questionnaires registered at NES, click *Questionnaires* menu item and the *Questionnaire List* will show up. 

![Screenshot showing the list of all questionnaires registered at NES](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/questionnaire_list.png)

This screen allows you to:
* [[Insert a New Questionnaire|Questionnaires#inserting-a-new-questionnaire]]
* [[View a Questionnaire|Questionnaires#viewing-a-questionnaire]]

#### Inserting a New Questionnaire

Click the *Insert new questionnaire* button to include a new questionnaire.

![Screenshot of the screen that allows you to register a new questionnaire ate NES](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/questionnaire_insert.png)

From the questionnaire list, you select the questionnaire you want to register. Questionnaires in this list were previously created in LimeSurvey (see [[LimeSurvey]] to learn how to create a new questionnaire).

If this questionnaire is an Entrance Evaluation, you have to click the *Entrance Evaluation* checkbox (:ballot_box_with_check:).

Click either *Save* button to include the questionnaire, or *Cancel* to go back to previous page without saving.

#### Viewing a Questionnaire

To see more information about a specific questionnaire, click the questionnaire link.

![Screenshot of the screen that shows information about a questionnaire](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/questionnaire_view_experiment.png)

You are seeing 3 sections:
* [[Questionnaire title and type | Questionnaires#questionnaire-title-and-type]]
* [[Answered as Entrance Evaluation | Questionnaires#answered-as-entrance-evaluation]]
* [[Use in Experiments | Questionnaires#Use in Experiments]] 

#### Questionnaire Title and Type

![Screenshot of the part of the screen that shows the title and type of a questionnaire](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/questionnaire_view_information.png)

If you click the *Edit* button, you can change the questionnaire type. Mark the checkbox to indicate that this questionnaire should be answered by all participants registered at NES. Unmark the checkbox if this questionnaire can only be answered from inside an experiment. Questionnaires that are entrance evaluations can also be used inside an experiment.

![Screenshot of the screen that allows to change the type of a questionnaire](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/questionnaire_edit_information.png)


#### Answered as Entrance Evaluation
This section shows all the participants that have filled the questionnaire as an entrance evaluation. Even if the questionnaire is no longer an entrance evaluation, the fill made while it was an entrance evaluation are also listed here. If it is an entrance evaluation, you will also see all the participants who should answer this questionnaire.

![Screenshot of part of the screen that shows answers to this questionnaire as an entrance evaluation](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/questionnaire_view_entrance_evaluation.png)

You cannot start or continue a fill here. If you want to fill it, look at the [[Answering a Questionnaire | Participant-Questionnaires#answering-a-questionnaire]] section on Participant Questionnaires page.

#### Use in Experiments
This section shows in which experimental protocols this questionnaire is used.

![Screenshot of the part of the screen that shows the uses of the questionnaire in experiments](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/questionnaire_view_use_in_experiments.png)

This is only an informative section. To be able to start or continue a fill or to get more information about the fields see [[Questionnaires of the Experimental Protocol | Group-of-Participants#questionnaires-of-the-experimental-protocol]].

#### Deleting a Questionnaire

If you have the right [[permissions]], you can stop using this questionnaire in NES by clicking the _Delete_ button.

![Screenshot of the pop-up asking confirmation to delete a questionnaire](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/questionnaire_delete.png)

A confirmation pop-up will be shown. Click either the *Delete* button to confirm deletion or *Cancel* button if you do not want to delete the questionnaire.

#### Setting sensitive questions

NES allows marks the sensitive questions by each questionnaire. These questions are not publicated when this questionnaire is sending to NeuroMatDB portal. To mark these sensitive questions, first click on the questionnaire title, the next page will appear:

![Screenshot of the questionnaire details](https://github.com/neuromat/nes/blob/dev/resources/sensitive_questions.png)

Click on the button edit to list all the questions of the questionnaire selected:

![Screenshot of the questionnaire details](https://github.com/neuromat/nes/blob/dev/resources/sensitive_question_list.png)



