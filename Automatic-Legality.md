## Introduction
Auto Legality is the core feature of this mod. It automatically creates and legalizes a Pokémon based on valid Pokémon Showdown sets which can be made on [Pokémon Showdown's website](https://play.pokemonshowdown.com/teambuilder). 

All values of the Showdown set must be legal for the mod to find a compatible encounter from a Pokémon game. Once an encounter is identified, extra data is added to the provided Showdown Set's data to create a complete, legal Pokémon.

A Pokémon's trainer details (OT and TID) can be pulled from a directory of trainer data.

## Trainer Data
Trainer data (TID, SID, OT, Gender) can be customized with the following steps:
1. Create a `trainers` folder in the same folder as PKHeX.exe.  
![](https://user-images.githubusercontent.com/30205550/94995832-7ef94300-0566-11eb-85a9-eb324f8d2cf6.gif)
1. Place Pokémon files (e.g. pk8, pk7, etc.) that have the desired trainer data in this folder.
1. Ensure that `Tools > Auto Legality Mod > Plugin Settings > UseTrainerData` is enabled.

Note: Trainer data is game version specific. You will need to add a Pokémon from every game that an encounter might come from.

## Generating
* Friendship is set to 0 for Frustration and otherwise 255 for Return to maximize base power of these moves.
* Stat Markings are automatically assigned based on the IVs. This can be disabled under `Tools > Auto Legality Mod > Plugin Settings > UseCompetitiveMarkings`.
* Female gender is assigned by default unless specified in the Showdown set. This is to reduce the likelihood of being affected by Pokémon who carry Attract as there is a higher female ratio statistically.
* IV's are intelligently Hyper-Trained. Attack and Speed IVs originally designated as 0 IV or 1 IV are not Hyper-Trained since it is common for competitive Pokémon to minimize Attack or Speed.
* Previous Generation of Pokémon (Gen 3, Gen 4 and Gen 5) automatically receive PID/IV combos that are compatible with their Nature and Hidden Power. The IVs are then Hyper-Trained automatically if appropriate. Note that if the set specifies 0 or 1 Attack or Speed IVs, the need to respect PID/IV for legality means that these values may not be as low as desired, but they will not be Hyper-Trained to be higher.
* The priority of games for which the mod searches for encounters is from newest to oldest. This can be changed under the plugin settings.