# Overview
This page will explain in detail how to get from a filled spreadsheet to a mod implementing your research tree into the game.

***

- [Overview](#overview)
- [Creating the necessary files](#creating-the-necessary-files)
- [Filling the files](#filling-the-files)
- [Complementary Files](#complementary-files)
- [Notes](#notes)

***

# Creating the necessary files
**First off, create the files to be filled.**
1. Create a file named `Blueprints.sbc` in the `Data\`-folder of your mod.
2. Create a file named `BlueprintClasses.sbc` in the `Data\`-folder of your mod.
3. Create a file named `Components.sbc` in the `Data\`-folder of your mod.
4. Create a file named `EntityComponents.sbc` in the `Data\`-folder of your mod.
5. Create a file named `EqResearch_[YOURMODNAME].sbc` in the `Data\Prefabs\`-folder of your mod. For consistency, ensure `[YOURMODNAME]` is the same as the one you use for the [Mod Name](How-to-use-the-spreadsheet#mod-name) in the `Customization`-sheet of the spreadsheet.
6. (This is needed for testing) Create a file named `aux_research.xml`. This file needs to be moved within the folder of the savegame you use for testing. The saves are found in your AppData → Space Engineers folder. Within the folder of a specific save, navigate into the `Storage`-folder and create another folder named `1227335743.sbm_ResearchCore`. Place the `aux_research.xml`-file within that folder:

![](https://i.imgur.com/rEx6mnb.png)

# Filling the files
**Second, fill the files.**
1. Within the spreadsheet, copy the contents of `output_blueprints` into the `Blueprints.sbc`-file.
2. Copy the contents of `output_blueprintclasses` into the `BlueprintClasses.sbc`-file.
3. Copy the contents of `output_components` into the `Components.sbc`-file.
4. Copy the contents of `output_entitycomponents` into the `EntityComponents.sbc`-file.
5. Copy the contents of `output_prefab` into the `EqResearch_[YOURMODNAME].sbc`-file.
6. If you wish to test your mod locally, copy the contents of `output_aux_research` into the `aux_research.xml`-file.

If you wish to use custom icons for research items, you'll of course also have to include the icon textures in the `Textures\GUI\Icons\`-folder of your mod. 

# Complementary Files
There are a number of additional files that you'll need to include in your mod.
1. Create the folder `Models\Components` within your mod folder.
2. Copy the files [here](https://github.com/enenra/ersa/tree/master/example%20tech%20tree/Models/Components) into the `Models\Components`-folder.
3. Create the folder `Textures\GUI\Icons\component` within your mod folder.
4. Copy the files [here](https://github.com/enenra/ersa/tree/master/example%20tech%20tree/Textures/GUI/Icons/component) into the `Textures\GUI\Icons\component`-folder.

**Optional:** If you intend to use any of the provided research icons, copy all icons from [here](https://github.com/enenra/ersa/tree/master/example%20tech%20tree/Textures/GUI/Icons) into your `Textures\GUI\Icons`-folder.

# Notes
~Don't forget that it's not possible to include the raw `aux_research.xml`-file in your workshop mod, as it would have to be placed within the player's savegames. As a result, in order to publish it as a mod you will have to include the prefab we created earlier with your mod, but not the `aux_research.xml`-file. However, should you be creating a scenario to be published on the workshop, you could place the `aux_research.xml`-file within it.~

**There is currently an issue with the prefab loading within ERS that is unlikely to be fixed soon. As a result, you will have to publish your aux_research and ask users to copy it into their savegame folder. Feel free to refer to them to the instructions on the [ERSA Vanilla Steam Page](https://steamcommunity.com/sharedfiles/filedetails/?id=1632058607).**