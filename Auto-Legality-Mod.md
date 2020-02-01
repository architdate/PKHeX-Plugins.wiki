### Usage:

- **Single Pokémon** : To legalize a single Pokémon set, select the showdown set for that Pokémon, Go to `Tools` then `Auto Legality Mod` and then `Import with Auto-Legality Mod`. This will ask for a confirmation, just like importing a showdown set regularly. Once confirmed, it will generate a legalized Pokémon set for you. There is also a shortcut to do the following: After selecting the showdown set, click `Ctrl + I`

- **Multiple Pokémon** : Copy a team or more of Showdown Pokémon sets. Make sure that your current active box in PKHeX has enough space to accommodate the number of Pokemon selected. 

If you want the Pokémon in the box to be replaced with your new selected sets: Use the shortcut `Ctrl + I` as before. Alternatively you can click `Ctrl` while clicking `Import with Auto-Legality Mod`. A confirmation will NOT be asked in the case of multiple Pokémon, and the first n slots of the currently active box will be filled. (Here n is the number of Pokémon selected/copied in the clipboard).

If you would like the Multiple Pokémon paste to just fill up empty spaces within the box, you can do that too! Just click `Import with Auto-Legality Mod` normally from the `Tools > Auto Legality Mod` menu and it will fill up the empty spaces only and not erase your current Pokémon. No confirmation will be asked for as stated before.

- **Importing from a text file** : You can import Showdown sets stored in a `.txt` file as well. A dialogue box asking for the text file will trigger if there are no contents in the clipboard / if the contents in the clipboard do not correspond to a Showdown Set. Alternatively, you can trigger the dialogue box by clicking `Shift` while clicking `Import with Auto-Legality Mod` or using the shortcut `Ctrl + Shift + I`

### Usage GIF:

![](https://i.imgur.com/p9jPhzy.gif)

### Features (can be toggled via Plugin Settings):

- **Automatic Trainer Data:**  Make a folder called `trainers` in the same directory as PKHeX then drag a pokémon file that includes your TID, SID, Gender, and OT. You can create multiple files for each game’s trainer data. If trainer data is not present for the specific game, it will try it's best to choose from the trainers available to it.

- **Automatic Ribbons:** When importing sets into PKHeX, all available legal Ribbons will be added to said pokemon.

- **Automatic Matching Pokeballs:** A custom pokéball will be applied for each pokémon imported, based on the color data of said pokémon. This will work even on shiny pokemon.

- **Automatic Markings:** Markings will be applied wherever possible for the Pokemon. These markings are based on IVs and do not take hypertraining into account.

