Each group of participant may have an experimental protocol, which is composed of steps. Details about the different types of steps is given in [[Managing Steps for Experimental Protocol]]. This page about _sets of steps_ and how to configure experimental protocols. It is divided into 4 sections:
* [[Creating and Editing a Set of Steps | Configuring-an-Experimental-Protocol#creating-and-editing-a-set-of-steps]]

#### Creating and Editing a Set of Steps
A _set of steps_ contains:
* An identification (obligatory);
* A description;
* A duration;
* A type of organization of its children (obligatory);
* A number of obligatory children (obligatory); and
* A list of children

However, while creating a new set of steps or updating an existing one, the screen does not ask for the children. You can add children while visualizing a set of steps. The type of organization of its children can be _In a sequence_, which means that the steps will be executed one after the other, or _In parallel_, which means that all steps will happen at the same time. You can not edit the duration of a set of steps, because this value is calculated automatically. It is the sum of the duration of the children, in the case of a sequential set of steps, or the duration of the longest child, in the case of a parallel set of steps. The number of obligatory children indicates if all children should be executed while executing the set of steps (this is the default behaviour), or if only a subset, whose size should be indicated in the text field, should be executed.

![Screenshot of the screen for creating a new set of steps or updating an existing set of steps](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/edit_set_of_steps.png)

#### Visualizing a Set of Steps
While viewing a set of steps, user can delete it by clicking the _Exclude_ button. However, this button is visible only for the users that have permission to update the experiment.

![Screenshot of the screen that shows information about an existing set of steps](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/view_set_of_steps.png)