## Introduction
description of chosen project

We decided to reuse our project from milestone 1, the open source project, Freeplane. Freeplane is an open source application that makes it easier to create, edit, view and share mind maps. It is a java-based application that runs on Linux, Windows and MacOS. 

We have implemented continuous integration on Freeplane by adding multiple workflows and a continuous integration script to the repository. Freeplane has a lot of java files and code. With this, there is bound to be some code smells in some files. The goal of this milestone is to identify some code smells and refractor them. 

## Code Smells
describe the identified code smells and how you identified them

Code Smells are not very apparent when skimming through a repository. In order to find examples of code smell, we had to search through the Java files and read through the code to understand what the file was doing. A useful tool to find and refactor the code smells, was using an IDE, specifically IntelliJ. The repository was previously built to be compatible with Eclipse to optimize its tools. To better understand the Freeplane code and search through the code, the IntelliJ IDE was setup and allowed for easier testing.  Originally there is a builder file for easy usage meant for Eclipse, but Eclipse was not compatible with the current project due to a missing Eclipse build file, IntelliJ was used instead and allowed for us to do an initial run through and ensure the tests already created were successful.  
 
In order to search for examples of Code Smells, we had to individually search each Java file and determine if we believed the code needed refactoring. It was difficult because this Open Source Project makes use of Google Guice Imports which can be confusing when seeing when and where a method is called. However, the imports use `Override` and `Injects` which tells the program how to inject dependencies. The code itself contains methods and `@Override` methods within. This complicates the code since it was placed in that order for a specific reason and called upon in a specific order.  

The Open Source project has several Bloated examples of Code Smells. For this Milestone we only choose two examples. We found examples of Code Smells: Dispensables, where the code is not in use or is duplicated. These code smells are easier to find because they are evident. 


## Testing Code
describe the coverage of the impacted code and any tests that you needed to add

## Refactoring
(include a subsection for each code smell)
Refactoring 1: describe the planned refactoring, describe which steps where performed and how (e.g., using the IDE). Use screen shots where appropriate. Describe an assessment of the merit of the result.  Demonstrate that the refactoring has not broken the software (run the unit tests)

### Bloater: Long Method

### Dispensables: Duplicate Code

### Bloater: Long Method 2

## Team Work Log
A log book that tracks our work times and tasks performed of all work that team members.

### Austin
- 1 Hour: Researching topics related to the JUnit tests used in Freeplane.
- 1 Hour: Setting up the repo locally and running the JUnit test files.
- 1 Hour: Scanned the Java files in the freeplane directory for code smells. Found a bunch of Bloater: Long Method ones, but only created an issue for one. Wanted to wait and see if other code smells were present.
- 30 minutes: Searched more files for other types of code smells, but was unsuccessful, therefore added another bloater code smell to bring our total to 4 code smells found.
- 2 Hours: Refactored all 3 (Long Method, Duplicate Code, and Long Method 2) code smells that were discovered.
- 30 minutes: Created the Pull Request for the refactored code, Closed all the relevant issues, Updated the Kanban board, Updating the Wiki page.
### Kiana
- 20 minutes: Filing in the Milestone 2 section with the initial information.
- 1 Hour: Looking into the code of the Freeplane Repository and searching through each file to find examples of code smells.
- 1 Hour: Scanned the Java files in the freeplane directory for code smells. Found a bunch of Bloater: Long Method ones, but Austin already created an issue for one. Discovered possibly a Dispensable: Dead Code smell and created an issue for this section of code. 
- 1 Hour: Making additions to Milestone 2 Wiki, and creating new tests for the Code Smells determined. 
### Ama
- 30 mins: Filling out introduction of milestone 2 report
- 1 hour: Looking for code smells in Freeplane Repository, searching through each file.
- 1 hour: Searching through java files for code smells. Found an instance of a Dispensable: Code Duplicate and created an issue for the code smell