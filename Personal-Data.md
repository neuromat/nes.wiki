Personal data is the tab where you can view or update participant's basic information, address and telephone numbers.

In this page you will see:
* [[Personal Data Tab | Personal-Data#personal-data-tab]]
* [[Participant Homonym | Personal-Data#participant-homonym]]

#### Personal Data Tab

You can view the [[Participants]] page to understand how to navigate between tabs.

![Participant data](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_personal_data.png)

It is possible to view, update, and create new information.

You may also delete the participant if you have  the right [[permission | Permissions]] . The *Delete* button will appear in this case (in red, at the bottom of the page), but won't appear if you are at the [[edition mode | Participants#creating-and-editing-a-participant]].

Personal data tab is divided into 3 sections:

* [[Basic Information | Personal-Data#basic-information]]
* [[Address | Personal-Data#address]]
* [[Telephones | Personal-Data#telephones]]

#### Basic Information

In this section, you can visualize/edit participant's basic information:
* Full name (obligatory)
* CPF (this is not obligatory, but it is nice to have)
* Origin
* Medical record
* Date of birth (obligatory)
* Gender (obligatory)
* RG
* Marital status

CPF is going to be very important to verify [[homonyms|Personal-Data#participant-homonym]]. If you don't fill in this information, a confirmation message will show up, but you can just ignore if it is not an important information for you (click either the *Save* button if you want to continue the saving process without CPF or the *Cancel* button if you prefer go back and edit CPF).

![Participant cpf not filled](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_cpf_not_filled.png)

#### Address 

The address section contains (all information is optional):
* Country
* Zip code
* Address
* Number
* Complement
* District
* City
* State
* E-mail

![Participant Address](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_address.png)

#### Telephones

The telephones section contains: 
* Number
* Type
* Observation 
* Delete - it is possible to delete specific telephones

![Participant Phone](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_phone.png)

You have to click the *Save and include more telephones* button ([[only in edition mode|Participants#creating-and-editing-participant]]) if you need more room for entering new telephones. If you want to delete one line of telephone, you may also click this button.

#### Participant Homonym

When creating a new participant, NES verifies for homonyms, which are full name or CPF that has already been registered before in the system.

If this occurs, an warning message is presented:

![Homonym]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_homonym.png)

You can either continue inserting a new participant (click *Cancel* button) or click the participant's CPF-name link to view the registered one.