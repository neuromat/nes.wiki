NES offers to the users the possibility of creating experiments. This page is divided into 4 sections:
* [[Creation and Edition of an Experiment | Experiment#creation-and-edition-of-an-experiment]]
* [[Visualization of an Experiment | Experiment#visualization-of-an-experiment]]
* [[Groups of Participants | Experiment#group-of-participants]]
* [[Steps for the Experimental Protocol | Experiment#steps-for-the-experimental-protocol]]

#### Creation and Edition of an Experiment
An experiment contains:
* A study (obligatory);
* A title (obligatory);
* A description (obligatory);
* A list of groups of participants;
* A list of steps for the experimental protocol;

However, while creating a new study, the screen asks only for the title, description, and term of a study. Those are also the fields that can be updated if the user clicks on the _Edit_ button. Keywords and experiments can be added while visualizing a study. During creation, the logged user becomes the owner of the study. The owner cannot be changed. Only authorized users can update a study, which means the owner of the study or users included in the _Senior researcher_ group (See [[Permissions]] for more information).

![Screenshot of the screen for creating a new study or updating an existing study](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/edit_study.png)

#### Visualization of an Experiment
Users can see more information about an existing study by clicking on its title in the list of studies. While viewing a research study, user can delete it by clicking on the _Exclude_ button. However, this button is visible only for the users that have permission to update a study.

![Screenshot of the screen that shows information about an existing study](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/view_study.png)

#### Group of Participants
Keywords can be managed while viewing information about a study. To add a new keyword, the user simply types the desired keyword in the text field. The system suggests keywords already in use by other studies that are still not in use in the current study, or the creation of a new one. The user should then select one of the options from the list. It is not possible to include more than one keyword at the same time. To remove a keyword, the user simply clicks on the red **X** button associated to it. Again, only users that have permission to update a study can add or remove keywords. Non-authorized users cannot see the text field.

![Screenshot of the part of the screen that allows management of keywords](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/keywords.png)

#### Steps for the Experimental Protocol
A study may have multiple [[experiments]]. Again, only users that have permission to update a study can add experiments. Non-authorized users cannot see the _Insert new_ button.