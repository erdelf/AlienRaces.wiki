Below is a collection of tips new race modders, put together by the community.


**Tips for new race modders:**
=====================================
1) Read the whole Github wiki. You'll still need an example mod to get the full picture of how things are put together, but the wiki lets you learn the needed fundamentals before coding. https://github.com/RimWorld-CCL-Reborn/AlienRaces/wiki
2) Use relatively simple mods as a reference for how folders are setup, where files go, and how the wiki code gets put together. As well as learn some things not included in the wiki. Examples: 
https://github.com/goudaQuiche/LTF_Rockmen & 
https://github.com/Spanky-H/BunRace

3) Try things out first. A lot of the xml coding starts to make sense once you play around with the code. Reach out once you get stuck on something you couldn't figure out with tests. But the more you test things out, the less help you’ll need in the future.
4) Search the discord (http://discord.gg/XMCRj46) for keywords on things you're trying to figure out. Often times, people have already had a discussion about the thing you're trying to figure out.
5) Google searches for those same keywords often work too.
6) Use Quicktest for testing out your race. It lets you test things much faster by launching Rimworld immediately onto a small map with pawns. See guide for details: https://steamcommunity.com/sharedfiles/filedetails/?id=767889064
7) Useful file locations:
The vanilla defs you'll use as reference for a lot of things.
C:\Program Files (x86)\Steam\SteamApps\common\RimWorld\Data\Core\Defs
Where you'll drop your mod in for testing (and ModManager saves local copies of mods).
C:\Program Files (x86)\Steam\SteamApps\common\RimWorld\Mods
8) Take a general look at the rest of the resources available on this page.




**Templates**
=====================================
Race (HAR) template:
https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/1.3/Defs/ThingDefs_Races/HAR_Template.xml.dis

Backstories Template:
https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/1.3/Defs/BackstoryDefs/Backstories_Template.xml
 
**Art and textures**
=====================================
Official post from Tynan linking to Rimworld Textures (aka original art files to help build your art from)
https://ludeon.com/forums/index.php?topic=2325.0
 
Guide for coloring in images and applying masks using xml
https://github.com/seraphile/rimshare/wiki/Colouring-in-Images
 
Unofficial guide to Rimworld's style
https://spdskatr.github.io/RWModdingResources/artstyle

 
 
Modding xml & c#
==================================
Modding tutorial
https://ludeon.com/forums/index.php?topic=33219.0
https://rimworldwiki.com/wiki/Plague_Gun/Introduction
https://rimworldwiki.com/wiki/Modding_Tutorials/Smelter
https://rimworldwiki.com/wiki/Modding
https://github.com/roxxploxx/RimWorldModGuide/wiki
https://spdskatr.github.io/RWModdingResources/
https://harmony.pardeike.net/index.html
 
Folders and files structure
https://rimworldwiki.com/wiki/Modding_Tutorials/Mod_folder_structure
 
Patching tutorial
https://gist.github.com/Zhentar/4a1b71cea45b9337f70b30a21d868782
https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations
 
HAR framework wiki
https://github.com/RimWorld-CCL-Reborn/AlienRaces/wiki
 
Creating a CE patch
https://steamcommunity.com/sharedfiles/filedetails/?id=1758482195
 

 
 
Local links
=====================================
Local link to Rimworld basic definitions assuming Steam is installed on C:. That's where you get the most up to date data
C:\Program Files (x86)\Steam\SteamApps\common\RimWorld\Data\Core\Defs

Local link to where your mod should be
C:\Program Files (x86)\Steam\SteamApps\common\RimWorld\Mods

Some valuable documentation by Tynan
C:\Program Files (x86)\Steam\SteamApps\common\RimWorld\ModUpdating.txt

Where the logs are
C:\Users\YourName\AppData\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\Player.log