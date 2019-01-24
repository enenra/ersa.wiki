# Overview
This section briefly explains some common issues and their solutions.

***
- [Spreadsheet error codes](#spreadsheet-error-codes)
- [Ingame issues](#ingame-issues)
***

# Spreadsheet error codes
| Error Code 	| Message 			| Explanation 	| 
|---------	|-----------------------------	|---		|
| **ERROR_1** 	| Research Prerequisite Error 	| There is an issue with the prerequisite technology reference. This usually happens because the ID of the prerequisite technology was changed after it had already been assigned to this technology. 	| 
| **ERROR_2** 	| Research Unlock Error       	| There is an issue with the reference to the unlocked technology. This usually happens because the ID of the technology to be unlocked was changed after it had already been assigned to this technology. 	|
| **ERROR_3** 	| Self-Reference Error        	| Either this technology is assigned to require itself as a prerequisite or to unlock itself. 	|
| **ERROR_4** 	| Amount exceeds capacity     	| The amount of Research Material required exceeds the storage capacity of the Research Lab. 	|
| **ERROR_4** 	| Amount exceeds capacity     	| The amount of Research Material required exceeds the storage capacity of the Research Lab. 	|
| **ERROR_5** 	|   Prerequisites exceeded   	|  The amount of prerequisites for this technology exceeds the maximum of 10. This is a limitation with the design of the spreadsheet.	|
| **ERROR_6A** 	|   Block unlocks exceeded   	|  The amount of block unlocks for this technology exceeds the maximum of 20. This is a limitation with the design of the spreadsheet.	|
| **ERROR_6B** 	|   Blueprint unlocks exceeded   	| The amount of blueprint unlocks for this technology exceeds the maximum of 10. This is a limitation with the design of the spreadsheet. 	|
| **ERROR_6C** 	|   Technology unlocks exceeded  	|  The amount of technology unlocks for this technology exceeds the maximum of 10. This is a limitation with the design of the spreadsheet.	|

# Ingame issues

* **A block that I set to be unlocked via a technology is available from the start:**  
A possible cause for this is that you selected the wrong `TypeId`-`SubtypeId` combination. Check and ensure it is indeed correct.

* **Unlocking small grid and large grid versions of the same block doesn't work:**  
Unfortunately that is a limitation in the SE G-menu setup. Oftentimes, large and small grid versions of a block are "paired" in the G-menu and as a result, only once both are unlocked will the block show up in the menu. This is related to the value `BlockPairName` in the `CubeBlock.sbc`. A similar issue appears with block variants, such as they exist with wheels.