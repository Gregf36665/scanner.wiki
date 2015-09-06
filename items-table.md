# Items table

## Overview
The items table is used to keep track of all of the gear owned by the dispatch center.  The program will search here when an item is scanned to ensure that the item exists.

## Schematic

CREATE TABLE items (id TEXT PRIMARY KEY, name TEXT NOT NULL, family TEXT NOT NULL);

## Detailed description
### id
The id is the value of the bar code scan.  This could contain both letters and numbers so the type is set to text.  
###name
The name field is to specify what the item is
###family
The family specifies what type of equipment the gear is.