### Trainer Data:  

**Overview and Setup:**  
This feature lets you add your own trainer data to the Pokemon generated through this mod instead of the default trainer details.
- First, create a new folder called `trainers` in the same directory as `PKHeX.exe`.
- Create a Pokemon manually on PKHeX from a specific game, and give it your desired trainer details.
- Save this Pokemon in the `trainers` folder.
- You can save multiple pokemon in this folder from different games.
- Restart PKHeX.exe
- The mod will now use the trainer data from `trainers` folder **if it exists for that specific origin game**.

**Further Notes:**
- If multiple trainer details exist for the same game, the mod will randomly choose one of the available details.
- If there is no trainer data for the origin game of the Pokemon that was genned, it will attempt to use the trainer data from a game in the same generation as the origin game.
- If there is no trainer data for the generation of the Pokemon that was genned, it will attempt to use a random trainer data from any generation if available.
- If none of the above apply, there will be no trainer data used!

Your `trainers` folder should only contain Pokemon files. An example `trainers` folder is shown here!
![trainers folder](https://i.imgur.com/A4sl7Hd.png)