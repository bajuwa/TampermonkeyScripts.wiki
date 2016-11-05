# Neopets Tampermonkey Scripts
A collection of individual JS Scripts to be imported to Tampermonkey to improve the experience on Neopets.  Below is a brief description of each, along with links to their guides and documentation if they are large enough to warrant it.  Each script is organized roughly in the same folder hierarchy as the headings suggest.

## Gallery

#### Organizer
This one script packs in quite a few features that help you overcome many of the current ranking related bugs, as well as throwing in a couple nice improvements.  First and foremost is drag and drop ranking!  When paired with automatically reranking all items to normal counting numbers (no decimals, no duplicates, no gaps) this makes ranking an absolute breeze.  Upcoming versions also include swapping instead of reordering, visual cues when dragging (swap vs reorder), as well as bulk moves!

[Features, Screenshots, Guides, etc...](https://github.com/bajuwa/TampermonkeyScripts/wiki/Gallery-Organizer)

## Make NeoQuest Great Again!
This lovely suite of scripts will help you overcome some of the feelings of hatred that you have for NeoQuest by revamping how it looks and plays!  If you are using the main script it is pretty much required that you use a suite of other scripts to make it playable (you'll see why when you read/see the script).  However, the secondary scripts can be used individually without issue.

#### Map Extender
This is the core piece of code that will completely revamp the NeoQuest experience.  Instead of seeing a small 5x5 window you will see a full screen map of the area.  That's right. FULL SCREEN.  No more getting lost.  No more pidgeon-hole vision.  Experience a fuller and more immersive Neo-RPG.
Required scripts: NeoQuest/BGBlackout (this will help cover up all the things behind the map while it loads), NeoQuest/Hotkeys (you won't be able to see the navigation buttons, let alone click them)
Nice-to-Have scripts: Miscellaneous/EventRelocator, Miscellaneous/SSHAlert.

[Features, Screenshots, Guides, etc...](https://github.com/bajuwa/TampermonkeyScripts/wiki/Map-Extender)

#### Hotkeys
Every gamer likes hotkeys, and they make the NeoQuest gameplay much more bearable.  Use your keyboard to move your character, perform actions in battle, activate conversations or portals, etc.  Since the script is so small, you can even modify it yourself to get the hotkey configuration that's best for you.

[Features, Screenshots, Guides, etc...](https://github.com/bajuwa/TampermonkeyScripts/wiki/Hotkeys)

#### Progress Tracker
Anyone who's ever played NeoQuest knows how important it is to know what you're doing and what you need to do next.  Now you no longer have to be so dependant upon guides with the NeoQuest Progress Tracker!  Keep a checklist of the things you've done, the items you still need, and what you need to do next without even having to leave your game or bring up your guide.

[Features, Screenshots, Guides, etc...](https://github.com/bajuwa/TampermonkeyScripts/wiki/Progress-Tracker)

#### Battle Animator - Coming Soon...

#### NPC Dialogue Revamp - Coming Soon...

#### Skill Goal Reminder - Coming Soon...

## Miscellaneous
Here's a series of small scripts that don't necessarily belong anywhere, but do achieve small successes.

#### Event Relocator
This little script takes the event notifications (neomail, trades, gifts, etc) and moves them to a fixed location at the top left of your window.  This means they will move with you as you scroll as well as be visible even if you refreshed at partway down a page.  If you've got any full screen scripts running (*cough* NeoQuest Extended Map *cough*) then this is very useful.

#### SHH Alert
If you've got any full screen scripts running (*cough* NeoQuest Extended Map *cough*) then this is very useful to let you know if you've got a random event.

#### Shop Values
If you're on one of your shop stock pages, have a look underneath your shopkeeper to find a new line that will tell you how many neopoints you have your current stock priced at.  Note that this will only sum the prices of the current page;  It will not sum any prices that are not currently displayed.  It will also not include prices that you have changed and not yet submitted.

## SWISS ("**S**ee **W**hat **I** **S**ee" **S**erver) 

This funky set of scripts are all based on one fundamental concept: "See What I See".  How does it work?  Everyone who runs the same script will effectively be sharing real time information with each other so that we can all be up to date on the latest changes. Don't worry, none of this is automated,  no personal information is shared, and everything accomplished by these scripts would also be completely possible by boards and communities alone had we the dedicated members it would require :) 
For those that are curious about the implementations (or sceptical of their legitimacy) here's the basics of how each script works:

1. User loads a page specific to that scripts purpose (Example: loads result of buried treasure selection) 

2. Script looks at the result (same result that the user sees) and send anonymous data to the SWISS Central Server. Example data: Tile X-Y contained a boobie prize at date time Z

3. Another user loads a similar page (Example: buried treasure before selecting an option) and anonymous group data is displayed (example: these spaces over here have been successful recently!) 

4. Repeat... 

#### SWI Detector - Coming Soon...
#### Buried Treasure - Coming Soon...
#### Plushie Tycoon's Personal Mr. Clippy - Coming Soon...
#### Stock Market Monitor - Coming Soon...