## Introduction
Auto Legality is the core feature of this mod. The agenda of this feature is to make genning as easy as possible for the layman user by automatically legalizing any sort of Pokémon Showdown set which can be made easily on [this website](https://play.pokemonshowdown.com/teambuilder). A further detailed explanation of the features is given below.

### Usage:

- **Single Pokémon** : To legalize a single Pokémon set, select the showdown set for that Pokémon, Go to `Tools` then `Auto Legality Mod` and then `Import with Auto-Legality Mod`. This will ask for a confirmation, just like importing a showdown set regularly. Once confirmed, it will generate a legalized Pokémon set for you. There is also a shortcut to do the following: After selecting the showdown set, click `Ctrl + I`

- **Multiple Pokémon** : Copy a team or more of Showdown Pokémon sets. Make sure that your current active box in PKHeX has enough space to accommodate the number of Pokemon selected. 

Now if you want the Pokémon in the box to be replaced with your new selected sets: Use the shortcut `Ctrl + I` as before. Alternatively you can click `Ctrl` while clicking `Import with Auto-Legality Mod`. A confirmation will NOT be asked in the case of multiple Pokémon, and the first n slots of the currently active box will be filled. (Here n is the number of Pokémon selected/copied in the clipboard)

However if you would like the Multiple Pokémon paste to just fill up empty spaces within the box, you can do that too! Just click `Import with Auto-Legality Mod` normally from the `Tools > Auto Legality Mod` menu and it will fill up the empty spaces only and not erase your current Pokémon. No confirmation will be asked for as stated before.

- **Importing from a text file** : You can import Showdown sets stored in a `.txt` file as well. A dialogue box asking for the text file will trigger if there are no contents in the clipboard / if the contents in the clipboard do not correspond to a Showdown Set. Alternatively, you can trigger the dialogue box by clicking `Shift` while clicking `Import with Auto-Legality Mod` or using the shortcut `Ctrl + Shift + I`

### Function List:

- All Pokemon sets are legalized automatically from any game (at least I am unaware of any that are not legalized)
- A Pokémon's Trainer details can be pulled from a valid pool of trainer data. Refer to the `Trainer Data` section for more details.
- Happiness is dynamically allocated to 0 in case of Frustration and 255 in case of Return for maximum base power of the respective moves.
- The Marking is automatically done. Markings are based on IV spreads (Also now implemented in PKHeX base code)
- Female gender is assigned by default unless specified in the Showdown Set to have the least maximum likelihood of being attracted by Pokémon who carry attract (higher female ratio statistically)
- IV's are smartly Hyper Trained: 0 IV and 1 IV stats are not Hyper Trained because of intentional IVing.
- Previous Generation of Pokémon (Gen 3, Gen 4 and Gen 5) automatically get PIDIV combos assigned to them to satisfy their nature and their hidden power. The IVs are then Hyper Trained automatically (if appropriate).
- The priority of the games used for legality is in the descending order in which games are released.

## Trainer Data

### Introduction to this feature:

This is an optional `trainers` folder that is to be kept in the same directory as the PKHeX executable. To add to the trainer database, export a PKM that originated from that trainer and put it in the `trainers` folder. When a new Pokémon is generated, the database will retrieve a possible trainer and apply all trainer properties as if the new Pokémon was legally obtained by that trainer.