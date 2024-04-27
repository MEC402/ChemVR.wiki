Follow the instructions from [Running The ChemVR Repo for PC or Oculus](https://github.com/MEC402/ChemVR/wiki/Running-The-ChemVR-Repo-for-PC-or-Oculus) to build an APK for the Quest (Android settings) however, instead of following the instructions to create a new keystore, follow the instructions below to use an existing keystore.
## Use Contributor Keystore
In the player page of the Project Settings window, under Publishing Settings, then under Project KeyStore, click "Select..." and then Browse. 
### Image here (select_browse)
Navigate to the file labeled _____.keystore that you were given to contribute to the project, select it, and click "Open"
Fill in the Keystore password, select the only Alias, and provide the Alias' password.
### Image here (keystore_passwords)
## Increment the Bundle Version Code
In the Player page of the Project Settings window, under Other Settings, and then under Identification, increment the Bundle Version Code to one greater than the value of the last upload on the meta developer app. 
### Image here (bundle_version_code)
It is advisable to also increment the Version code here and at the top of the Player page of Project Settings, either by .1 or up to the nearest whole number depending on the level of change in the build.
### Image here (identification_version, player_version)
Then follow the rest of the instructions to build the APK.
## Upload the APK
At the top of the Unity window, navigate to the Oculus menu button. Select Tools, and the Oculus Platform Tool.
### Image here (oculus_platform_tool)
In the following window, you will see the following prompts. 
### Image here (ovr_platform_tool)
Follow the instructions below to fill these out:
> * Oculus Application ID - you will find this under the API section of the Meta Developer app, labeled App ID.
> ### Image here (app_ID)
> * Oculus App Token - you will find this under the API section of the Meta Developer app, labeled App Secret.
> ### Image here (app_secret)
> * Release Channel - This is something like Alpha / Beta / Release. For our purposes, you can start with Alpha whenever uploading a new APK.
> * Release Note - Leave a short note describing the APK / or why it is different from the previous APK
> * Build APK File Path - Select "Choose" and navigate to the APK that you just built. Select it, and press "Open".
> De-select the two checkboxes "Upload Debug Symbols" and "Run OVR Lint".
## Upload the APK!
Select Upload
## Check Upload on Meta Developer App
You will see that your build was successful in the window, but to see it from the Meta Developer app, select the application, and look under Distribution - Builds. The build code will match the build code used on the upload.
### Image Here (distribution_builds)