# Running (Not Contributing) Instructions:
## Download the GitHub Repository
* For the purpose of running the ChemVR environment, install the ZIP. For contributers, clone the repository into your intended directory via the command line and “git clone” or via GitHub Desktop.

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/downloadZIP.png)

* Select the zipped folder and then click “Extract all.” Extract to whatever folder you would like.

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/extract_all.png)

## Verify Unity Hub Dependencies
Note: You should install Unity Hub if you do not have it.
* To run the project, you need to have Unity 2022.3.21f1 installed, and the modules Android, UWP, and Windows. This is what it will look like if you have everything you require installed.

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/installs.png)

* To add these modules if you are missing them, select the cogwheel and click “Add modules.” You should be able to find the modules in the list and add them from there.
* Below shows the modules you are looking for.

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/android_build_support.png)
![](https://github.com/MEC402/ChemVR/blob/main/screenshots/universal_WebGL.png)

* Once you’ve checked the boxes next to these modules, simply select the blue install button.
## Create the Unity Environment
In Unity Hub, select “Add”

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/add_project.png)

* Navigate to the folder you extracted in the last step, and select the folder. Note that in the below screenshot, the folder was extracted into a duplicate folder-name, so the directory is Downloads/ChemVR-main/ChemVR-main

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/open_project.png)

* After the project is created, it should open automatically. 

## Navigate to the Scene
* When you open the Project, you will likely see what is pictured below. To find the scene to open, in the bottom left of the screen, you will see two tabs, Project and Console. 

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/navigate_to_scenes.png)

* Select Project
* Double-click into Assets
* Double-click into Scenes
* Double-click LabScene_Base or Main_LabScene, whichever is in your Scenes.

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/open_correct_scene.png)

Now that you have the scene open, you should be able to test the scene on your PC by just clicking the Play button at the top of the page!

![](https://www.boisestate.edu/housing-apartments/apartments-availability/)

## Building the Scene
* In the top left corner, select File, then select Build Settings. 

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/build_settings.png)

* At the top of the Build Settings window, select Add Open Scenes(1), and then verify that the box next to the scene you opened earlier is checked(2).

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/add_open_scenes.png)

* In the Platform Section, select the platform you would like to build for.
* Choose either 
> * Windows, Mac, Linux (to build for your OC), or 
> * Andoid (to build for the Meta Quest 2)
*  Then, select “Switch Platform”.

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/switch_platform.png)

Note: If you are building for a PC, you can just select Build from here, name your .exe, and then run it on your computer after it’s done building. The following instructions assume you are building for Android, specifically for the Meta Quest 2.
## Create a Keystore
* Notice: if you are contributing to this project, particularly to publish a build for AppLab, you must use a specific keystore shared amongst contributors. Ask for it if you need it.
* After switching platforms, select Player Settings at the bottom left of the window.

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/player_settings.png)

* The Project Settings window should open, with the Player tab selected on the left.
* Select the Android tab to view Settings for Android.
* Expand Publishing Settings 

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/publishing_settings.png)

* Select Keystore Manager

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/keystore_manager.png)

* In the Keystore Manager, select the dropdown with the text Keystore…
* Select Create New
* Select Anywhere…
* Navigate to a directory you would like it to be located, and name your keystore.

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/create_new_keystore.png)

* This will prompt you to enter a password for your keystore, a Project key alias, and then a password for your alias. Keep track of these passwords for later! It saves you some time.
* Select Add Key, and then close the Project Settings Window.

## Build Project APK
* Plug your Meta Quest 2 headset into your computer. Make sure that your headset is also set up and connected to the internet, preferably the same internet that your mobile device with the Meta Quest app is connected to (the headset setup requires you to download this app). 
* Activate your headset in some way, like turning it on.
* On your phone, select the headset you are using, navigate to Headset Settings, and then select either Debug mode or Developer mode. Toggle it on.
* Go back to the Build Settings window
* Set Texture Compression to ETC2
* Set ETC2 Fallback to 32-bit
* Select the Run Device drop-down, and find Oculus Quest 2.
* Finally, just select Build, choose a folder for your apk to reside, name the build, and select Save.

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/build_apk.png)

## Upload APK to Quest 2 Headset
* Open the SideQuest App on your PC. The top left corner should be green and say connected.

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/sidequest.png)

* Select the Dropbox icon from the bar at the top

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/dropbox.png)

* Locate the apk you build previously, select it and select Open.
* You can then select the icon below to see when the upload onto your quest completes.

![](https://github.com/MEC402/ChemVR/blob/main/screenshots/downloads.png)

* Once the upload has been completed, put on your headset.
* Go to apps, and at the top, you should see a dropdown.
* Select the dropdown, and click Unknown Sources
* You should see the application you’ve just downloaded here. You might not recognize the name if default settings were left on. It might include the text com.DefaultCompany.

## What Happens if I Lost my Keystore Passwords?
