## Installing Stable Releases
Stable releases of the mod are posted on GitHub. Stable builds are recommended for most users. To install stable build of PKHeX-Plugins:
1. Download the latest stable PKHeX release from [Project Pokémon](https://projectpokemon.org/home/files/file/1-pkhex/).
1. Download the latest stable PKHeX-Plugins release from the [Releases page](https://github.com/architdate/PKHeX-Plugins/releases). Do not download the source code.  
![](https://user-images.githubusercontent.com/30205550/94995652-35f4bf00-0565-11eb-8717-1bf7cbfd54a8.png)

1. Unzip the PKHeX archive. Put this in a location where you have permissions. Good locations are within your Documents folder or on your Desktop. Do not place this folder in OneDrive or in any system location such as System32.
1. Create a new folder named `plugins` in the same directory as `PKHeX.exe`.  
![](https://user-images.githubusercontent.com/30205550/94995896-e57e6100-0566-11eb-9d99-04ead93a0aa6.gif)

1. **VERY IMPORTANT. DO NOT SKIP THIS STEP.** Right click the PKHeX-Plugins zip file, click "Properties", and select to Unblock.  
![](https://user-images.githubusercontent.com/30205550/94996014-a6044480-0567-11eb-88d4-3e99386961c7.gif)

1. Extract the `dll` files from the PKHeX-Plugins zip file and put them in the `plugins` folder. The `pdb` files can be safely ignored. You can delete the PKHeX-Plugins zip and extracted folder afterwards.  
![](https://user-images.githubusercontent.com/30205550/94996385-098f7180-056a-11eb-94fc-c06d6695bd41.gif)

1. Open PKHeX.exe. The program icon should be blue if you did this correctly. All mod functions and settings should be located in the `Tools > Auto Legality Mod` menu.  
![](https://user-images.githubusercontent.com/30205550/94996441-64c16400-056a-11eb-9c8b-8c4b99808821.gif)

1. You may optionally choose to set up custom Trainer Data. Read below for the instructions.

## Trainer Data
Trainer data (TID, SID, OT, Gender) can be customized with the following steps:
1. Create a `trainers` folder in the same folder as PKHeX.exe.  
![](https://user-images.githubusercontent.com/30205550/94996801-3c3a6980-056c-11eb-887f-c0e511e2b738.gif)
1. Place Pokémon files (e.g. pk8, pk7, etc.) that have the desired trainer data in this folder.
1. Ensure that `Tools > Auto Legality Mod > Plugin Settings > UseTrainerData` is enabled.

Note: Trainer data is game version specific. You will need to add a Pokémon from every game that an encounter might come from.

## Installing Bleeding Edge Releases
**This is for testing new features only. NOT RECOMMENDED FOR GENERAL USE. DO NOT PROCEED UNLESS YOU ARE WILLING TO ACCEPT ERRORS.** Revert to stable builds if problems arise.
1. To test PKHeX-Plugins on the latest commit, you must build the plugins yourself. If you do not know how to do this, this is likely not the release for you.
1. Bleeding Edge PKHeX-Plugins should be paired with the [Development Build](https://projectpokemon.org/home/files/file/2445-pkhex-development-build/) of PKHeX.