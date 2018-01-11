Each study may have several experiments. To manage an experiment, NES provide a page where all details and configuration of it can be registered. This section about experiments is divided into the following topics:
* [[Creating and Editing an Experiment | Experiments#creating-and-editing-an-experiment]]
* [[Visualizing an Experiment | Experiments#visualizing-an-experiment]]
* [[Groups of Participants | group of participants]]
* [[Recording Settings | Experiments#recording-settings]]
* [[Steps for Experimental Protocol | Experiments#steps-for-experimental-protocol]]
* [[How to send an experiment to the NeuroMat Open Database | Send-experiment-data-from-NES]]

### Creating and Editing an Experiment
To create an experiment, NES allows to register relevant information about it. An experiment contains:
* A study (obligatory): title of the study to which the experiment belongs.
* A title (obligatory): title of the experiment.
* A description (obligatory): brief description about the experiment.
* Project info URL: if the url exists, in this field type the url of the project to which the experiment belongs.
* URL of the project approved by the ethics committee: in this field, type the url that refers the ethics committee.
* Project file approved by the ethics committee: here is upload the file of the approval by the ethics committe.
* Is public: this field is a checkbox to indicate if the experiment will be publicated.
* Data acquisition is concluded: this field is a checkbox to indicate if the data acquisition of all participant in the experiment is completed.

After register the experiment primary information you can start configuring your experiment registering information as:
* A list of [[groups of participants | group of participants]]: group of participants involved in the experiment. An experiment can have an unlimited number of group of participants. Only authorized users can see the _Insert new_ button and include new groups to an experiment.
* [[Equipment settings | Recording settings]]: record the settings of the equipments involved at the data acquisition. The recording settings includes the equipment, amplifier, digital filter, solution and electrode layout settings used for the acquisition of raw data.
* A list of [[steps for experimental protocol | Experiments#steps-for-experimental-protocol]]: description of the experimental protocol used by each group of participants.

However, while creating a new experiment, the screen asks only for the title and description. Groups and steps for the experimental protocol can be added while visualizing an experiment. The study of the experiment is inferred from the screen where the _Insert new_ button was clicked. You can update the study, title, and description fields by clicking the _Edit_ button in the visualization screen. Only authorized users can update an experiment, which means the owner of the study of this experiment or users with permission to change the study (See [[Permissions]] for more information).

![Screenshot of the screen for creating a new experiment or updating an existing experiment](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/edit_experiment.png)

### Visualizing an Experiment
While in the screen for visualizing a study, you can see more information about an existing experiment by clicking its title in the list of experiments. A page with the detail of the experiment is displayed, this page is shown in the figure below.  Through this page is possible manage the experiment setting, groups, equipment configurations and the experimental protocol.
Also, you can delete the experiment by clicking the *Delete* button. However, this button is visible only for the users that have [[permission | permissions]] to update the experiment.

![Screenshot of the screen that shows information about an existing experiment](https://github.com/neuromat/nes/blob/dev/resources/view_experiment_v0.10.png)

If the experiment was sent to the NeuroMat Open Database will be shown the experiment sending status. The information about the "Last update of the experiment" and "Last sending status" will be shown. To know how to make an experiment publicly available go to [[How to send an experiment to the NeuroMat Open Database | Send-experiment-data-from-NES]].

![Screenshot of the experiment sending status]()

### Recording Settings
All settings of the equipments involving at the data acquisition can be registered in NES. The [[recording settings | Recording settings]] includes the equipment, amplifier, digital filter, solution and electrode layout settings used for the acquisition of raw data.

### Steps for Experimental Protocol
An experimental protocol is composed of steps, that may be of one of the following types: _instruction_, _pause_, _questionnaire_, _set of steps_, _stimulus_, _task for the experimenter_, and _task for the subject_. A single step may be used more than once in the same experiment. The protocol of an experiment is defined by organizing the uses of steps in a way that determines the moment in which they should happen. This is done inside each group of participant, because the experimental protocol of a group might be different from the experimental protocol of another group. However, as it is possible to use a specific step in more than one group, you access the screen for [[managing steps for experimental protocol]] from the screen for visualizing the experiment.