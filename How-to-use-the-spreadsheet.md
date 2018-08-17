# Overview
The spreadsheet is parted up into several sheets (tabs) you will see on the bottom of the screen. These are color-coded for blue (edit these), green (copy from these) and dark grey (do not change anything here). 

The `Research`-sheet is the one you will be doing the bulk of your work in. The `Mod_Items`-sheet allows you to list additional blocks and blueprints from any other mod, which then become available for selection on the `Research`-sheet. The `output_***`-sheets is where the XML code is output to. You will have to copy the XML code out of these sheets and then insert them into your mod's files. The `internal_***`-sheets are sheets which contain intermediate calculations used to generate the XML code.

# The Research sheet
The following will list all the columns and functionality on the `Research`-sheet and how to use them.

## Group
* **Function:** This is a column you should feel free to merge cells in and color however you want. It allows to visually group technologies together. This does not influence or change anything beyond this sheet. The column exists purely to allow you to keep a better overview over your data.

## Tree, Branch, Step
* **Function:** The content of these columns are used to generate the technology item ID in the following column. It is recommended to use an unique identifier for the `Tree`-column, which stays the same for every item in your mod. This will allow you to easily tell your technologies apart from those in another mod, should another be installed. It is recommended to use the `Branch`-column to define sets of technologies which are connected - for example grouping all technologies involving unlocking forms of locomotion into one set, which then have to be unlocked one by one. The `Step`-column contains the numeric step within the branch. As an example, the step in the locomotion branch 0 would be unlocking wheels, while unlocking atmospheric thrusters, as a "higher" technology, would be step 2 and require the wheel technology (step 0) to have been researched beforehand.

## ID
*Do not edit this column*
* **Function:** This ID is generated from the `Tree`, `Branch` and `Step`-columns and is used internally within the spreadsheet to name definitions related to the technology.

## Display Name
* **Function:** This column allows you to set the name of the technology. This name is used ingame as a template to name the technology within the Research Lab block and also to name the blueprint item containing that technology.

## Icon
* **Function:** 