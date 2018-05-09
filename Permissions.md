NES determines what you are allowed to do in it by looking at the permissions you have. This page is divided in 2 sections:
* [[List of permissions used by NES | Permissions#list-of-permissions-used-by-nes]]
* [[Group of Users / Roles | Permissions#group-of-users--roles]]

#### List of permissions used by NES
A permission is a binary (yes/no) flag designating whether you may perform a certain task. Here is the list of permissions that NES checks while you use the system:

* _Add user_
* _Change user_
* _Delete user_
* _Add participant_
* _Change participant_
* _View participant_
* _Delete participant_
* _Export participant_
* _View sensitive participant data_
* _Add medical record data_
* _View medical record data_
* _Export medical record data_
* _Add questionnaires_
* _Change questionnaires_
* _View lists of questionnaires_
* _Delete questionnaires_
* _Add questionnaire response_
* _Change questionnaire response_
* _View questionnaire response_
* _Delete questionnaire response_
* _Export questionnaire response_
* _Add research project_
* _Change research project_
* _View research project_
* _Delete research project_
* _Add experiment_
* _Change experiment_
* _Delete experiment_
* _Change research project created by others_
* _Register equipment_

#### Group of Users / Roles
To easily apply permissions to more than one user, the administrator of NES can create groups of users. Using groups, instead of applying individual permissions directly to users, the administrator applies permissions to groups and include users in one or more groups. This way, if the group has a certain permission and a user is in this group, he or she will also have this permission.

In NES, we treat groups of users as roles. Thus, although you may be in more than one group (have more than one role), usually the permissions of a single role will be exactly what you need. The roles we suggest for NES are _Administrator_, _Attendant_, _Physiotherapist_, _Doctor_, _Junior researcher_, and _Senior researcher_. See [[Script for Creating Initial Data]] to know the permissions each role has. However, using the [[administration interface]], the administrator may change the list of roles and the permissions for each role to best suit the needs of the hospital or the research institution.