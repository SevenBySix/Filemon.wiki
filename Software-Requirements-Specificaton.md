# Filemon
IEEE System Requirements Specification

# Software Requirements Specification
## For  Filemon
Version 0.01 approved
Prepared by Jamel Addahoumi
Team 1
28 Oct 2022
Table of Contents
=================
  * [Revision History](#revision-history)
  * [Introduction](#1-introduction)
    * 1.1 [Purpose](#11-purpose)
    * 1.2 [Document Conventions](#12-document-conventions)
    * 1.3 [Intended Audience and Reading Suggestions](#13-intended-audience-and-reading-suggestions)
    * 1.4 [Product Scope](#14-product-scope)
    * 1.5 [References](#15-references)
  * [Overall Description](#overall-description)
    * 2.1 [Product Perspective](#21-product-perspective)
    * 2.2 [Product Functions](#22-product-functions)
    * 2.3 [User Classes and Characteristics](#23-user-classes-and-characteristics)
    * 2.4 [Operating Environment](#24-operating-environment)
    * 2.5 [Design and Implementation Constraints](#25-design-and-implementation-constraints)
    * 2.6 [User Documentation](#26-user-documentation)
    * 2.7 [Assumptions and Dependencies](#27-assumptions-and-dependencies)
  * [External Interface Requirements](#external-interface-requirements)
    * 3.1 [User Interfaces](#31-user-interfaces)
    * 3.2 [Hardware Interfaces](#32-hardware-interfaces)
    * 3.3 [Software Interfaces](#33-software-interfaces)
    * 3.4 [Communications Interfaces](#34-communications-interfaces)
  * [System Features](#system-features)
    * 4.1 [Player navigation within local machine](#41-Player navigation within local machine)
    * 4.2 [Filemon battling and capturing](#42-Filemon battling and capturing)
    * 4.3 [Filemon Trading](#43-Filemon Trading)
    * 4.4 [Persistent player progress](#44-Persistent player progress)
  * [Other Nonfunctional Requirements](#other-nonfunctional-requirements)
    * 5.1 [Performance Requirements](#51-performance-requirements)
    * 5.2 [Safety Requirements](#52-safety-requirements)
    * 5.3 [Security Requirements](#53-security-requirements)
    * 5.4 [Software Quality Attributes](#54-software-quality-attributes)
    * 5.5 [Business Rules](#55-business-rules)
  * [Other Requirements](#other-requirements)
* [Appendix A: Glossary](#appendix-a-glossary)
* [Appendix B: Analysis Models](#appendix-b-analysis-models)
* [Appendix C: To Be Determined List](#appendix-c-to-be-determined-list)




## Revision History
| Name            | Date        | Reason For Changes  | Version   |

| Jamel Addahoumi | 28 Oct 2022 | Initial draft       | 0.01      |

## 1. Introduction
### 1.1 Purpose 

Filemon is a game and it's primary purpose is casual entertainment

### 1.2 Document Conventions

None

### 1.3 Intended Audience and Reading Suggestions

This document is intended for individuals with a very basic level of general computer skills

### 1.4 Product Scope

Filemon is intended to be a very simple minimalistic spinoff of the game pokemon. The game is built around simplicity and aims to achieve a very basic imitation of many functions inherent to the pokemon video games

### 1.5 References
None

## Overall Description
### 2.1 Product Perspective

This game is being made as a means of honing this groups own programming skills and to also facilitate gaining experience with collaboration. 

### 2.2 Product Functions

The user must be able to navigate their computers file structure and battle, trade, and capture filemon. 

### 2.3 User Classes and Characteristics
None

### 2.4 Operating Environment

The game is designed to be run from a terminal window on linux or windows

### 2.5 Design and Implementation Constraints

The scope of this project is fundamentally limited by the time allotted to work on it

### 2.6 User Documentation

The game will have in-game keybind help so that users know which keyboard keys do what in the game

### 2.7 Assumptions and Dependencies

It will be assumed that players have a basic understanding of role playing video games

## External Interface Requirements

### 3.1 User Interfaces

The keyboard keys wasd will be used to navigate the player in the world and to navigate the players menus. The e key will be used to confirm choices in the game. Other key binds will be added as necessary to interact with various game features. The game will output text to a terminal window. The text will be shaped such that it intuitively represents a navigable game area. 

### 3.2 Hardware Interfaces

It is assumed players have a modern computing environment complete with a keyboard and monitor. 

### 3.3 Software Interfaces

python keyboard class - used to get keyboard input from user
python pickle class - used to save user data in json format
python os class - used for various os functions in the users terminal
python 3.10 will be the minimum python version

### 3.4 Communications Interfaces

It is intended for data to be sent to and from a server and client executable in ftp for the purpose of trading filemon

## System Features
This template illustrates organizing the functional requirements for the product by system features, the major services provided by the product. You may prefer to organize this section by use case, mode of operation, user class, object class, functional hierarchy, or combinations of these, whatever makes the most logical sense for your product.

### 4.1 Player navigation within local machine
4.1.1   Description and Priority

This is the highest priority feature as it must exist for all other features to work properly. This feature refers to the player being able to move their character around inside of the game world. 

4.1.2   Stimulus/Response Sequences

On the player pressing the keys on their keyboard associated with moving in different directions the in game character will move in and out of files in game and this movement will be represented in the terminal through simple text.
The player will be able to press a keyboard button to determine where certain folders lead without moving into them.
The player will be able to press a keyboard button to interact with and initiate battle with filemon

4.1.3   Functional Requirements

The game will need to be able to scan files and directories on the local machine.
The game will need to be able to track where the players current location is within the users directories
The game will need to output text to the terminal the game is running on such that the player can intuitively navigate around within the game
The game will need to be able to get keyboard input from the user
The game will need to determine if it's process has permission to access any files or directories that the player attempts to access before the game tries to access them. 

### 4.2 Filemon battling and capturing

4.2.1   Description and Priority

This feature refers to being able to use captured filemon to battle and capture other filemon. This is a high priority feature because it is the core gameplay

4.2.2   Stimulus/Response Sequences

The player will use keyboard keys to navigate in battle menus to choose the action their filemon will take during the battle with the opposing filemon
Upon choosing varying options such has fight or run the game will respond accordingly

4.2.3   Functional Requirements

The game must get keyboard input from the user
The game must keep track of the battle action that the player currently has selected
The game must use attributes from the user system to generate filemon
The game must use attributes from filemon in execution of battle actions
The game must be able to go back to the overworld after battles

### 4.3 Filemon Trading

4.3.1   Description and Priority

This feature refers to connecting to another on-going game session on another machine and trading filemon back and forthThis feature is medium priority because it adds significant enjoyment and complexity to the game but is difficult to implement. 

4.3.2   Stimulus/Response Sequences

The game must have a text based ui for selecting filemon to trade, therefore on presses of certain keyboard keys the game must scroll through and display obtained filemon for the user and also be able to display those filemons attributes

4.3.3   Functional Requirements

Trading will require networking with other machines running the game. This will likely be achieved by a server executable being included in the project that game clients can connect to. 
Other requirements TBD1

### 4.4 Persistent player progress

4.4.1   Description and Priority

This refers to saving and loading player progress. This feature is high priority because it is critical to the players enjoyment of the game

4.4.2   Stimulus/Response Sequences

On pressing the keyboard bindings for saving and loading progress will be saved and loaded from a file in the games root directory

4.4.3   Functional Requirements

The game will need to write progress to a file in the games directory
The game will need to read progress from that same file and populate in game objects based on its content

## Other Nonfunctional Requirements

### 5.1 Performance Requirements

With the game being text based and running in a terminal window local hardware does not need to be high end.

### 5.2 Safety Requirements

Addiction may result from Filemon. Players may need to be reminded to take breaks and touch grass. 

### 5.3 Security Requirements
All data used by the game is saved only on the players local machine. Generated Filemon are made based on properties of files and are not the users files themselves. The games code is also open source. 

### 5.4 Software Quality Attributes

The game must be run using python 3.10. The user will also have to be somewhat fluent in how video games usually work since text based games can sometimes not very be user friendly since they do not have clean crisp ui elements. Setting up the server element for the games trading function will also likely require some intuition from the user

### 5.5 Business Rules

TBD2

## Other Requirements
The game assumes the user is running the game on a windows or linux operating system
### Appendix A: Glossary
Filemon - An in game entity generated based on attributes of files on a users computer
### Appendix B: Analysis Models
N/A
### Appendix C: To Be Determined List
TBD1 - Team 1's networking division is still making active progress on making a server and client python script talk to eachother, and this progress is not yet reflected in the state of the game
TBD2 -  We have no business rules