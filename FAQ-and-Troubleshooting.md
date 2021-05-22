## FAQ 
**Do I need CFW?**  
Yes, CFW is required for any save editing or live editing.

**Can I use this on SXOS?**  
Some people have figured out how to get it to run sys-modules. We don't provide any technical support for SXOS so you have to figure it out yourself.

**Should I use the stable builds or the bleeding edge builds?**  
Stable builds are recommended for most users. Bleeding edge builds are only for experienced users who want to test the latest commits and are able to troubleshoot errors.

**How do PKHeX-Plugins work?**  
The plugins provided in this repository make use of PKHeX's `IPlugin` interface to sideload our custom code. PKHeX looks for provided plugins and loads them when the program is launched. These plugins provide various extra features that base PKHeX does not include.

**How does Auto-Legality Mod work?**  
PKHeX provides numerous APIs for checking legality:
- Searching PKHeX's internal encounter database for encounters that match specifications
- Generating a PKM from an encounter template  

With this plugin, we can find an encounter and generate a battle-ready PKM with just a `ShowdownSet` template! See [this page](https://github.com/architdate/PKHeX-Plugins/wiki/How-does-Auto-Legality-Mod-(ALM)-work%3F) for more details on how ALM works.

## Troubleshooting
**PKHeX doesn't open after installing the plugins.**  
**PKHeX opens but the icon is not blue.**  
Make sure that you have unblocked both DLLs and your folder is in a location where you have access (not OneDrive or any system folder). The version of the plugins must be the same date as the PKHeX release version. Older versions of PKHeX can be downoaded from "See Changelog" on the [PKHeX download page](https://projectpokemon.org/home/files/file/1-pkhex). Go back to [basic installation of PKHeX-Plugins](https://github.com/architdate/PKHeX-Plugins/wiki/Installing-PKHeX-Plugins) if you do not know how to install.

**"Legalize Active Pokémon" is not working.**  
Auto-Legality Mod does not create legal sets for you; it takes the bare minimum information from a Showdown set and adds extra game data to make the Pokémon legal in game. This means that you must ensure that the Pokémon you are trying to legalize has appropriate basic information. Recommendation is to start with Import Showdown Set first by following the [Getting Started with Auto-Legality Mod](https://github.com/architdate/PKHeX-Plugins/wiki/Getting-Started-with-Auto-Legality-Mod) page.

**I am having an error like "Field not found" or "Method not found" every time I try to legalize a Pokémon.**  
Your PKHeX and PKHeX-Plugins are mismatched. Please ensure that you are on the stable builds. Reinstall in an empty folder using the [Installing PKHeX-Plugins](https://github.com/architdate/PKHeX-Plugins/wiki/Installing-PKHeX-Plugins) page. Move the ``trainers`` folder from your old PKHeX directory and discard the rest.

**I can't legalize a newly released Pokémon.**  
The Pokémon must first be legal in base PKHeX. Normally, Wonder Cards are bundled into stable releases.
- If it is a new event Pokémon, wait until a Wonder Card is released on Project Pokémon [Event Gallery](https://projectpokemon.org/home/files/category/2-event-gallery/) or the [Github repository](https://github.com/projectpokemon/EventsGallery)
- Create an ``mgdb`` folder in the same directory as PKHeX.exe and put new Wonder Cards inside.
- If it is not an event Pokémon, this may not be possible on the latest stable build.
- A Wonder Card is NOT a pk8 file; putting pk8 files into this directory will not work.
- Restart PKHeX afterwards.

**I am seeing red boxes when I connect with LiveHex.**  
- On Switch, this means your RAM is displaced. This is usually because of Edizon's cheat engine (even if no cheats are loaded), Tesla, Capturesight, or layeredFS / game mods. You can temporarily disable all Atmosphère cheats by holding L while booting up the game. Once you have made those changes, reboot your Switch and try again.
- On 3DS, this may simply be because NTR is sluggish. Change the box back and forth until the problem resolves.

**When I click "Connect", the program freezes or I get an error about a connection attempt failing.**  
![image](https://user-images.githubusercontent.com/30205550/94997847-7f4c0b00-0573-11eb-8c7a-9052f736ec6f.png)  
There is a problem with your connection setup. Ensure that:
1. You have properly installed sys-botbase or NTR correctly (this includes putting the files in the right place and restarting your console).
2. Your IP is correct (check Homebrew Menu and press Y).
3. Your port is 6000 on Switch or 8000 for 3DS (Do not change this!)
4. Your PC is on the same network as your console.
5. You are online in-game. If you are on Switch, you can use LAN mode or run ldn_mitm.
6. Your console is close enough to your router to reduce Wi-Fi errors.
7. Your router is not dual-band (and if so, it may need a special configuration), and you have tried resetting your router.

**I am getting bad eggs while using sys-botbase version 1.3, 1.4, or 1.5.**  
The currently recommended version of sys-botbase is [version 1.6](https://github.com/olliz0r/sys-botbase/releases/tag/v1.6). Previous versions contain a bug that is known to cause bad eggs. Remember to restart your Switch after installing a sysmodule.

**When I try to Generate Living Dex with LiveHex, changing the box overwrites what I had.**  
You need to disable "Read on Changed Box" so changing the box does not erase the currently loaded mons. Every box must be written individually.