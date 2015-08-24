Personal data is the tab where you can view or update participant's basic information, address and telephone numbers.

In this page you will see:
* [[Personal Data Tab | Personal-Data#personal-data-tab]]
    * [[Basic Information | Personal-Data#basic-information]]
    * [[Address | Personal-Data#address]]
    * [[Telephones | Personal-Data#telephones]]
* [[Participant Homonym | Personal-Data#participant-homonym]]

#### Personal Data Tab

You can view the [[Participants]] page to understand how to navigate between tabs.

![Screenshot showing the participant's personal data]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_personal_data.png)

You may delete the participant if you have  the right [[permission | Permissions]]. The *Delete* button will appear in this case (in red, at the bottom of the page), but won't appear if you are at the [[edition mode | Participants#creating-and-editing-a-participant]].

Personal data tab is divided into 3 sections:

* [[Basic Information | Personal-Data#basic-information]]
* [[Address | Personal-Data#address]]
* [[Telephones | Personal-Data#telephones]]

#### Basic Information

In this section, you can visualize/edit participant's basic information:
* Full name (obligatory);
* CPF (not obligatory, but recommended);
* Origin;
* Medical record;
* Date of birth (obligatory);
* Gender (obligatory);
* ID; and
* Marital status.

***
The _Cadastro de Pessoas Físicas_ (CPF) is a number attributed by the Brazilian Federal Revenue to both Brazilians and resident aliens, which is widely used as an identification number in Brazil.
***

CPF is very important to verify [[homonyms|Personal-Data#participant-homonym]]. If you don't fill in this information, a confirmation message will show up, but you can just ignore if it is not an important information for you (click either the *Save* button if you want to continue the saving process without CPF or the *Cancel* button if you prefer go back and inform the CPF number).

![Screenshot of the pop-up that asks you confirmation to save a participant without CPF]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_cpf_not_filled.png)

#### Address 

The address section contains (all information is optional):
* Country;
* Zip code;
* Address;
* Number;
* Complement;
* District;
* City;
* State; and
* E-mail.

![Screenshot of part of the screen that shows the participants' address]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_address.png)

The zip code field has a mask that forces the field to accept only numbers with 8 digits. This is the format used in Brazil. Zip code of future versions will have this mask only if you choose Brazil as the country. If you type a valid Brazilian zip code, the Address, District, and City fields are automatically filled. The State field is automatically filled only if you have previously set Brazil as the country.

#### Telephones

The telephones section contains: 
* Number;
* Type;
* Observation; and
* Delete - it is possible to delete specific telephones.

![Screenshot of part of the screen that shows the participant's phone numbers]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_phone.png)

You have to click the *Save and include more telephones* button ([[only in edition mode|Participants#creating-and-editing-participant]]) if you need more room for entering new telephones. If you want to delete one line of telephone, you may also click this button.

#### Participant Homonym

When creating a new participant, NES verifies for homonyms, which are full name or CPF that has already been registered before in the system.

If this occurs, an warning message is presented:

![Screenshot of the pop-up that alerts for the existence of a homonym]
(https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/participant_homonym.png)

You can either continue inserting a new participant (click *Cancel* button) or click the participant's CPF-name link to view the registered one.