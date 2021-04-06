Once you have completed the [Basic Installation](https://github.com/architdate/PKHeX-Plugins/wiki/Installing-PKHeX-Plugins), you can optionally choose to set custom Trainer Data. This data is used when Auto-Legality Mod legalizes or imports sets and does not affect base PKHeX behavior.

## Overview and Setup  
Trainer data (TID, SID, OT, Gender) can be customized with the following steps:
1. Create a `trainers` folder in the same folder as PKHeX.exe.  
![](https://user-images.githubusercontent.com/30205550/94996801-3c3a6980-056c-11eb-887f-c0e511e2b738.gif)
1. Either create a Pokémon in PKHeX or use existing Pokémon files from every game of interest. See the Further Notes section below for how the mod selects trainer data to use.
   - If you are editing a Pokémon from scratch, change the `Origin Game` on the `Met` tab to the game you want custom Trainer Data for and edit in your desired trainer details. The Pokémon does not need to be legal. It does not need to be from the original generation.
1. Save the Pokémon file in the `trainers` folder. It should end in an extension like `.pk8`, `.pk7`, `.xk3`, etc.
1. You can continue to add Pokémon for each game version where you want custom trainer data.
1. Ensure that `Tools > Auto Legality Mod > Plugin Settings > UseTrainerData` is enabled.
1. Restart PKHeX.exe
1. The mod will now use the trainer data from `trainers` folder **if it exists for that specific origin game**.

### Further Notes  
Trainer data is game version specific. **You must add Pokémon from every game where you want custom trainer data.** Otherwise, the mod will follow these rules:
- If multiple trainer details exist for the same game, the mod will randomly choose one of the available details.
- If there is no trainer data for the origin game, it will attempt to use the trainer data from a game in the same generation as the origin game.
- If there is no trainer data in the same generation as the origin game, it will attempt to use a random trainer data from any generation.
- If none of the above apply, no trainer data will be used, and you will get default PKHeX trainer data!

Your `trainers` folder should only contain Pokemon files. An example `trainers` folder is shown here!
![trainers folder](https://i.imgur.com/A4sl7Hd.png)