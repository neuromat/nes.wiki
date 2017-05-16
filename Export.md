Export is a way to transfer data from NES and LimeSurvey questionnaires (connected to NES) to files in "csv" (comma separated values) format. A zipped file is created with various types of data, like questionnaire, participant and diagnosis. 

Only users that have [[permission | permissions]] to run export can see this option in the menu. 

![Screenshot showing menu with export option](https://github.com/neuromat/nes/blob/dev/resources/Menu%20NES.png)

NES offers two types of export:
* [[Per participant | Export participant data ]]
* [[Per experiment | Export experiment data ]]

![screenshot for export type menu](https://github.com/neuromat/nes/blob/dev/resources/Export%20menu.png)

Also you can select the group of participants whose data you want to export, 
![screenshot for export selected participants](https://github.com/neuromat/nes/blob/dev/resources/Participant%20selection.png)

The participants can be filtered by gender, marital status, locations, diagnosis and age. As shows the picture below.
![screenshot for export selected participants](https://github.com/neuromat/nes/blob/dev/resources/Participant%20selection%20options.png)


Before export runs, it is necessary to select data from participants that will be exported. You see more details on participation selection [[Search| search]] .

Data from questionnaire evaluation, participants and diagnosis are offered to export.

![Screenshot showing export screen](nes/resources/Experiment data.png)

NES offers the possibility of exporting data. This page about export is divided into the following sections:
* [[General Information | Export#general-information]]
* [[Questionnaire Information | Export#questionnaire-information]]
* [[Participants | Export#participants]]
* [[Diagnosis | Export#diagnosis]]
* [[Executing a export | Export#executing-a-export]]

### General Information
In this section, you configure the structure of the directory where questionnaire will be stored, the questionnaire evaluation headings and responses format that will be exported from information at LimeSurvey.
This options only make sense if you set up at least one questionnaire for exporting.

![Screenshot showing general information for export](https://raw.githubusercontent.com/neuromat/nes/dev/resources/general_information_export.png)

Directory structure for evaluation questionnaire. You can choose either one or both options checked. You should not leave all the options unchecked.  All options are checked, by default.

A questionnaire evaluation data contains 2 types of information: headings, that are presented in the first line of export, and responses, that contains the lines with the selected fields from questionnaire evaluation. 

There are 3 types of headings:
* Question code; 
* Full question text;
* Abbreviated question text (partial quest text is presented);

Only one choice should be checked.

Responses types for export are:
* Answer codes;
* Full answers;

Either one or both options can be checked. You should not leave all the options unchecked.  

### Questionnaire Information
A list of questionnaires evaluation that contain the information selected from filters (first pages, as shown [[here | Export#introduction]]) that select them is presented. 
A circle in blue (blue counter) presents the quantity of fields selected in each questionnaire. At the beginning, as there are no elements selected, zero is presented.

![Screenshot showing questionnaire information section](https://raw.githubusercontent.com/neuromat/nes/dev/resources/questionnaire_information_export.png)

In order to select the fields for specific questionnaire, click the questionnaire link and a double list with fields appears in the _Fields available_ list. There are many ways to select the fields:
* double click a specific field from _Fields available_ list;
* click one field and drag up or down in order to select many continuous fields and proceed with next procedure (item below); 
* choose field(s) from _Fields available_ list and use the button with left arrow icon (![Screenshot left arrow](https://raw.githubusercontent.com/neuromat/nes/dev/resources/questionnaire_left_arrow_export.png)) to transfer them to the _Fields chosen_ list. You can choose more than one field by clicking and holding the control(Windows/Linux)/command(Mac) key many times;
* click the left double arrow (![Screenshot double left arrow](https://raw.githubusercontent.com/neuromat/nes/dev/resources/questionnaire_double_left_arrow_export.png)) to transfer all fields from _Fields available_ list to _Fields chosen_ list; 

![Screenshot showing how to select questionnaire fields](https://raw.githubusercontent.com/neuromat/nes/dev/resources/questionnaire_selecting_fields_export.png)

At the same way, you can use right arrow (![Screenshot right arrow](https://raw.githubusercontent.com/neuromat/nes/dev/resources/questionnaire_right_arrow_export.png)) and right double arrow (![Screenshot double right arrow](https://raw.githubusercontent.com/neuromat/nes/dev/resources/questionnaire_double_right_arrow_export.png)) to transfer fields from _Fields chosen_ list to  _Fields available_ list. You can also select fields from _Fields chosen_ list using the same mechanism presented above. 

As soon as a new element is inserted/deleted from the _Fields chosen_ list, the blue counter (![Screenshot showing blue counter](https://raw.githubusercontent.com/neuromat/nes/dev/resources/questionnaire_fields_counter_export.png)) updates the value. 


### Participants
![Screenshot showing participants fields section](https://raw.githubusercontent.com/neuromat/nes/dev/resources/participants_export.png)

At the _Participants_ section, you can select one or more participants fields to be exported. You can use the following procedures to select the fields:

* click one field and drag up or down in order to select many continuous fields;
* choose more than one field by holding the control(Windows/Linux)/command(Mac) key and clicking each field. You can also unselect the field by clicking a selected field once more.

Please pay attention to not to press and release keys because they are going to be unselected fields.

Not all participant fields are available, because there is a concern about data anonymization. 

### Diagnosis
![Screenshot showing diagnosis fields section](https://raw.githubusercontent.com/neuromat/nes/dev/resources/diagnosis_export.png)

The same procedure used with Participants list should be used in the Diagnosis list.


### Executing a export
After selecting fields to be exported, click _Run_ button in order to start the process. A zipped file is generated and download to user's machine. This zipped file can contain one or more csv format files.

You can also click _Cancel_ button to cancel the export process (only if process has not been started yet).

![Screenshot showing run and cancel buttons to export](https://raw.githubusercontent.com/neuromat/nes/dev/resources/run_cancel_export.png)

