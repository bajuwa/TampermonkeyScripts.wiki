## What is Map Extender?

| It turns this... |
| ---- |
| [[ images/NeoQuestRegularMap.png ]] |

| ...into this! |
| ---- |
| [[ images/NeoQuestMapExtension.png ]] |

## What _exactly_ is Map Extender?
Basically NeoQuest Map Extender has recorded every map tile in NeoQuest and saved it onto these new, full screen maps.  Now as you play through the game you see a full view of the area around you as you explore through complex cave systems, large overworld plains and deserts, and jumping through portals around the world.  If at any time you wish to toggle between old NeoQuest and new, simply press the 'Toggle Map' button in the bottom right corner of the page.

### How to Install 

#### Needs more than just the script!
While Map Extender is an awesome expansion to NeoQuest, there is a bit of extra work involved in installing it. You will notice in the git repository that there are actually two zip files, MapExtender.zip and NeoQuest-FullInstall.zip (MapExtender only contains MapExtender, while FullInstall contains the other NeoQuest scripts as well - highly recommended!).  These contain a storage.json file that is **extremely important** as it literally contains all of the map information for Map Extender!  To install either of them...

| ...in your Tampermonkey dashboard go to the Utilities tab |
| --- |
| [[ images/TamperMonkeyUtilities.png ]] |

| Check both the "Include Script Storage" and "Include Tampermonkey Settings" checkboxes, then "Import from Zip". |
| --- |
| [[ images/TamperMonkeyImportZip.png ]] |

| Make sure to finish the import by confirming the overwrite (if any)! |
| --- |
| [[ images/TamperMonkeyConfirmImport.png ]] |


If you do not install the script this way then you will be **not be able to use Map Extender**.

#### Additional Scripts
Since Map Extender takes up the entire browser screen you will be cut off from much of what you usually see throughout the Neopets website.  It's because of this that the NeoQuest Map Extender actually comes as part of a suite of other scripts.  In order to get the bare minimum out of Map Extender, make sure you also install BG Blackout and [Hotkeys](https://github.com/bajuwa/TampermonkeyScripts/wiki/Hotkeys) scripts.  If you want an even better experience make sure to check out the [Progress Tracker](https://github.com/bajuwa/TampermonkeyScripts/wiki/Progress-Tracker) too.  Since Map Extender turns NeoQuest in to a full screen game, you may also want the [SHH Alert](https://github.com/bajuwa/TampermonkeyScripts/wiki#shh-alert) and [Event Relocator](https://github.com/bajuwa/TampermonkeyScripts/wiki#event-relocator) scripts as well so you don't miss out.  And finally, in the future you could be seeing additional scripts such as Battle Animator and NPC Dialogue Revamp, so stay tuned!

### Information Relocation
In order to give a proper full screen experience, some of your usual NeoQuest information had to be moved.  All the information that the original NeoQuest gave you is still there, with the exception of the original navigation buttons.  But don't worry, not only has navigation been moved to hotkeys, but also many interactions with the links shown on the map can be interacted with by hotkeys as well.  Make sure to give that script a look, too!

| Location and Character info is at the top |
| ---- |
| [[ images/NQMapTopBarOpen.png ]] |

| But if you find it annoying, clicking the Location name will close it for you! |
| ---- |
| [[ images/NQMapTopBarClosed.png ]] |

| Portals and People interaction links have been moved to the bottom |
| ---- |
| [[ images/NQMapBottomBar.png ]] |

## Warning: Misaligned States!
NeoQuest Map Extender suffers from one setback: in order to properly track your movement in the real game along with the extended maps, it relies on a stable sense of movement.  In other words, it won't work if you spam movement keys or hold them down to travel more than 1 tile per page.  If you do this you will find yourself in a "misaligned" state; basically your real game is telling Map Extender it's in a position that Map Extender disagrees with.  Don't worry though, recovering from such a scenario is rather simple.  Here is a series of screenshots that will help you resolve your misalignments:

| When in a Misaligned State, click on the "Reconfigure Position" button in the bottom right |
| ---- |
| [[ images/NeoQuestMapMisaligned.png ]] |

| In the dropdown at the top, find the name of the map location you are currently in |
| ---- |
| [[ images/NeoQuestMapReconfigure.png ]] |

| A full version of the map you're on will appear, use the horizontal and vertical scrollbars to find your current location |
| ---- |
| [[ images/NeoQuestMapReconfigureDisplayMap.png ]] |

| Once you found it, click on the tile that your character is currently standing on |
| ---- |
| [[ images/NeoQuestMapReconfigurePickSpot.png ]] |

| Voila! Your map has been reconfigured! |
| ---- |
| [[ images/NeoQuestMapExtension.png ]] |

