Each study can have several experiments. To manage an experiment, NES provide a page where all details and configuration of it can be registered. This section is about experiments and it is divided into the following topics:
* [[Creating and Editing an Experiment | Experiments#creating-and-editing-an-experiment]]
* [[Visualizing an Experiment | Experiments#visualizing-an-experiment]]
* [[Researchers of the Experiment | Researchers of an Experiment]]
* [[Groups of Participants | group of participants]]
* [[Recording Settings | Recording settings]]
* [[Steps for Experimental Protocol | managing steps for experimental protocol]]
* [[How to send an experiment to the NeuroMat Open Database | Send-experiment-data-from-NES]]

### Creating and Editing an Experiment
To create an experiment, NES allows to register relevant information about it. An experiment contains:
* A title (obligatory): title of the experiment;
* A description (obligatory): brief description about the experiment;
* Project info URL: Url of the project to which the experiment belongs, if the exists;
* URL of the project approved by the ethics committee: Url that refers the ethics committee.
* Project file approved by the ethics committee: Upload of the file of the approval by the ethics committe.
* Is public: Checkbox to indicate if the experiment will be publicated.
* Data acquisition is concluded: Checkbox to indicate if the data acquisition of all participants in the experiment is completed.

![Screenshot of the screen for creating a new experiment or updating an existing experiment](https://github.com/neuromat/nes/blob/dev/resources/experiment_create.png)

After register the experiment primary information you can start configuring your experiment registering informations such as:
* A list of [[researchers]] involved in that specific experiment;
* A list of [[groups of participants | group of participants]]: group of participants involved in the experiment. An experiment can have an unlimited number of group of participants. Only authorized users can see the _Insert new_ button and include new groups to an experiment.
* [[Equipment settings | Recording settings]]: record of the settings of the equipments involved at the data acquisition. 
* A list of [[steps for experimental protocol | managing steps for experimental protocol]]: description of the experimental protocol used by each group of participants. An experimental protocol is composed of steps, that may be of one of the following types: _instruction_, _pause_, _questionnaire_, _stimulus_, _task for participant_, _task for the experimenter_, _EEG_, _EMG_, _TMS_, _goalkeeper game phase_, _generic data collection_ or another _set of steps_. A single step may be used more than once in the same experiment. The protocol of an experiment is defined by organizing the uses of steps in a way that determines the moment in which they should happen. This is done inside each group of participant, because the experimental protocol of a group might be different from the experimental protocol of another group. However, as it is possible to use a specific step in more than one group, you access the screen for [[managing steps for experimental protocol]] from the screen for visualizing the experiment.

### Visualizing an Experiment
While in the screen for visualizing a study, you can see more information about an existing experiment by clicking on its title in the list of experiments. A page with the detail of the experiment is displayed (see figure below). Through this page is possible manage the experiment settings, groups, equipment configurations and the experimental protocol.
Also, you can delete the experiment by clicking the *Delete* button. However, this button is visible only for the users that have [[permission | permissions]] to update the experiment.

![Screenshot of the screen that shows information about an existing experiment](https://github.com/neuromat/nes/blob/dev/resources/experiment_view.png)

If the experiment was sent to the NeuroMat Open Database, then it will be showing the experiment sending status. The information about the "Last update of the experiment" and "Last sending status" will be shown as well. To know how to make an experiment publicly available go to [[How to send an experiment to the NeuroMat Open Database | Send-experiment-data-from-NES]].

![Screenshot of the experiment sending status](https://github.com/neuromat/nes/blob/dev/resources/experiment_data_sending_status.png)
