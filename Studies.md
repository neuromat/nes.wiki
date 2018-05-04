NES offers the possibility of creating studies. This page is divided into 5 sections:
* [[List of Studies | Studies#list-of-studies]]
* [[Creating and Editing a Study | Studies#creating-and-editing-a-study]]
* [[Visualizing a Study | Studies#visualizing-a-study]]
* [[Keywords of a Study | Studies#keywords-of-a-study]]
* [[Colaborators of a Study | Studies#colaborators-of-a-study]]  
* [[Experiments of a Study | Studies#experiments-of-a-study]]

#### List of Studies
To access the list of studies already registered in the system, click on the _Study_ menu item. This screen allows the creation of a new study or the visualization of an existing study.

![Screenshot showing the list of existing studies](https://github.com/neuromat/nes/blob/dev/resources/studies_list.png)

#### Creating and Editing a Study
A study contains:
* A title (obligatory);
* A description (obligatory);
* A start date (obligatory);
* An end date;
* A list of keywords;
* A list of colaborators;
* A list of experiments; and
* An owner (obligatory).

However, while creating a new study, the screen asks only for the title, description, and term of a study. Those are also the fields that can be updated if you click the _Edit_ button in the visualization screen. Keywords and experiments can be added while visualizing a study. During creation, the logged user becomes the owner of the study. The owner cannot be changed. Only authorized users can update a study, which means the owner of the study or users with permission to change the study (See [[Permissions]] for more information).

![Screenshot of the screen for creating a new study or updating an existing one](https://github.com/neuromat/nes/blob/dev/resources/studies_edit.png)

#### Visualizing a Study
You can see more information about an existing study by clicking on its title in the list of studies. While viewing a study, you can delete it by clicking the _Delete_ button. However, this button is visible only for the users that have [[permission | permissions]] to update a study.

![Screenshot of the screen that shows information about an existing study](https://github.com/neuromat/nes/blob/dev/resources/studies_visualizing.png)

#### Keywords of a study
You can manage keywords while viewing the information about a study. To add a new keyword, simply type the desired keyword in the text field on the _Keywords_ section. The system suggests keywords already in use by other studies that are still not in use in the current study, or the creation of a new one. You should then select one of the options from the list. It is not possible to include more than one keyword at the same time. To remove a keyword, simply click the :x: button associated to it. Again, only users that have [[permission | permissions]] to update a study can add or remove keywords. Non-authorized users can't see the text field.

![Screenshot of the part of the screen that allows management of keywords](https://github.com/neuromat/nes/blob/dev/resources/keywords_view.png)

#### Colaborators of a study
To register the researchers collaborating to a study, they must belongs to a team. To register a team you go to [[Teams menu | Teams]]. 

![Screenshot of colaborator list](https://github.com/neuromat/nes/blob/dev/resources/Colaborator_list.png)

If the researcher you want to include belongs to a team, then you can choose her/him from the list

![Screenshot of colaborator insert](https://github.com/neuromat/nes/blob/dev/resources/Colaborator_insert.png)

#### Experiments of a study
A study may have multiple [[experiments]]. Again, only users that have [[permission | permissions]] to update a study can add experiments. Non-authorized users can't see the _Insert new_ button.

![Screenshot of the experiment view](https://github.com/neuromat/nes/blob/dev/resources/experiment_view.png)
