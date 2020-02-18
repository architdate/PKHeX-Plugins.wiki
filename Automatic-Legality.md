## Introduction
Auto Legality is the core feature of this mod. The agenda of this feature is to make editing a Pokémon as easy as possible by automatically legalizing Pokémon Showdown sets which can be made easily on [Pokémon Showdown's website](https://play.pokemonshowdown.com/teambuilder).

All Pokemon sets are legalized automatically by regenerating a compatible encounter from any game, then applying the Showdown Set's data along with other minor value updates.

A Pokémon's Trainer details can be pulled from a valid pool of trainer data. Refer to the `Trainer Data` section for more details.

## Trainer Data
When generating a Pokémon, the program will look for a possible Trainer that can legally obtain the encounter and apply the matched Trainer's data (TID/SID/OT/Gender, etc) to the resulting Pokémon. To provide trainer data to the program's search database, create a `trainers` folder in the same directory as the PKHeX executable. To add to the trainer database, export a PKM that originated from that trainer and put it in the `trainers` folder.

Note: Trainer data is version specific. Due to how the encounters are generated, it is suggested to have trainer data for each version your generated encounters may originate from.

## Generating
* Friendship is dynamically allocated to 0 in case of Frustration and 255 in case of Return for maximum base power of the respective moves.
* Stat Markings are automatically assigned. Markings are set based on the current IV spread; this mod's marking logic differs from PKHeX's base logic.
* Female gender is assigned by default unless specified in the Showdown Set to have the least maximum likelihood of being attracted by Pokémon who carry attract (higher female ratio statistically)
* IV's are smartly Hyper Trained: 0 IV and 1 IV stats are not Hyper Trained because of intentional IVing.
* Previous Generation of Pokémon (Gen 3, Gen 4 and Gen 5) automatically receive PID/IV combos assigned to them to satisfy their nature and their hidden power. The IVs are then Hyper Trained automatically (if appropriate).
* The priority of the games used for legality is in the descending order in which games are released.