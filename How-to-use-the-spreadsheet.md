# Overview
### 🠊 [ERSA Editor](https://docs.google.com/spreadsheets/d/1wIctqZnrgqTCpyfe5M50aWIwhdfxy3gE5FeeM7AmUZM/edit) (DEVELOPMENT VERSION - WAIT FOR 1.0 TO START USING)
The spreadsheet is parted up into several sheets (tabs) you will see on the bottom of the screen. These are color-coded for blue (edit these), green (copy from these) and dark grey (do not change anything here). 

The `Research`-sheet is the one you will be doing the bulk of your work in. The `Customization`-sheet allows you to list additional blocks and blueprints from any other mod, which then become available for selection on the `Research`-sheet. The `output_***`-sheets is where the XML code is output to. You will have to copy the XML code out of these sheets and then insert them into your mod's files. The `internal_***`-sheets are sheets which contain intermediate calculations used to generate the XML code.

Within the spreadsheet, as a rule, cells with a white background are intended to be edited by the user, while cells with a light grey background contain formulas and thus should not be edited by the user.

***
- [Copying the spreadsheet](#copying-the-spreadsheet)
- [Research sheet](#research-sheet)
  * [Group](#group)
  * [Marker](#marker)
  * [Tree, Branch, Step](#tree--branch--step)
  * [ID](#id)
  * [Display Name](#display-name)
  * [Description](#description)
  * [Icon](#icon)
  * [Research Prerequisites](#research-prerequisites)
    + [Technology](#technology)
    + [Force Researched](#force-researched)
    + [Require Blueprint](#require-blueprint)
    + [ID](#id-1)
  * [Research Lab](#research-lab)
  * [Research Time](#research-time)
  * [Research Material](#research-material)
    + [Type](#type)
    + [Amount](#amount)
  * [Unlocks](#unlocks)
    + [Block Type, Block](#block-type--block)
    + [Blueprint](#blueprint)
    + [Technology](#technology-1)
    + [ID](#id-2)
  * [Warnings](#warnings)
- [Customization sheet](#customization-sheet)
  * [Mod Name](#mod-name)
  * [Assembler Efficiency](#assembler-efficiency)
  * [Cubeblocks.sbc](#cubeblockssbc)
    + [TypeId, SubtypeId](#typeid--subtypeid)
  * [Blueprints.sbc](#blueprintssbc)
    + [SubtypeId](#subtypeid)
- [output_*** sheets](#output-----sheets)
  * [output_aux_research](#output-aux-research)
  * [output_prefab](#output-prefab)
  * [output_blueprints](#output-blueprints)
  * [output_blueprintclasses](#output-blueprintclasses)
  * [output_components](#output-components)
  * [output_entitycomponents](#output-entitycomponents)
- [internal_*** sheets](#internal-----sheets)
  * [internal_blueprints](#internal-blueprints)
  * [internal_components](#internal-components)
  * [internal_data](#internal-data)
- [Exporting from the spreadsheet](#exporting-from-the-spreadsheet)

***

# Copying the spreadsheet
In order to work with the spreadsheet you will have to have a Google Account as you will need to copy the spreadsheet to your own drive for editing. The option to download the spreadsheet as an XLS / XLSX is available but I cannot guarantee that the formulas will work in that format and **will not** be providing support for it.

1. Open the spreadsheet in your browser: [ERSA Editor](https://docs.google.com/spreadsheets/d/1wIctqZnrgqTCpyfe5M50aWIwhdfxy3gE5FeeM7AmUZM/edit) (View only)
2. Go to `File → Make a copy...` and copy the spreadsheet to your own Google Drive.
3. The spreadsheet will open in a new window. You will now be able to edit it.

# Research sheet
The following will list all the columns and functionality on the `Research`-sheet and how to use them.

## Group
* **Usage:** This is a column you should feel free to merge cells in and color however you want. It allows to visually group technologies together. This does not influence or change anything beyond this sheet. The column exists purely to allow you to keep a better overview over your data.

## Marker
*Do not edit this column*
* **Function:** This column contains markers, defining a row as part of another entry or as its own entry. `O` marks the first row of a technology. `X` marks a row as belonging to an above technology.

## Tree, Branch, Step
* **Usage:** The content of these columns are used to generate the technology item ID in the following column. It is recommended to use an unique identifier for the `Tree`-column, which stays the same for every item in your mod. This will allow you to easily tell your technologies apart from those in another mod, should another be installed. It is recommended to use the `Branch`-column to define sets of technologies which are connected - for example grouping all technologies involving unlocking forms of locomotion into one set, which then have to be unlocked one by one. The `Step`-column contains the numeric step within the branch. As an example, the step in the locomotion branch 0 would be unlocking wheels, while unlocking atmospheric thrusters, as a "higher" technology, would be step 2 and require the wheel technology (step 0) to have been researched beforehand.

## ID
*Do not edit this column*
* **Function:** This ID is generated from the `Tree`, `Branch` and `Step`-columns and is used internally within the spreadsheet to name definitions related to the technology.

## Display Name
* **Usage:** This column allows you to set the name of the technology. This name is used ingame as a template to name the technology within the Research Lab block and also to name the blueprint item containing that technology.

## Description
* **Usage:** This column allows you to set a description of the technology. The description will be displayed ingame in the information window of the technology as well as when a player unlocks the technology.

## Icon
* **Usage:** This column allows you to set a unique icon texture for your technology. This icon will then be displayed within the Research Lab block when selecting a technology to research. If this field is left empty, a `default` icon will be used. If you wish to use your own icon, simply enter the name of your icon in this field, without the path or the file extension. Both will be automatically added to the reference. Once you have entered the icon name, place the icon in this folder within your mod: `Textures\GUI\Icons\` The final path saved to the XML will then result in: `Textures\GUI\Icons\[column content].dds`

There are a number of general-purpose icons available in the `example tech tree`, which you can use to add some basic differentiation for your technologies without having to make your own. The available icons can be found [here](https://github.com/enenra/ersa/tree/master/example%20tech%20tree/Textures/GUI/Icons).

## Research Prerequisites
These columns allow you to specify what other technologies need to have been researched first in order for this technology to become available for research in the Research Lab block.

### Technology
*Restricted input: Technologies*

*Maximum entries: 10*
* **Usage:** This column allows you to specify which technologies have to be researched before researching this technology becomes an option. **Input is restricted to technologies you have already created within the spreadsheet.** Thus you would have to create technology A before you can set technology B to require technology A. The spreadsheet **cannot handle more than 10 prerequisite technologies** at the moment. This is a limitation with the spreadsheet design.

### Force Researched
*Restricted input: TRUE / FALSE*

*Maximum entries: 10*
* **Usage:** This column allows you to specify whether you want to force players to have had researched the prerequisite technology already. By default this is `FALSE` as setting this to `TRUE` prevents players from sharing progress at all and also prevents players from using stolen research blueprints, unless they already have researched all the prerequisite technologies.

### Require Blueprint
*Restricted input: TRUE / FALSE*

*Maximum entries: 10*
* **Usage:** This column allows you to define that in order to research the technology, it is not only required to have researched the technology defined in the preceding `Technology`-column, but the Research Lab block also requires (and consumes) the physical blueprint of the technology listed in the preceding `Technology`-column in order to begin research.

### ID
*Do not edit this column*
* **Function:** This column displays the ID of the technology selected as a prerequisite in the `Technology`-column and is used internally. It can also help differentiating between similarly-named technologies.

## Research Lab
*Restricted input: Research Lab block types*
* **Usage:** This column allows you to define in which Research Lab block this technology should be researched. Its input is restricted to predefined Research Lab blocks and the blocks that can be selected will be expanded if additional research lab-type blocks are added to the mod.

## Research Time
* **Usage:** Enter the amount of time that researching this technology should take. The metric is minutes: Entering `5` results in a research time of 5 minutes. Entering `5.5` results in a research time of 5 minutes and 30 seconds.

## Research Material
These columns allow you to define which Research Materials and how much are consumed by the Research Lab in order to research this technology.

### Type
*Restricted input: Research Materials*
* **Usage:** In order to research a technology, Research Material is needed. There are different tiers of Research Material, separated by the type of ingots used to produce them. In this column, you can select the type of Research Material from a list.

### Amount
*Restricted input: Not over 40*
* **Usage:** This column allows you to define how much of the selected Research Material is required in order to research a technology. Note that because the Research Lab inventory capacity is fairly limited, there is not enough space for more than around 40 Research Material components, hence making a technology impossible to research.

## Unlocks
These columns allow you to specify which blocks, blueprints (This is the internal blueprint that defines which items are turned into which other items within assemblers and refinery-type blocks. These are essentially recipes.) and technologies which are unlocked by researching this technology.

### Block Type, Block
*Restricted input: Block types, Blocks*

*Maximum entries: 20*
* **Usage:** In order to correctly define blocks to be unlocked, two values have to be set per block: The `TypeId` (*block type*, the first column) and the `SubtypeId` (*block*, the second column). Select the correct combination according to the respective `CubeBlocks.sbc`definition in order to unlock that block with this technology. Due to a limitation with the spreadsheet, you **cannot define more than 20 block entries** to be unlocked. If you have more, the spreadsheet will break.

### Blueprint
* Restricted input: Blueprints*

*Maximum entries: 10*
* **Usage:** The blueprint (assembler / refinery-type block recipe) to unlock. Refer to `Blueprints.sbc` to find the correct blueprints but most of their names are fairly self-explanatory. Due to a limitation with the spreadsheet, you **cannot define more than 10 blueprints** to be unlocked. If you have more, the spreadsheet will break.

### Technology
*Restricted input: Technologies*

*Maximum entries: 10*
* **Usage:** This column allows you to specify which other technologies are unlocked by researching this technology. **Input is restricted to technologies you have already created within the spreadsheet.** Due to a limitation with the spreadsheet, you **cannot define more than 10 blueprints** to be unlocked. If you have more, the spreadsheet will break.

### ID
*Do not edit this column*
* **Function:** This column displays the ID of the technology selected as an unlock in the preceding `Technology`-column and is used internally. It can also help differentiating between similarly-named technologies.

## Warnings
*Do not edit this column*
* **Function:** This column will display warnings (and color the entire sheet if an error is detected). Fix the error in order for the warning to automatically disappear. Be aware: Not all possible issues will result in warnings.

# Customization sheet
The first two columns of the `Customization`-sheet contain global settings for the entire spreadsheet: `Mod Name` and `Assembler Efficiency`. 
In order for you to be able to also select modded blocks or blueprints (the recipe kind) within the `Research`-sheet, you will have to first extract the relevant information from the mod's `CubeBlocks.sbc` and `Blueprints.sbc`. That information has to be then listed in the following columns of the `Customization`-sheet.

## Mod Name
Enter your mod's name into the cell `B4` next to the label `Mod Name`. This is **required** and will be used to prevent issues with multiple tech trees.

## Assembler Efficiency
*Restricted input: Assembler efficiency modes*
* **Usage:** The Research Lab block is implemented as an Assembler, as a result the world's Assembler efficiency affects the research speed as well as the amount of research blueprints required to research the next item in the tree. Set this cell (`B5`) to the world's Assembler efficiency to automatically adjust research times and research blueprint prerequisites to compensate for that setting. If this is not set correctly, researching ingame will not work correctly.

## Cubeblocks.sbc

### TypeId, SubtypeId
Enter the `TypeId` of the `CubeBlocks.sbc` entry of the modded block into the first column. The second column holds the corresponding `SubtypeId` from the same `CubeBlocks.sbc` entry. Some entries will only have a `TypeId` and no `SubtypeId`. In that case you can simply leave the `SubtypeId`-column empty.

## Blueprints.sbc

### SubtypeId
Enter the `SubtypeId` of the modded blueprint into this column. No further information is required.

# output_*** sheets
These contain the XML code output of the spreadsheet that you will then have to copy into the corresponding files.

## output_aux_research
*Do not edit this sheet, only copy from it.*

This sheet contains the code that goes into the `aux_research.xml`-file. This is the code that is read by Equinox' Extendable Research System.

## output_prefab
*Do not edit this sheet, only copy from it.*

This sheet contains the code from the `output_aux_research`-sheet converted into a prefab. This is required because it is the only way you will be able to upload the tech tree information to the workshop and thus allow players to install it. 

## output_blueprints
*Do not edit this sheet, only copy from it.*

This sheet contains the code that goes into the `Blueprints.sbc`-file. This is needed to create the research items within the Research Lab block.

## output_blueprintclasses
*Do not edit this sheet, only copy from it.*

This sheet contains the code that goes into the `BlueprintClasses.sbc`-file. This is needed to assign the research items to the Research lab block.

## output_components
*Do not edit this sheet, only copy from it.*

This sheet contains the code that goes into the `Components.sbc`-file. It defines which research blueprint items are available in the game.

## output_entitycomponents
*Do not edit this sheet, only copy from it.*

This sheet contains the code that goes into the `EntityComponents.sbc`-file. It restricts which blocks research blueprints can be stored in.

# internal_*** sheets
These contain internal calculations and intermittent values that are used in the `output_***`-sheets to calculate the final values. You should not change anything within these files. 

## internal_blueprints
*Do not edit this sheet.*

This sheet is used to transform the blueprint-related inputs from the `Research`-sheet into a more coherent list, which is then further transformed elsewhere in the sheet.

## internal_components
*Do not edit this sheet.*

This sheet is used to transform the component-related inputs from the `Research`-sheet into a more coherent list, which is then further transformed elsewhere in the sheet.

## internal_data
*Do not edit this sheet.*

This sheet contains data relevant to either the spreadsheet itself or pertaining to the vanilla game to allow the `Research`-sheet to display block and blueprint information.

# Exporting from the spreadsheet
Exporting data from the spreadsheet is very simple but will require you to do manual copy & paste. You will find the entire output of the spreadsheet, divided by file, in the `output_***`-sheets of the spreadsheet.

🠊 [How to set up your mod](How-to-set-up-your-mod)