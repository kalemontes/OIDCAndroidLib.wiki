# Clone

Start by cloning the repo down to your computer

<img src="https://help.github.com/assets/images/help/repository/clone_in_mac.jpg" alt="Git Clone" width="400px"/>

# Set Up

## Create the project 
Create a new AndroidStudio Project and follow the default wizzard.

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample1.PNG" alt="AndroidStudio New Project" width="600px"/>

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample2.PNG" alt="AndroidStudio Wizard Target Devices" width="600px"/>

<img src="https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample3.PNG" alt="AndroidStudio Wizard Start Activity" width="600px"/>

## Set project modules
Open the project modules settings from the contextual menu or using the `Ctrl + Alt + Maj + S` shortcut.

![AndroidStudio Module Settings](https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample4.PNG)

Fist, remove de default app module as we only want the project container settings.

![AndroidStudio Project Structure Properties](https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample5.PNG)

Now we need to import modules from the cloned repo to the current project

![AndroidStudio Wizard New Module](https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample6.PNG)
![AndroidStudio Wizard New Module](https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample7.PNG)

> Repeat these steps for the `oidlib-sample` mobule

Check the oidclib dependencie on the oidlib-sample module

![AndroidStudio Project Structure Dependencies](https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample8.PNG)

Click "OK" and Wait for gradle sync

## Build 
Build and Run, you are ready to go!

![OidcAndroidLib Sample Screeshot](https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample9.png)

# Clean Up

You can safely delete the `app ` directory that was left when removing module from the project as AndroidStudio doesn't delete it for safety.

![Project dir explorer](https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample12.PNG)

Also you can remove the run configuration that was also left when removing module from the project by opening the "Edit Configurations" menu.

![AndroidStudio Edit Configurations](https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample10.PNG)
![AndroidStudio Edit Configurations](https://github.com/kalemontes/OIDCAndroidLib/wiki/images/SetUpSample11.PNG)