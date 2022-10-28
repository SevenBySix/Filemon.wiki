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
Identify the product whose software requirements are specified in this document, including the revision or release number. Describe the scope of the product that is covered by this SRS, particularly if this SRS describes only part of the system or a single subsystem.

### 1.2 Document Conventions
Describe any standards or typographical conventions that were followed when writing this SRS, such as fonts or highlighting that have special significance. For example, state whether priorities  for higher-level requirements are assumed to be inherited by detailed requirements, or whether every requirement statement is to have its own priority.
### 1.3 Intended Audience and Reading Suggestions
Describe the different types of reader that the document is intended for, such as developers, project managers, marketing staff, users, testers, and documentation writers. Describe what the rest of this SRS contains and how it is organized. Suggest a sequence for reading the document, beginning with the overview sections and proceeding through the sections that are most pertinent to each reader type.
### 1.4 Product Scope
Provide a short description of the software being specified and its purpose, including relevant benefits, objectives, and goals. Relate the software to corporate goals or business strategies. If a separate vision and scope document is available, refer to it rather than duplicating its contents here.
### 1.5 References
List any other documents or Web addresses to which this SRS refers. These may include user interface style guides, contracts, standards, system requirements specifications, use case documents, or a vision and scope document. Provide enough information so that the reader could access a copy of each reference, including title, author, version number, date, and source or location.

## Overall Description
### 2.1 Product Perspective
Describe the context and origin of the product being specified in this SRS. For example, state whether this product is a follow-on member of a product family, a replacement for certain existing systems, or a new, self-contained product. If the SRS defines a component of a larger system, relate the requirements of the larger system to the functionality of this software and identify interfaces between the two. A simple diagram that shows the major components of the overall system, subsystem interconnections, and external interfaces can be helpful.
### 2.2 Product Functions
Summarize the major functions the product must perform or must let the user perform. Details will be provided in Section 3, so only a high level summary (such as a bullet list) is needed here. Organize the functions to make them understandable to any reader of the SRS. A picture of the major groups of related requirements and how they relate, such as a top level data flow diagram or object class diagram, is often effective.
### 2.3 User Classes and Characteristics
Identify the various user classes that you anticipate will use this product. User classes may be differentiated based on frequency of use, subset of product functions used, technical expertise, security or privilege levels, educational level, or experience. Describe the pertinent characteristics of each user class. Certain requirements may pertain only to certain user classes. Distinguish the most important user classes for this product from those who are less important to satisfy.
### 2.4 Operating Environment
Describe the environment in which the software will operate, including the hardware platform, operating system and versions, and any other software components or applications with which it must peacefully coexist.
### 2.5 Design and Implementation Constraints
Describe any items or issues that will limit the options available to the developers. These might include: corporate or regulatory policies; hardware limitations (timing requirements, memory requirements); interfaces to other applications; specific technologies, tools, and databases to be used; parallel operations; language requirements; communications protocols; security considerations; design conventions or programming standards (for example, if the customer’s organization will be responsible for maintaining the delivered software).
### 2.6 User Documentation
List the user documentation components (such as user manuals, on-line help, and tutorials) that will be delivered along with the software. Identify any known user documentation delivery formats or standards.
### 2.7 Assumptions and Dependencies
List any assumed factors (as opposed to known facts) that could affect the requirements stated in the SRS. These could include third-party or commercial components that you plan to use, issues around the development or operating environment, or constraints. The project could be affected if these assumptions are incorrect, are not shared, or change. Also identify any dependencies the project has on external factors, such as software components that you intend to reuse from another project, unless they are already documented elsewhere (for example, in the vision and scope document or the project plan).
## External Interface Requirements
### 3.1 User Interfaces
Describe the logical characteristics of each interface between the software product and the users. This may include sample screen images, any GUI standards or product family style guides that are to be followed, screen layout constraints, standard buttons and functions (e.g., help) that will appear on every screen, keyboard shortcuts, error message display standards, and so on. Define the software components for which a user interface is needed. Details of the user interface design should be documented in a separate user interface specification.
### 3.2 Hardware Interfaces
Describe the logical and physical characteristics of each interface between the software product and the hardware components of the system. This may include the supported device types, the nature of the data and control interactions between the software and the hardware, and communication protocols to be used.
### 3.3 Software Interfaces
Describe the connections between this product and other specific software components (name and version), including databases, operating systems, tools, libraries, and integrated commercial components. Identify the data items or messages coming into the system and going out and describe the purpose of each. Describe the services needed and the nature of communications. Refer to documents that describe detailed application programming interface protocols. Identify data that will be shared across software components. If the data sharing mechanism must be implemented in a specific way (for example, use of a global data area in a multitasking operating system), specify this as an implementation constraint.
### 3.4 Communications Interfaces
Describe the requirements associated with any communications functions required by this product, including e-mail, web browser, network server communications protocols, electronic forms, and so on. Define any pertinent message formatting. Identify any communication standards that will be used, such as FTP or HTTP. Specify any communication security or encryption issues, data transfer rates, and synchronization mechanisms.
## System Features
This template illustrates organizing the functional requirements for the product by system features, the major services provided by the product. You may prefer to organize this section by use case, mode of operation, user class, object class, functional hierarchy, or combinations of these, whatever makes the most logical sense for your product.
### 4.1 Player navigation within local machine
Don’t really say “System Feature 1.” State the feature name in just a few words.
4.1.1   Description and Priority
This is the highest priority feature as it must exist for all other features to work properly. This feature refers to the player being able to move their character around inside of the game world. 
4.1.2   Stimulus/Response Sequences
On the player pressing the keys on their keyboard associated with moving in different directions the in game character will move in and out of files in game and this movement will be represented in the terminal through simple text.
The player will be able to press a keyboard button to determine where certain folders lead without moving into them.
The player will be able to press a keyboard button to interact with and initiate battle with filemon
4.1.3   Functional Requirements
 Itemize the detailed functional requirements associated with this feature. These are the software capabilities that must be present in order for the user to carry out the services provided by the feature, or to execute the use case. Include how the product should respond to anticipated error conditions or invalid inputs. Requirements should be concise, complete, unambiguous, verifiable, and necessary. Use “TBD” as a placeholder to indicate when necessary information is not yet available.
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
 Itemize the detailed functional requirements associated with this feature. These are the software capabilities that must be present in order for the user to carry out the services provided by the feature, or to execute the use case. Include how the product should respond to anticipated error conditions or invalid inputs. Requirements should be concise, complete, unambiguous, verifiable, and necessary. Use “TBD” as a placeholder to indicate when necessary information is not yet available.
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