## Introduction
Freeplane is an open-source application developed with the goal of aiding in thinking, information sharing, and increasing productivity at work, home, and school. To achieve this Freeplane has integrated mind mapping and mapped information software into its core. Finally, Freeplane can be executed locally or portably on any operating system that has the latest version of Java installed. Freeplane was developed in Java using both OSGi and Java Swing.

We discovered Freeplane on the SourceForge website and the main factor in our decision was the lack of a continuous integration script. However, we did like what Freeplane was trying to achieve with their software as being students we are always looking for tools to improve our productivity. We choose Freeplane also because it included a build script that would immensely help when adding continuous integration. 

## Migration to CI
**(describe which changes you had to make to move it to GitHub CI, which challenges did you encounter and how did you save these challenges.)**

(Key points of what was needed, convert to an actual paragraph near the end)<br/>
Changes:
- Setup the build process in GitHub Actions using **Gradle with Java**.
- Created the gradle wrapper locally allowing for gradle build to be executed.
- Added the .github/workflows directory. Within this directory added the Gradle.yml and the <ToBeAdded>.yml workflows.

Challenges:
- The gradle.yml was failing the gradle execution process due to the missing ":kitfox-svg-salamander-1.1.1-p1:" file. 
- The gradle version and JDK version had to be specified in order to have a successful build. This was a difficult issue to fix because of the lack of description returned by the build failures. 

Saves:
- We discovered our gradle.yml worked fine on a forked version of the open source project. Thus, Austin compared our seng371 repo with the forked repo.
- The comparison showed that our seng371 repo was missing a lib folder, .gitattributes, and a .travis.yml file which were all present in the forked repo.
- Austin verified in his own private copy of our seng371 repo that the addition of these files indeed cause the gradle.yml file to execute properly and passed all tests.

## CI Workflows
**(explain the workflows setup)**

## CI Change Scenario
**(describe a sample scenario with screen shots that shows the CI workflows at work)**

## Team Work Log
**A log book that tracks our work times and tasks performed of all work that team members.**
### Austin
- 1 Hour: Searching SourceForge
- 2 Hours: Searching GitHub Topics
- 1 Hour: Add information to ReadMe and Introduction on Wiki page
- 1 Hour: Researching which workflow template would work best and build instructions for open source project.
- 1 Hour: Setup Kanban board and created the initial 5 issues.
- 1.5 Hours: Researching the gradle.yml errors, comparing the seng371 repo with the forked repo for differences, Verifying that the missing files were the problem, pushing the verified missing files to the NeededFiles branch on the seng371 repo, creating the pull request to merge the NeededFiles branch with the main branch.
### Kiana
- 1 Hour: Setup GitHub repo and initial Wiki page, Added Austin, Ama, TA's, and Jens to repo, Pushed the cloned open source project to the repo
- 1 Hour: Looking into integrating CI. 
- 2 Hour: Searching GitHub Actions for Continuous Integration, set-up initial steps for Gradle build. 
- 1 Hour: Trying to fix failing build in GitHub Actions. 
- 30 mins: Added branch protection.
- 1.5 Hour: Running and editing grade build file to determine the reason for the build failures. Comparing to the parent repository of Freeplane. Troubleshooting with gradle. reviewing the fix made by Austin, merging pull requests, editing the branch protection rule. 
### Ama
- 1 Hour: Searching GitHub Topics