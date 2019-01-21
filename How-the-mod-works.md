# Overview
This page goes into detail about the inner workings of the mod.

***
- [Why this mod?](#why-this-mod-)
  * [Limitations of the Extendable Research System](#limitations-of-the-extendable-research-system)
- [Solution](#solution)
  * [Limitations](#limitations)
- [Implementation](#implementation)
  * [Research Lab](#research-lab)
  * [Research Material](#research-material)
  * [Research Blueprints](#research-blueprints)
  * [Data Storage](#data-storage)
  * [Spreadsheet](#spreadsheet)
***

# Why this mod?
I feel SE survival needs some form of progression. This can partially be implemented by redistributing the ores across the map, but that is basically creating progression via sledgehammer. This mod is supposed to be the chisel. Equinox' Extendable Research System is great but was not exactly what I was looking for, so I decided to add a layer on top of it. 
Plus with Keen finally looking into ways to add progression (and IMO not doing too great a job of it), I wanted to show that it can be done differently.

## Limitations of the Extendable Research System
ERS offers several different ways to unlock technologies, but while they make for great alternatives, I felt there needed to be a core means of progression that wasn't dependent on collecting a certain amount of items or grinding an enemy block.

# Solution
The solution is simple on first glance, and I aim to make it as simple and integrated for the player as possible, but under the hood it's quite complicated.

## Limitations
I am very bad at scripting. There are two functionalities that are IMO needed but not yet implemented due to my inability to do it myself. Those are: Blacklisting blueprint items from all inventories that are not the player's, the Research Lab or the Data Storage as well as preventing players from having more than one active Research Lab. If you can help with that, please contact me!

# Implementation
A lot of the implementation is polishing the presentation. I want the experience to be as streamlined as possible and feel as if it was meant to be part of the vanilla game. 

## Research Lab
It's basically an Assembler. It uses up various tiers of Research Material in order to produce blueprint items. Blueprints for "higher tier" technologies may require previous blueprints however. For example: In order to research large grid grinders, the player needs to feed the Research Lab Enhanced Research Materials as well as the blueprint for small grid grinders.

## Research Material
Nothing fancy. Components that are assembled from ingots. There are four tiers, with progressively rarer ores being needed to assemble them. This is a secondary gating mechanism for technologies.

## Research Blueprints
These items contain technologies. When a player adds them to their inventory, the corresponding technology is unlocked. The blueprint is not consumed, thus it is possible to share technologies. Research blueprints may be used up, however, when researching the next technology in a research branch. High tier blueprints do not unlock all previous technologies.

## Data Storage
The data storage is a cargo container that only accepts blueprints. The idea is for it to be a central place where players store their blueprints and as a result also a place every player wants to defend in MP to prevent others from stealing said blueprints. 

## Spreadsheet
The spreadsheet is the solution to keep this kind of project from taking an insane amount of work. More than it already does. It can output XML code that is then simply copied into SBC files. It allows modders to make their own technology trees in hours instead of days and takes care of all the things needed for research to be available as blueprint items and researchable in the Research Lab.