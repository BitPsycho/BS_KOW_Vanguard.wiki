# Guidelines for development of BattleScribe data files

## Introduction

The following paragraphs provide information on how to add content to the developed data files for Battlescribe.  They describe some of the 'thought processes' and assumptions being made by the original author 'Bitpsycho'.

## Data Files Structure

Battlescribe makes it easy for us - it basically has 2 types of files:

* The game system file - in our case 'Vanguard.gst'.
* Any number of additional data file - in our case we use a data file for each warband.

The game system file contains the basic objects that define the game system structure, profile category types, unit categories, (shared) rules and entities.

The warband files inherit all data defined in the main game system file and add additional content to combine a game system & validation for the specific warband.

## Game System

### Introduction

The game system file contains the basic definition of the Vanguard gaming world and the general rules.  

### Assumptions

Here is a list of assumptions: 

* The profile types are the common definition of different profiles used within the game world.  The main important ones are eg 'War band Member', 'Spell', 'Etc'.
* The categories define the different possible war band profiles.
* The Force entries define the possible war band gaming structures - currently 'normal' and 'small' games - and contain as much as possible any rules definition imposed on those structures.
* General validation rules are as much as possible defined within the main game system file so that every war band automatically implements and inherits those rules.
* Shared selection groups group selection items that can be selected by a war band member - eg 'items' and 'spell books'.  The defined groups here are reusable by all war bands.
* Shared selections contain all kind of items - like equipment, spells, etc - that can be assigned either into groups or directly towards war band members. The defined items here are in general shareable between all war bands.
* Shared rules contain rule definitions that are shareable between all war bands.


### Important
Any changes done in this file will impact ALL war bands files and should as such be done with the necessary caution.  Do not remove any shared entries without being sure that those are not referenced in any dependent file.

## War band Files

### Introduction

Each war band should have its own file that holds the specific definitions of its members and any specific rules, items and potentially rules deviations.

### Assumptions

Here is a list of assumptions: 

* The 'root selection entries' define the different war band members.  Each entity can (and should ) have sub links towards the different parts a member consists of - typically a 'war band member profile', equipment, rules, items, etc ...  Ideally link as much as possible - either shared entries from the game system or local defined new items.
* Some non-local items start with 'Rule Check - ...'.  These are used to ensure certain general rule validations.  Make sure that you add the relevant ones for the member type.  Eg for 'Warriors' and 'Grunts' this is very important.
* Faction spells, specific rules, specific items ... all those should be defined within the war band file ( so locally ).  Even items that seem like general are recommended to be defined locally so they will not impact any potential future changes.  
* The only exception on this would be a rule item that might be beneficial or likely to exist for other war bands as well or requires to exist generally as the rule validation is required in the game system definition. Eg 'the Northern Alliance rule that allows an additional large member' has been defined as a global game system rule.
* There is one general rule that needs to be defined locally for each war band member - the number of allowed occurrences per 40 points. This is due to the way BattleScribe works.
 
The best way to 'learn' how you need to define a new war band is by looking at an existing one ... Eg the 'Basileans', 'Forces of the Abyss', 'Nightstalkers' and 'Northern Alliance' are perfect examples.

## General Do's and Don'ts

A non-final list of possible do' and don'ts:

* Save your files as non-compressed file types for upload here at GitHub.  BattleScribe will by default save them as compressed ones (extension with last letter Z).  GitHub will not be able to compare and show differences for compressed files.
* Test. Test. Test.  Did I say test ?  Always test your changes on some rosters.  I found out that sometimes the roster application needs to be closed and restarted to ensure all changes are really 'active', even after 'reloading' the roster.  If your changes do not seem to work .. restarting the application might be a good idea ... just to be sure.
* Are the general validations not working as intended ?  Double check that you assigned and linked the proper items for each member.
* Do NOT change the general validations rules in order to get your war band rules 'fixed'.  By doing so you will impact all other war bands as well.
* Stuck at something ?  Let's hear it and ask for advice here in the group ... We are all here to learn.
* Seeing anything that could be done better ?  Again ... let's hear it ... We are all here to learn.