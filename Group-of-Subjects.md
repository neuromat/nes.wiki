Subjects of the experiments are organized into groups. This page about group of subjects is divided into 7 sections:
* [[Creating and Editing a Group | Group-of-Subjects#creating-and-editing-a-group]]
* [[Visualizing a Group | Group-of-Subjects#visualizing-a-group]]
* [[Inclusion Criteria | Group-of-Subjects#inclusion-criteria]]
* [[Questionnaires of the Experimental Protocol | Group-of-Subjects#questionnaires-of-the-experimental-protocol]]
* [[Listing and Inserting Subjects  | Group-of-Subjects#listing-and-inserting-subjects]]
* [[Visualizing a Subject | Group-of-Subjects#visualizing-a-subject]]
* [[Experimental Protocol | Group-of-Subjects#experimental-protocol]]

#### Creating and Editing a Group
An experiment contains:
* A study (obligatory);
* A title (obligatory);
* A description (obligatory);
* A list of groups of participants;
* A list of steps for experimental protocol;

However, while creating a new experiment, the screen asks only for the title and description. Groups and steps of for the experimental protocol can be added while visualizing an experiment. The study of the experiment is inferred from the screen where the _Insert new_ button was clicked. User can update the study, title and description fields by clicking the _Edit_ button in the visualization screen. Only authorized users can update an experiment, which means the owner of the study of this experiment or users included in the _Senior researcher_ group (See [[Permissions]] for more information).

![Screenshot of the screen for creating a new study or updating an existing experiment](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/edit_experiment.png)

#### Visualizing a Group of Subjects
While in the screen for visualizing a study, users can see more information about an existing experiment by clicking its title in the list of experiments. While viewing an experiment, user can delete it by clicking the _Exclude_ button. However, this button is visible only for the users that have permission to update the experiment.

![Screenshot of the screen that shows information about an existing experiment](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/view_experiment.png)

#### Group of Participants
Researchers should include at least one [[group of subjects]] in the experiment. An experiment can have an unlimited number of groups. Only authorized users can see the _Insert new_ button and include new groups to an experiment.

#### Steps for Experimental Protocol
An experimental protocol is composed of steps, that may be of one of the following types: _instruction_, _pause_, _questionnaire_, _set of steps_, _stimulus_, _task for the experimenter_, and _task for the subject_. Each step is created with at least an identification and a description. A single step may be used more than once in the same experiment. The protocol of an experiment is defined by organising the uses of steps in a way that determines the moment in which they should happen. This is done inside each group of participant, because the experimental protocol of a group might be different from the experimental protocol of another group. However, as it is possible to use a specific step in more than one group, the screen for [[managing steps for experimental protocol]] is accessed from the screen for visualizing the experiment.
#### Visualizing a Group
While in the screen for visualizing a study, users can see more information about an existing experiment by clicking its title in the list of experiments. While viewing an experiment, user can delete it by clicking the _Exclude_ button. However, this button is visible only for the users that have permission to update the experiment.

#### Listing and Inserting Subjects
![Screenshot of the screen for listing and inserting subjects in a group](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/list_of_subjects.png)

#### Visualizing a Subject
![Screenshot of the screen that shows information about a participant of a group](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/subject_of_a_group.png)

