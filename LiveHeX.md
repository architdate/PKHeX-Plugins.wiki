LiveHeX is a plugin that lets you remotely connect to your switch to mirror the Box of your game and gen Pokemon in real time. When in this mode, setting a Pokemon to the box will directly inject it into your switch. Browsing through the boxes on PKHeX will be exactly like browsing through the boxes on your switch.

### Requirements:

LiveHeX needs the [sys-botbase](https://github.com/olliz0r/sys-botbase) sysmodule made by [olliz0r](https://github.com/olliz0r).

It also needs you to be connected to some network so that the PC can communicate with the switch wirelessly.

### LiveHeX UI:
![](https://user-images.githubusercontent.com/30205550/83700141-a4cc0680-a5cb-11ea-857f-6f3eaab1727f.png)

The box at the top is where you enter your IP address. The port for sys-botbase should always be 6000. However, editing is allowed in case the port is changed in the future.

**Read on Change Box:** Reads the box from the switch when you change boxes in PKHeX. Disabling this will stop mirroring the boxes on the switch when you switch boxes in PKHeX.

**Inject in Slot:** This lets you inject a Pokemon into the switch when you set it to the box in PKHeX. Disabling this will not directly inject the Pokemon into the box. If you then want to inject it later, use the write current box function to write the current box to the corresponding box in the game.