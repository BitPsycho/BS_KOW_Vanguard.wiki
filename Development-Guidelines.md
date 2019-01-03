# Development Guidelines

## Introduction

The following paragraphs provide information on how to add content to the developed data files for Battlescribe.  They describe some of the 'thought processes' and assumptions being made by the original author 'Bitpsycho'.

## Data Files Structure

Battlescribe makes it easy for us - it basically has 2 types of files:

* The game system file - in our case 'Vanguard.gst'.
* Any number of additional data file - in our case we use a data file for each warband.

The game system file contains the basic objects that define the game system structure, profile category types, unit categories, (shared) rules and entities.

The warband files inherit all data defined in the main game system file and add additional content to combine a game system & validation for the specific warband.