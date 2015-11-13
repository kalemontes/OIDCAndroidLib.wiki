# Clone

Start by cloning the repo down to your computer

<img src="https://help.github.com/assets/images/help/repository/remotes-url.png" alt="Git Clone" width="300px"/>

# Set Up

## Create the project 
Create a new AndroidStudio Project and follow the default wizzard.

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample1.PNG" alt="AndroidStudio New Project" width="600px"/>

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample2.PNG" alt="AndroidStudio Wizard Target Devices" width="600px"/>

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample3.PNG" alt="AndroidStudio Wizard Start Activity" width="600px"/>

## Set project modules
I think that the easiest way to set the modules is by moving the cloned repo to the project location. You can also start by creating the project then cloning directly to the project location.

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample4_1.PNG" alt="Project Directory Structure showing the moved repo" width="200px"/>

Next, open the project modules settings from the contextual menu or using the `Ctrl + Alt + Maj + S` shortcut.

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample4.PNG" alt="AndroidStudio Module Settings" width="600px"/>

Remove de default app module as we only want the project container settings.

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample5.PNG" alt="AndroidStudio Project Structure Properties" width="600px"/>

Now we need to import modules from the cloned repo to the current project

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample6.PNG" alt=AndroidStudio Wizard New Module" width="600px"/>
<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample7.PNG" alt="AndroidStudio Wizard New Module" width="600px"/>

> Repeat these steps for the `oidlib-sample` mobule

Check the oidclib dependencie on the oidlib-sample module

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample8.PNG" alt="AndroidStudio Project Structure Dependencies" width="600px"/>

Click "OK" and Wait for gradle sync

Your settings.gradle should look like 

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample8_1.PNG" alt="Generated settings.gradle file" width="600px"/>

## Build 
Build and Run, you are ready to go!

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample9.png" alt="OidcAndroidLib Sample Screeshot" width="300px"/>

# Clean Up

You can safely delete the `app ` directory that was left when removing module from the project as AndroidStudio doesn't delete it for safety.

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample12.PNG" alt="Project dir explorer" width="200px"/>

Also you can remove the run configuration that was also left when removing module from the project by opening the "Edit Configurations" menu.

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample10.PNG" alt="AndroidStudio Edit Configurations" width="600px"/>
<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample11.PNG" alt="AndroidStudio Edit Configurations" width="600px"/>