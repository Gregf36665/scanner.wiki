# Users table

## Overview
The users table is used to keep track of all of the people who can check out gear.  The program will search here for a valid user ID and check if the user has been blacklisted.  Assuming that the user is found and permitted to checkout the gear the program will allow them to check out an item.

## Schematic

CREATE TABLE users (id TEXT PRIMARY KEY, first_name TEXT NOT NULL,
last_name TEXT NOT NULL, status INTEGER NOT NULL, contact TEXT NOT NULL);

## Detailed description
### id
The id is the value of the bar code scan.  This could contain both letters and numbers so the type is set to text.  
###first_name/last_name
The name fields need to be filled in to match the id to a specific person.  
###status
The status can have two values, 0 or 1.  1 is for an active user, 0 is for a blacklisted user.  In the long run it could be possible to have specific items assigned to certain numbers to limit the amount of gear given to certain people.  
###contact
The contact field is normally an email.  In the long run there might be a script that will look for people who have not returned their gear in time and send a friendly reminder to bring their gear back.