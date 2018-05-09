Medical Evaluation is the tab where you can view or add new participant's diagnosis and exams.

In this page you will see:
* [[Medical Evaluation Tab | Medical-Evaluation#medical-evaluation-tab]]
    * [[Viewing Medical Evaluation | Medical-Evaluation#viewing-medical-evaluation]]
    * [[Creating and Editing Medical Evaluation | Medical-Evaluation#creating-and-editing-medical-evaluation]]
    * [[Including a New Diagnosis | Medical-Evaluation#including-a-new-diagnosis]]
    * [[Deleting Diagnosis | Medical-Evaluation#deleting-the-selected-diagnosis]]
    * [[Including Diagnosis Details | Medical-Evaluation#including-diagnosis-details]]
    * [[Including a New Exam | Medical-Evaluation#including-a-new exam]]

#### Medical Evaluation Tab

You can visit the [[Participants]] page to understand how to navigate between tabs.

#### Viewing Medical Evaluation

![Screenshot showing a list of medical evaluation](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_medical_evaluation_view.png)

In this screen you can see a list, sorted by date, where each line represents a medical evaluation registered for the participant. Each line shows the date and responsible of the evaluation. To see details about the medical evaluation, namely diagnosis and exams, click on the :mag: button.

![Screenshot showing the diagnoses and exams of a medical evaluation](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_medical_evaluation_view_diag_exam.png)

You can click each exam link in order to see exam details, that contains the following information:

* Date;
* Performed in (Place where exam was held in);
* Description;
* CRM (Doctor ID on a Brazilian Regional Council of Medicine);
* Doctor's name; and
* Attachments - files with information about the exam (Results).

![Screenshot showing information about an exam](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_medical_evaluation_view_exam.png)

You can click on the ![download](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/download_icon.png) icon to download the attached file.

#### Creating and Editing Medical Evaluation

Clicking *Edit* button enters the [[edition mode | Participants#creating-and-editing-a-participant]] and allows the creation of a new medical evaluation. Unless for the bottom buttons, the behavior of this edition is the same as [[Viewing Medical Evaluation | Medical-Evaluation#viewing-medical-evaluation]] and it does not allow changing the data. 

![Screenshot showing a list of medical evaluation while in the edit mode](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_medical_evaluation_edit.png)

#### Including a New Diagnosis

You have to have the right [[permissions | Permissions]] to add a new medical evaluation. 

When you click *Add new medical evaluation* button, you'll see the following:

![Screenshot of the screen that allows to include a new diagnosis](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_medical_evaluation_edit_diag_exam.png) 

In order to include a diagnosis, you must type at least three characters of the word and will see a list of possible diagnosis, where you can click the correct link. Or you can type the corresponding CID-10 code and then click on it.

![Screenshot of part of the screen that shows a diagnosis being included](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_medical_evaluation_edit_list_diag.png) 

The more letters you type, the more specific the suggestion list will be.

After selecting one of the suggestions, the diagnosis is shown.

![Screenshot showing information about a medical evaluation with a diagnosis](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_medical_evaluation_edit_choose_diag.png) 

You can include as many diagnoses as necessary.

At this point, the screen provides a chance for:

* [[Including a New Diagnosis | Medical-Evaluation#including-a-new-diagnosis]], as informed above;
* [[Deleting the selected diagnosis | Medical-Evaluation#deleting-the-selected-diagnosis]], by clicking the :x: icon;
* [[Including Diagnosis Details | Medical-Evaluation#including-diagnosis-details]], by clicking the *Details* link; and
* [[Including a New Exam | Medical-Evaluation#including-a-new exam]], by clicking the *Insert exam* button.

#### Deleting the Selected Diagnosis

If you choose to delete a diagnosis, a pop-up will be shown asking your confirmation.

![Screenshot of the pop-up that asks confirmation to exclude a diagnosis](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_medical_evaluation_edit_del_diag.png) 


#### Including Diagnosis Details

Clicking the Details link, a new pop-up window shows up, allowing you to include information in the optional Observation and Date text fields.

![Screenshot of the pop-up window that allows to include details about a diagnosis](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_medical_evaluation_edit_diag_details.png) 

After saving, the provided information is shown in the left side of the diagnosis section.

![Screenshot showing information about a medical evaluation with a diagnosis with details](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_medical_evaluation_show_diag_details.png) 

#### Including a New Exam

Click the *Add new Exam* button to include exam information related to the selected diagnosis, and enter the following information: 

* Date (obligatory);
* Performed in (place where exam was made);
* Description (obligatory);
* CRM (Doctor's ID);
* Doctor's name; and
* Attachments - files with information about the exam (results) (obligatory).

![Screenshot of the screen that allows inclusion of a new exam](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_medical_evaluation_new_exam.png) 

Click on *Choose File* to choose the file with information about the exam. Click on the *Open* button to select the file.

![Screenshot of the pop-up that allow to choose the exam file](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_medical_evaluation_exam_file.png) 

You will see the name of file close to the button. 
![Screenshot of the screen that allows inclusion of a new exam after selection of a file](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_medical_evaluation_exam_file_included.png) 

Click the *Upload* button to include the file as an attachment. A message to confirm the file attachment is presented (in green, on the top right of the screen) and the file will be inserted into the attachment area. You can include as many files as necessary.

![Screenshot showing the success message after inclusion of a new exam file](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_medical_evaluation_exam_file_attached.png) 

Now you can either download the file (by clicking the ![download](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/download_icon.png) icon)  or delete it (by clicking the :x: icon).

You can save exam information by clicking *Save* button.

If you click *Back* button, you will see the attached exam.

![Screenshot showing information about a medical evaluation with a diagnosis with details and a exam]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_medical_evaluation_show_exam.png)

You can include more exams if necessary.

***
It is important to note that, once you click *Finalize evaluation*, you will not to be able to edit information again. So, pay attention to this, and only click that button when you are really sure about the diagnosis and exams you entered.
***