After the installation of both [NES](https://github.com/neuromat/nes/wiki/Installation) and [LimeSurvey](https://github.com/neuromat/nes/wiki/How-to-install-LimeSurvey), there are some specific steps that have to be made before you can use NES and LimeSurvey together, as explained below.

1. Change the settings_local.py file. If you followed the installation steps as described [here](https://github.com/neuromat/nes/wiki/Installation), this file is in `/usr/local/nes-system/nes/patientregistrationsystem/qdc/qdc/settings_local.py`

Open the settings_local.py file and edit the lines about LimeSurvey. You need to use a user with administrative privileges here:

    # LimeSurvey configuration
    LIMESURVEY = { 
        'URL_API': 'http://example.limesurvey.server.com',
        'URL_WEB': 'http://example.limesurvey.server.com',
        'USER': 'limesurvey_admin_user',
        'PASSWORD': 'limesurvey_password'
    }

2. Change LimeSurvey settings

Log in as administrator at LimeSurvey/admin page.

Go to LimeSurvey and in `Global Settings` and then `Interfaces` tab:

![LimeSurvey Global Settings](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/global_settings.png)

At the `RPC interface enabled` option, change to `JSON-RPC` and click the `save settings` button.

3. Check if your integration settings are working

Click on the questionnaires link in the NES system menu, if everything is correct, you can already insert questionnaires, otherwise you will see an alert saying "_LimeSurvey unavailable. System running partially._".

If you already have a questionnaire included in LimeSurvey, you can go to [[Questionnaires]] to see how to use it.

Remember to verify if conditions presented in [[How to Integrate NES and LimeSurvey Questionnaire]] page are correctly set up.


