An experimental protocol is composed of steps. A single step may be used more than once in the same experiment. The protocol of an experiment is defined by organizing the uses of steps in a way that determines the moment in which they should happen. This is done inside each group of participant, because the experimental protocol of a group might be different from the experimental protocol of another group. NES allows register the following types of steps:

* [[List of Steps | Managing-Steps-for-Experimental-Protocol#list-of-steps]]
* [[Instruction | Managing-Steps-for-Experimental-Protocol#instruction]]
* [[Pause | Managing-Steps-for-Experimental-Protocol#pause]]
* [[Questionnaire | Managing-Steps-for-Experimental-Protocol#questionnaire]]
* [[Set of Steps | Managing-Steps-for-Experimental-Protocol#set-of-steps]]
* [[Stimulus | Managing-Steps-for-Experimental-Protocol#stimulus]]
* [[Task for the Experimenter or Task for the Subject| Managing-Steps-for-Experimental-Protocol#task-for-the-experimenter-or-task-for-the-subject]]
* [[EEG| Managing-Steps-for-Experimental-Protocol#eeg]]
* [[EMG| Managing-Steps-for-Experimental-Protocol#emg]]
* [[TMS| Managing-Steps-for-Experimental-Protocol#tms]]
* [[Goalkeeper game phase| Managing-Steps-for-Experimental-Protocol#goalkeeper-game-phase]]
* [[Generic data collection| Managing-Steps-for-Experimental-Protocol#generic-data-collection]]

#### List of Steps
All the steps already created for specifying the protocols of the experiments are listed when you click the _Manage_ button while visualising an [[experiment | Experiments]]. Steps that are still not in use anywhere in the experiment are also listed.

![Screenshot of the screen for listing the steps available for use in the protocols of an experiment](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/list_of_steps.png)

From this screen, you can create new steps by clicking the _Insert New Step_ button and choosing one of the available types. All types have at least an identification, and may have a description and a duration, which is composed of a value and a unit. Possible units are: millisecond, second, minute, hour, day, week, month and year. From this screen you can also see / edit information of a specific step by clicking the link that shows its identification. While viewing / editing a step, you can delete it by clicking the *Delete* button. However, this button is visible only for the users that have [[permission | permissions]] to update the experiment. If you remove a step, you are also removing all the uses of this step.

See the following sections for specificities of each type of step.

#### Instruction
An _instruction_ contains:
* An identification (obligatory);
* A description;
* A duration; and
* The text of the instruction (obligatory).

![Screenshot of the screen for creating a new instruction or updating an existing instruction](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/edit_instruction.png)

[[Back to top | Managing-Steps-for-Experimental-Protocol]]

#### Pause
A _pause_ contains:
* An identification (obligatory);
* A description; and
* A duration (obligatory).

![Screenshot of the screen for creating a new pause or updating an existing pause](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/create_pause.png)

[[Back to top | Managing-Steps-for-Experimental-Protocol]]

#### Questionnaire
A _questionnaire_ contains:
* An identification (obligatory);
* A description;
* A duration; and
* The name of a questionnaire at LimeSurvey (obligatory).

![Screenshot of the screen for creating a new questionnaire or updating an existing questionnaire](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/edit_questionnaire.png)

[[Back to top | Managing-Steps-for-Experimental-Protocol]]

#### Set of Steps
The _set of steps_ is a special type of step, because it is used to aggregate uses of other steps in a way that defines the moment in which they should happen. Thus, we explain about a _set of steps_ in detail in [[Configuring an Experimental Protocol]].

[[Back to top | Managing-Steps-for-Experimental-Protocol]]

#### Stimulus
A _stimulus_ contains:
* An identification (obligatory);
* A description;
* A duration;
* A type (obligatory); and
* A media file containing the file of the stimulus.

The type of stimulus may be one of the types registered in the NES database. The [[script for creating initial data]] includes the following types: Auditory, Olfactory, Visual, Somatosensory, Interoceptive and Gustative.

![Screenshot of the screen for creating a new stimulus or updating an existing stimulus](https://github.com/neuromat/nes/blob/dev/resources/Stimulus_step.png)

[[Back to top | Managing-Steps-for-Experimental-Protocol]]

#### Task for the Experimenter or Task for the Subject
Both a _task for the experimenter_ or a _task for the subject_ contains:
* An identification (obligatory);
* A description; and
* A duration.

![Screenshot of the screen for creating a new task or updating an existing task](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/edit_task_for_the_experimenter.png)

[[Back to top | Managing-Steps-for-Experimental-Protocol]]

#### EEG

A _EEG_ step represents that an [[Electroencephalography| https://en.wikipedia.org/wiki/Electroencephalography]] will be performed at this moment of the experiment. The setting of this step must be registered previously and defines how all EEG equipment are configured. An EEG step contains:
* An identification (obligatory);
* A duration;
* A description; and
* An EEG setting (obligatory).

![Screenshot of the screen for creating a new EEG step](https://github.com/neuromat/nes/blob/dev/resources/EEG_step.png)

[[Back to top | Managing-Steps-for-Experimental-Protocol]]

#### EMG

An _EMG_ step represents that an [[Electromyography| https://en.wikipedia.org/wiki/Electromyography]] will be performed at this moment of the experiment. An EMG step contains:
* An identification (obligatory);
* A duration;
* A description; and
* An EMG setting (obligatory).

![Screenshot of the screen for creating a new EMG step](https://github.com/neuromat/nes/blob/dev/resources/EMG_step.png)

[[Back to top | Managing-Steps-for-Experimental-Protocol]]

#### TMS

An _TMS_ step represents that an [[Transcranial Magnetic Stimulation| https://en.wikipedia.org/wiki/Transcranial_magnetic_stimulation]] will be performed at this moment of the experiment. An TMS step contains:
* An identification (obligatory);
* A duration;
* A description; and
* An TMS setting (obligatory).

![Screenshot of the screen for creating a new TMS step](https://github.com/neuromat/nes/blob/dev/resources/TMS_step.png)

[[Back to top | Managing-Steps-for-Experimental-Protocol]]

#### Goalkeeper game phase

An _Goalkeeper game phase_ step represents that an [[Goalkeeper game phase| http://game.numec.prp.usp.br]] will be performed at this moment of the experiment. An Goalkeeper game phase step contains:
* An identification (obligatory);
* A duration;
* A description;
* The software version of the Goalkeeper game used in the experiment (obligatory); and
* The context tree (obligatory).

![Screenshot of the screen for goalkeeper game phase step](https://github.com/neuromat/nes/blob/dev/resources/Goalkeeper_game_phase_step.png)

[[Back to top | Managing-Steps-for-Experimental-Protocol]]

#### Generic data collection

A _Generic data collection_ contains:
* An identification (obligatory);
* A description;
* A duration; and
* A type (obligatory).

The type of Generic data collection may be one of the types registered in the NES database. They can be of the following types: kinematic measures, Stabilometry, Response time, Psychophysical measures, Verbal response, Psychometric scale, Unit recording and Multiunit recording.

![Screenshot of the screen for goalkeeper generic step](https://github.com/neuromat/nes/blob/dev/resources/Generic_data_step.png)

[[Back to top | Managing-Steps-for-Experimental-Protocol]]