In this page you will see:

* [[Answering a Questionnaire at LimeSurvey | Answering-a-LimeSurvey-Questionnaire#answering-a-questionnaire-at-limesurvey]]
* [[Correcting Questionnaire | Answering-a-LimeSurvey-Questionnaire#correcting-questionnaire]]
* [[Answering Questions Later | Answering-a-LimeSurvey-Questionnaire#answering-questions-later]]
* [[Exiting and Clearing Questionnaires | Answering-a-LimeSurvey-Questionnaire#exiting-and-clearing-questionnaires]]
* [[Finishing Questionnaire | Answering-a-LimeSurvey-Questionnaire#finishing-questionnaire]]

NES interfaces with LimeSurvey for supporting entrance evaluations or experiment questionnaires (see [[Questionnaires]], [[Participant Questionnaires]], and [[Questionnaires of the Experimental Protocol | Group-of-Participants#questionnaires-of-the-experimental-protocol]] for more information).

#### Answering a Questionnaire at LimeSurvey

This is an example of a LimeSurvey questionnaire:

![Screenshot of the first page of a LimeSurvey questionnaire]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_limesurvey_questionnaire.png)

At the beginning, LimeSurvey presents the amount of questions presented in the questionnaire.

If you click *Next* button, you will start answering the questionnaire at LimeSurvey.

![Screenshot of a page with questions of a LimeSurvey questionnaire]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_limesurvey_answer.png) 

According to each different type of questionnaire, you inform the desired answer(s) and click one of the buttons described below, in order to take the correct action:

* Previous, Next - Navigate the groups of questions by showing the previous or next page;
* Submit - Indicates that you finished answering the questionnaire (some questionnaires do not present this button);
* Resume later - Allows you to stop answering to continue later;
* Exit and clear survey - Deletes all answers already given.

![Screenshot of part of the screen that show the buttons bar]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_limesurvey_buttons.png) 

#### Correcting Questionnaire

Unless you answer all obligatory questions (indicated with a red '*'), you cannot continue to the next page or submit the questionnaire.

![Screenshot of the pop-up that indicates an error in the questionnaire]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_limesurvey_answer_error.png) 

#### Answering Questions Later

If you choose to stop answering the questionnaire by clicking the *Resume later* button, LimeSurvey saves the answers already given.

![Screenshot of the pop-up that indicates that answers were saved]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_limesurvey_resume_later.png)
 
You will be able to go back later and continue filling the questionnaire from the point where you have finished the last time. If you click this option, NES indicates that your questionnaire is not completed.

#### Exiting and Clearing Questionnaires

Click *Exit and clear survey* button if you want to exit LimeSurvey discarding the answers already given. Important to notice that this is not going to delete the fill in NES, it will take effect only in LimeSurvey.

![Screenshot of the screen that indicates that all answers were cleared]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_limesurvey_exit_clear_survey.png)

#### Finishing Questionnaire

When the process is finished, questions are saved, and a message is presented to indicate this.

![Screenshot of the screen that indicates that you finished answering the questionnaire]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_limesurvey_answer_end.png) 

Some questionnaires will present a *Submit* button that should be clicked to finish the questionnaire, but others will not; in this case, when last page is reached the screen above is presented.