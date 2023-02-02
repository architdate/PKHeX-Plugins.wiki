This guide demonstrates the simplest ways to use Auto-Legality Mod (ALM) to generate legal Pokémon using Showdown sets. Showdown sets are used by [Pokémon Showdown](https://pokemonshowdown.com/) to communicate basic competitive information about a Pokémon.

## Creating Showdown Sets
Showdown sets are the easiest method to use ALM. It is highly recommended that you learn to create a Showdown set.

Since Legends: Arceus is not supported on Showdown, you will have to adapt a set from the other formats. You can use `Alpha: Yes` to request that a Pokémon be generated as an alpha.  

1. Navigate to the [Pokémon Showdown Teambuilder page](https://play.pokemonshowdown.com/teambuilder).  
![](https://user-images.githubusercontent.com/30205550/95660649-e6773b80-0aee-11eb-9124-9bbf27054b06.png)

1. Create a "New Team" and set the format to "Ubers" or "Anything Goes".  
![image](https://user-images.githubusercontent.com/30205550/95660691-21796f00-0aef-11eb-9c3c-a2bec6ccfa39.png)

1. Click on "Add Pokémon" and start building your sets.  Click on "Validate" afterwards to ensure that your Pokémon are legal.
![image](https://user-images.githubusercontent.com/30205550/95660762-8f259b00-0aef-11eb-8930-79893bc18ffd.png)

1. Click on "Import/Export" and copy the sets you want to import into ALM.  
![image](https://user-images.githubusercontent.com/30205550/95660770-acf30000-0aef-11eb-9121-5e285283f7f6.png)

## Importing Showdown Sets
There are several ways to import a Showdown set into ALM. If you are importing only one Pokémon, it will be added to the active Pokémon panel on the left. If you are importing multiple sets at once, they will be added to the active box.
1. **Import with Auto-Legality Mod**: Click on `Tools > Auto-Legality Mod > Import with Auto-Legality Mod`. You can import multiple sets at once if they are all copied to clipboard. As you can see in the image below, `Ctrl + I` is a shortcut.

    ![almusage](https://user-images.githubusercontent.com/30205550/95661107-3dcadb00-0af2-11eb-8208-f62bf4404d35.gif)
1. **Import from File**: If you do not have anything copied to clipboard, trying to import with Auto-Legality Mod will ask you to select a file from your computer. This file should be a text file listing multiple consecutive sets. You can also trigger this by holding `Shift` while clicking `Import with Auto-Legality Mod`.
1. **Import from URL**: To generate Pokémon from a PokePaste or Pastebin URL, copy the URL to clipboard and use `Tools > Auto-Legality Mod > Generate from URL` instead.

## Legalize Active Pokémon / Legalize Active Box / Legalize All Boxes
This option is more difficult to use than Importing Showdown Sets. It looks at the basic information entered for the active Pokémon in the left sidebar and then fills in extra information to make it legal.  This option can be found via `Tools > Auto-Legality Mod > Legalize Active Pokémon`. The characteristics that must be legal before you start are the same as those for Importing Showdown Sets.  
- Holding `Ctrl` while clicking this option will try to legalize everything in the active box.
- Holding `Ctrl + Shift` while clicking this option will try to legalize all boxes.

## My set is still not working!    
If your set is legal on Pokémon Showdown and still does not import, visit the [Troubleshooting](https://github.com/architdate/PKHeX-Plugins/wiki/FAQ-and-Troubleshooting#troubleshooting) section to learn how to get more help.