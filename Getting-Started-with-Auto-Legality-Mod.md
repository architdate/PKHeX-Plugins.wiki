This guide demonstrates the simplest ways to use Auto Legality Mod (ALM) to generate legal Pokémon using Showdown sets. Showdown sets are used by [Pokémon Showdown](https://pokemonshowdown.com/) to communicate basic competitive information about a Pokémon.

## Creating Showdown Sets
Showdown sets are the easiest method to use ALM. It is highly recommended that you learn to create a Showdown set.
1. Navigate to the [Pokémon Showdown Teambuilder page](https://pokemonshowdown.com/).  
![](https://user-images.githubusercontent.com/30205550/95660649-e6773b80-0aee-11eb-9124-9bbf27054b06.png)

1. Create a "New Team" and set the format to "Ubers".  
![image](https://user-images.githubusercontent.com/30205550/95660691-21796f00-0aef-11eb-9c3c-a2bec6ccfa39.png)

1. Click on "Add Pokémon" and start building your sets.  Click on "Validate" afterwards to ensure that your Pokémon are legal.
![image](https://user-images.githubusercontent.com/30205550/95660762-8f259b00-0aef-11eb-8930-79893bc18ffd.png)

1. Click on "Import/Export" and copy the sets you want to import into ALM.  
![image](https://user-images.githubusercontent.com/30205550/95660770-acf30000-0aef-11eb-9121-5e285283f7f6.png)

## Importing Showdown Sets
There are several ways to import a Showdown set into ALM. If you are importing only one Pokémon, it will be added to the active Pokémon panel on the left. If you are importing multiple sets at once, they will be added to the active box.
1. **Import with Auto Legality Mod**: Click on `Tools > Auto Legality Mod > Import with Auto-Legality Mod`. You can import multiple sets at once if they are all copied to clipboard. As you can see in the image below, `Ctrl + I` is a shortcut.  .

    ![almusage](https://user-images.githubusercontent.com/30205550/95661107-3dcadb00-0af2-11eb-8208-f62bf4404d35.gif)
1. **Import from File**: If you do not have anything copied to clipboard, using either of the above methods will ask you to select a file from your computer. This file should be a text file listing multiple consecutive sets. You can also trigger this by holding `Shift` while clicking `Import with Auto-Legality Mod`.
1. **Import from URL**: To generate Pokémon from a PokePaste or Pastebin URL, copy the URL to clipboard and use `Tools > Auto Legality Mod > Gen from URL` instead.

## Legalize Active Pokémon / Legalize Active Box
This option is more difficult to use than Importing Showdown Sets. It looks at the basic information entered for the active Pokémon in the left sidebar and then fills in extra information to make it legal.  This option can be found via `Tools > Auto Legality Mod > Legalize Active Pokémon`. The characteristics that must be legal before you start are the same as those for Importing Showdown Sets.  
- Holding `Ctrl` while clicking this option will try to legalize everything in the active box.
- Holding `Ctrl + Shift` while clicking this option will try to legalize all boxes.

### Features (can be toggled via Plugin Settings):

- **Automatic Trainer Data:**  Make a folder called `trainers` in the same directory as PKHeX then drag a pokémon file that includes your TID, SID, Gender, and OT. You can create multiple files for each game’s trainer data. If trainer data is not present for the specific game, it will try it's best to choose from the trainers available to it.

- **Automatic Ribbons:** When importing sets into PKHeX, all available legal Ribbons will be added to said pokemon.

- **Automatic Matching Pokeballs:** A custom pokéball will be applied for each pokémon imported, based on the color data of said pokémon. This will work even on shiny pokemon.

- **Automatic Markings:** Markings will be applied wherever possible for the Pokemon. These markings are based on IVs and do not take hypertraining into account.

