After the installation of both [NES](https://github.com/neuromat/nes/wiki/Installation) and [LimeSurvey](https://github.com/neuromat/nes/wiki/How-to-install-LimeSurvey), there are some specific steps that have to be made before you can use NES and LimeSurvey together, as explained below.

* Change settings_local.py

As explained on [[Local Settings Configuration |Installation#local-settings-file]], the settings_local.py has specific information from LimeSurvey that should already be changed by now.

* Change LimeSurvey settings

Log in as administrator at LimeSurvey/admin page.


Go to LimeSurvey and in `Global Settings` and then `Interfaces` tab:

![LimeSurvey Global Settings](https://raw.githubusercontent.com/neuromat/nes/DEV-0.2.1/resources/global_settings.png)

At the `RPC interface enabled` option, change to `JSON-RPC` and click the `save settings` button.

* Check your integration settings are working

If you already have a questionnaire included in LimeSurvey, you can go to [[Questionnaires]] and see if the questionnaire appears for you at NES.

Remember to verify if conditions presented in [[How to Integrate NES and LimeSurvey Questionnaire]] page are correctly set up.


