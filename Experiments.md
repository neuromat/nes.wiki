NES offers to the users the possibility of creating experiments. This page is divided into 4 sections:
* [[Creation and Edition of an Experiment | Experiments#creation-and-edition-of-an-experiment]]
* [[Visualization of an Experiment | Experiments#visualization-of-an-experiment]]
* [[Groups of Participants | Experiments#group-of-participants]]
* [[Steps for the Experimental Protocol | Experiments#steps-for-the-experimental-protocol]]

#### Creation and Edition of an Experiment
An experiment contains:
* A study (obligatory);
* A title (obligatory);
* A description (obligatory);
* A list of groups of participants;
* A list of steps for the experimental protocol;

However, while creating a new experiment, the screen asks only for the title and description. Groups and steps of for the experimental protocol can be added while visualizing an experiment. The study of the experiment is inferred from the screen where the _Insert new_ button was clicked. User can update the study, title and description fields by clicking on the _Edit_ button in the visualization screen. Only authorized users can update an experiment, which means the owner of the study of this experiment or users included in the _Senior researcher_ group (See [[Permissions]] for more information).

![Screenshot of the screen for creating a new study or updating an existing experiment](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/edit_experiment.png)

#### Visualization of an Experiment
While in the screen for visualizing a study, users can see more information about an existing experiment by clicking on its title in the list of experiments. While viewing an experiment, user can delete it by clicking on the _Exclude_ button. However, this button is visible only for the users that have permission to update the experiment.

![Screenshot of the screen that shows information about an existing experiment](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/view_experiment.png)

#### Group of Participants
Keywords can be managed while viewing information about a study. To add a new keyword, the user simply types the desired keyword in the text field. The system suggests keywords already in use by other studies that are still not in use in the current study, or the creation of a new one. The user should then select one of the options from the list. It is not possible to include more than one keyword at the same time. To remove a keyword, the user simply clicks on the red **X** button associated to it. Again, only users that have permission to update a study can add or remove keywords. Non-authorized users cannot see the text field.

#### Steps for the Experimental Protocol
A study may have multiple [[experiments]]. Again, only users that have permission to update a study can add experiments. Non-authorized users cannot see the _Insert new_ button.