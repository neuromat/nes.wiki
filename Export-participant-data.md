In the exportation by participant, you can filter of which participants you want get the data. You can choose between all participants or filter them by gender, marital status, locations, diagnosis and/or age. A list of the participants that go through the filter is shown. Clicking in the _Next_ button, you go to the _Structure and fields selection_ as you can see in the image bellow:

![screenshots participant data menu](https://github.com/neuromat/nes/blob/dev/resources/export_participant_data1.png)![screenshots participant data menu](https://github.com/neuromat/nes/blob/dev/resources/export_participant_data2.png)

This page is about participant's data exportation and it is divided into the following sections:
* [[General Information | Export participant data#general-information]]
* [[Questionnaire Information | Export participant data#questionnaire-information]]
* [[Participants | Export participant data#participants]]
* [[Diagnosis | Export participant data#diagnosis]]
* [[Executing a export | Export participant data#executing-a-export]]

### General Information
In this section, you are able to configure the structure of the directory where the questionnaires will be stored, the questionnaires evaluation headings and responses format that will be exported from information at LimeSurvey.
This options only make sense if you set up at least one questionnaire for exporting.

![Screenshot showing general information for export](https://raw.githubusercontent.com/neuromat/nes/dev/resources/general_information_export.png)

Directory structure for evaluation questionnaire. You can choose either one or both options checked. You should not leave all the options unchecked.  All of them are checked by default.

A questionnaire evaluation data contains 2 types of information: headings, that are presented in the first line of export, and responses, that contains the lines with the selected fields from questionnaire evaluation. 

There are 3 types of headings:
* Question code; 
* Full question text;
* Abbreviated question text (partial question text is presented);

Only one choice can be checked.

Responses types for export are:
* Answer codes;
* Full answers;

Either one or both options can be checked. You should not leave all the options unchecked.  

### Questionnaire Information
A list of questionnaires evaluation that contain the information selected from filters (first pages, as shown [[here | Export#introduction]]) that select them is presented. 
A circle in blue (blue counter) presents the quantity of fields selected in each questionnaire. At the beginning, as there are no elements selected, zero is presented in all of them.

![Screenshot showing questionnaire information section](https://raw.githubusercontent.com/neuromat/nes/dev/resources/questionnaire_information_export.png)

In order to select the fields for specific questionnaire, click in the questionnaire link and a double list with fields drop down: _Fields available_ and _Fields chosen_ lists. There are many ways to select the fields:
* double click a specific field from _Fields available_ list;
* click in one field and drag up or down in order to select many continuous fields and proceed with next procedure (item below); 
* choose field(s) from _Fields available_ list and use the button with left arrow icon (![Screenshot left arrow](https://raw.githubusercontent.com/neuromat/nes/dev/resources/questionnaire_left_arrow_export.png)) to transfer them to the _Fields chosen_ list. You can choose more than one field by clicking and holding the control(Windows/Linux)/command(Mac) key many times;
* click the left double arrow (![Screenshot double left arrow](https://raw.githubusercontent.com/neuromat/nes/dev/resources/questionnaire_double_left_arrow_export.png)) to transfer all fields from _Fields available_ list to _Fields chosen_ list; 

![Screenshot showing how to select questionnaire fields](https://raw.githubusercontent.com/neuromat/nes/dev/resources/questionnaire_selecting_fields_export.png)

At the same way, you can use right arrow (![Screenshot right arrow](https://raw.githubusercontent.com/neuromat/nes/dev/resources/questionnaire_right_arrow_export.png)) and right double arrow (![Screenshot double right arrow](https://raw.githubusercontent.com/neuromat/nes/dev/resources/questionnaire_double_right_arrow_export.png)) to transfer fields from _Fields chosen_ list to  _Fields available_ list. You can also select fields from _Fields chosen_ list using the same mechanism presented above. 

As soon as a new element is inserted/deleted from the _Fields chosen_ list, the blue counter (![Screenshot showing blue counter](https://raw.githubusercontent.com/neuromat/nes/dev/resources/questionnaire_fields_counter_export.png)) updates its value. 

### Participants
![Screenshot showing participants fields section](https://raw.githubusercontent.com/neuromat/nes/dev/resources/participants_export.png)

At the _Participants_ section, you can select one or more participants fields to be exported. You can use the following procedures to select the fields:

* click one field and drag up or down in order to select many continuous fields;
* choose more than one field by holding the control(Windows/Linux)/command(Mac) key and clicking each field. You can also unselect the field by clicking a selected field once more while holding control(Windows/Linux)/command(Mac) key.

Please pay attention to not to press and release keys, or the selection may be lost and you have to restart it.

Not all participants fields are available, because there is a concern about data anonymization. 

### Diagnosis
![Screenshot showing diagnosis fields section](https://raw.githubusercontent.com/neuromat/nes/dev/resources/diagnosis_export.png)

The same procedure used with Participants list should be used in the Diagnosis list.


### Executing a export
After selecting fields to be exported, click _Run_ button in order to start the process. A zipped file will be generated and downloaded to your machine. This zipped file can contain one or more csv files.

You can also click _Cancel_ button to cancel the export process (only if the process of exportation hasn't been started yet).

![Screenshot showing run and cancel buttons to export](https://raw.githubusercontent.com/neuromat/nes/dev/resources/run_cancel_export.png)

[[Back to export menu | Export]]