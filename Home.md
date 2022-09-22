1. Welcome to the Filemon wiki!

## Project Description ##
Filemon is a text based role playing game. The world that the Filemon game takes place in is modeled after the player's machine's directories and files. Players can interact with their files in the form of Filemon. A Filemon is an entity that is based on a file that is found and acquired on the players machine. Players will be able to trade and battle with their collected Filemon. 

## Communication ##
https://discord.gg/TuqvvjuFnJ

## Team members ##
Team lead - Jamel Addahoumi
jameladdahoumi@gmail.com

Developer - Isaac Hutto
ihutto@usca.edu

Developer - Hunter Floyd
hf5@email.sc.edu

## Feature List ##
* Ability for player to navigate local file structure - Addahoumi
* Interaction with directories to move into them - Addahoumi
* Interact with various files to capture them as Filemon 
* Look at captured Filemon 
* connect to other filemon session over network - Floyd
* Trading Filemon over network - Floyd
* Battle Filemon
* Save game progress - Isaac Hutto
* Save game progress to local machine - Isaac Hutto
* Load game progress to new game session - Isaac Hutto
* Can choose character to represent player

## Data Required ##
* Player name(String) - Addahoumi
* Starting directory(String) - Addahoumi
* Players current directory(String) - Addahoumi
* Array of Filemon in player object(array) - Addahoumi
* json file holding save game(json) Isaac
* file path for save folder(string) Isaac
* remote IP for target or main(string) Floyd
* local or remote ports(Int) Floyd

## Platform ##
Python terminal

## Implementation Technologies ##
python keyboard and os modules
likely to use python socket ssl modules for networking.