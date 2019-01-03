# Development Guidelines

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

