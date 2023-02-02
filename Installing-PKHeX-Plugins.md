## Installing Stable Releases
Stable builds are recommended for the vast majority of users. They are are posted on GitHub. Please note that you must install the correct stable release of PKHeX-Plugins for each stable version of PKHeX. Mismatched plugins will not work.

To update, simply redo the installation in a new, empty folder. Move the ``trainers`` folder along with any other folders from your PKHeX installation from your old PKHeX directory and discard the rest.

### Automatic Installation (only if latest release matches latest PKHeX)  
This installation method simply requires you to download an exe and run it.  
- If you still cannot get this to work or if both latest versions are not the same, follow the [Manual Installation](https://github.com/architdate/PKHeX-Plugins/wiki/Installing-PKHeX-Plugins/_edit#manual-installation).  
- If PKHeX-Plugins is not yet available, [install an older release](https://github.com/architdate/PKHeX-Plugins/wiki/Installing-PKHeX-Plugins#installing-older-releases-or-if-automatic-installation-does-not-work).  

1. Download the `almsetup_stable.exe` executable from the [Releases page](https://github.com/architdate/PKHeX-Plugins/releases). Do not download the source code.  
   ![](https://user-images.githubusercontent.com/30205550/95658946-a3fc3180-0ae3-11eb-9d92-194effaf8712.png)  

1. Put `almsetup_stable.exe` in a clean, empty folder. Be sure that you are in a location where you have permissions. Good locations are within your Documents folder or on your Desktop. Do not place this folder in OneDrive or in any system location such as System32.
1. **Warning**: The next step will close all open PKHeX windows. Save your progress before continuing.
1. Double-click `almsetup_stable.exe`. Allow the program to run.
1. This should install stable PKHeX-Plugins properly and complete all other tasks required.

### Installing Older Releases (or if automatic installation does not work)  
PKHeX-Plugins only works with the matching version of PKHeX. This is how you can check that the versions are the same.
1. Go to the PKHeX-Plugins [Releases](https://github.com/architdate/PKHeX-Plugins/releases) page and find the release you want to install. The red box highlights the version. Download the `PKHeX-Plugins.zip` file.
    ![image](https://user-images.githubusercontent.com/30205550/216202504-930626f0-7572-4ea3-8b38-ad065d383c60.png)  
2. Go to the PKHeX [Download](https://projectpokemon.org/home/files/file/1-pkhex/) page and find the matching version from the drop-down. Click to change to that version and then download it.
    ![image](https://user-images.githubusercontent.com/30205550/216204626-edc79fe9-b05f-4757-ae3f-ced816a3f354.png)  

3. Follow the [Manual Installation](https://github.com/architdate/PKHeX-Plugins/wiki/Installing-PKHeX-Plugins#manual-installation) guide (every single step, including UNBLOCKING THE PLUGINS).

### Manual Installation  
These are the installation instructions for manually installing the plugins.  
1. Download the latest stable PKHeX release from [Project Pokémon](https://projectpokemon.org/home/files/file/1-pkhex/).
1. Download the latest stable PKHeX-Plugins release from the [Releases page](https://github.com/architdate/PKHeX-Plugins/releases). Do not download the source code.  
![](https://user-images.githubusercontent.com/30205550/94995652-35f4bf00-0565-11eb-8717-1bf7cbfd54a8.png)

1. Right-click and extract the PKHeX archive to a location where you have permissions. Good locations are within your Documents folder or on your Desktop. Do not place this folder in any folder named "OneDrive" or in any system location such as System32.
1. Create a new folder named `plugins` in the same directory as `PKHeX.exe`.  
![](https://user-images.githubusercontent.com/30205550/94995896-e57e6100-0566-11eb-9d99-04ead93a0aa6.gif)

1. **VERY IMPORTANT. DO NOT SKIP THIS STEP.** Right click the PKHeX-Plugins zip file, click "Properties", and select to Unblock.  
![](https://user-images.githubusercontent.com/30205550/94996014-a6044480-0567-11eb-88d4-3e99386961c7.gif)

    Because this is the reason most people fail to install the plugins:  
    **MAKE SURE TO UNBLOCK THE PLUGINS.**  
    **MAKE SURE TO UNBLOCK THE PLUGINS.**  
    **MAKE SURE TO UNBLOCK THE PLUGINS.**  
    **MAKE SURE TO UNBLOCK THE PLUGINS.**  
    **MAKE SURE TO UNBLOCK THE PLUGINS.**  

1. Extract the `dll` files from the PKHeX-Plugins zip file and put them in the `plugins` folder. The `pdb` files can be safely ignored. You can delete the PKHeX-Plugins zip and extracted folder afterwards.  
![](https://user-images.githubusercontent.com/30205550/94996385-098f7180-056a-11eb-94fc-c06d6695bd41.gif)

1. Open PKHeX.exe. The program icon should be blue if you did this correctly. All mod functions and settings should be located in the `Tools > Auto-Legality Mod` menu.  
![](https://user-images.githubusercontent.com/30205550/94996441-64c16400-056a-11eb-9c8b-8c4b99808821.gif)

1. You may optionally choose to set up custom [Trainer Data](https://github.com/architdate/PKHeX-Plugins/wiki/Trainer-Data).

# Installing Bleeding Edge Releases
**This is for testing new features only. NOT RECOMMENDED FOR GENERAL USE. DO NOT PROCEED UNLESS YOU ARE WILLING TO ACCEPT ERRORS.** Revert to stable builds if problems arise.
1. To test PKHeX-Plugins on the latest commit, you must build the plugins yourself. If you do not know how to do this, this is likely not the release for you.
1. Bleeding Edge PKHeX-Plugins should be paired with the [Development Build](https://projectpokemon.org/home/files/file/2445-pkhex-development-build/) of PKHeX.

# Updating PKHeX-Plugins  
Follow any of the methods for installing. If you have problems using your original directory, start over with the steps below in a new, clean folder. Reusing old files can cause conflicts.