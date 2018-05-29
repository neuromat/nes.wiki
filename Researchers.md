If you have the right [[permissions]], NES allows you to register the researchers that are working in your studies. While you are registering the researcher, you can choose whether or not that researcher can access the study at NES. If so, an username, a password and a profile will be required. NES also allows you to register the Institutions involved in your studies. The instructions of these functionalities are presented below.

## List of Researchers and Institutions

To access the list of researchers and institutions registered in the system, click in the _Researchers_ menu item. This screen allows the creation of a new researcher or institution or the visualization of the existing ones.

![Screenshot of list of researchers](https://github.com/neuromat/nes/blob/dev/resources/list_of_researchers.png)

The researchers are organized in a list showing their names, e-mails, institution they belong to and their usernames if they have access to NES (if they don't have the access, the username field is filled with "---").

## Creating and Editing a Resercher

A researcher register contains:

* A first name (obligatory);
* A last name (obligatory);
* An e-mail (obligatory);
* An institution.

If the researcher must have access the system, you have to choose _Yes, a username and password must be configured_ in the _Can this researcher access the system?_ field. The default option to that question is _No_. 

By clicking _Yes, a username and password must be configured_ two sections appear, the first one to configure the username and password and the second one for you to choose the profile for the researcher. See [[Script for creating initial data | script-for-creating-initial-data]] to know the permissions each profile has.

All these fields can be set while creating or updating a researcher. You have always to inform the password twice, and it has to have at least 8 characters, including at least one upper case letter, digit or a special character. An explanation about roles is given in [[Group of users / roles | Permissions#group-of-users--roles]]. Only authorized users can update a researcher (See [[permissions]] for more information).

![Screenshot of create researcher](https://github.com/neuromat/nes/blob/dev/resources/create_researcher.png)

Institution register
--------------------

Each institution have a name, is settled in a country, has an acronym and may have a parent institution. The informations that can be registered in this item are:

* Name: the official name of the institution (obligatory);
* Acronym: the word(s) or name formed as an abbreviation of the institution name (obligatory);
* Country: the country to which the institution belongs (obligatory); and
* Parent: the parent institution to which the institution belongs, if it exists.

![Screenshot of institutions](https://github.com/neuromat/nes/blob/dev/resources/institutions.png)

Logging in and out
------------------
After typing the url of NES, the first screen you see is the log in screen. This allows the system to control the access to the information managed by NES. It is asked for you only your username and password.

![Screenshot of login](https://github.com/neuromat/nes/blob/dev/resources/login.png)

To log out, you have to click in your username at the top-right of the page and choose the _Exit_ option.

![Screenshot of logout](https://github.com/neuromat/nes/blob/dev/resources/logout.png)

Changing the password
---------------------
In the same menu where the option to log out is located, you can access the screen to change your password. You have to inform your current password once and the new password twice. The rules to create the password are the same as indicated in the section about [[Creating and Editing a Researcher | Researchers#creating-and-editing-a-researcher]].

![Screenshot of researchers change password](https://github.com/neuromat/nes/blob/dev/resources/change_password.png)

After confirming, you are redirected to the home screen.

Resetting the password
----------------------

If you forgot your password and no longer can log in, you can reset your password. In the log in screen, click the _Forgot my password_ link. Your registered e-mail will be asked, so that a message can be sent to you with a link that allows you to set up a new password.

![Screenshot of reset email form](https://github.com/neuromat/nes/blob/dev/resources/reset_password_email_form.png)

After typing your e-mail address, you will see a message explaining about the e-mail with instructions on how to proceed. Even if you typed a wrong e-mail address, you will see the same message, however, no e-mail will be sent.

![Screenshot of reset password message](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/reset_password_message.png)

After clicking the link in the e-mail you received, you will see a screen where you will be asked to type your new password twice. Rules to create a password in this screen are more restrictive. The more complex your new password, higher the chances that it gets accepted. A possible password has at least 8 characters, including upper case letters and digits or special characters.

![Screenshot of reset password](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/reset_password.png)

Then, you will see a success screen with a button that takes you back to the log in screen.

![Screenshot of rest password success](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/reset_password_success.png)