## Introduction
The Open-Source project we chose was Freeplane. 
Freeplane is an open-source application developed to aid in thinking, information sharing, and increasing productivity at work, home, and school. To achieve this Freeplane has integrated mind mapping and mapped information software into its core. Finally, Freeplane can be executed locally or portably on any operating system that has the latest version of Java installed. Freeplane was developed in Java using both OSGi and Java Swing.  

We discovered Freeplane on the SourceForge website and the main factor in our decision was the lack of a continuous integration script. However, we did like what Freeplane was trying to achieve with their software. As students, we are always looking for tools to improve our productivity. Another deciding factor was that Freeplane had a build script already completed. Which helped immensely when adding continuous integration

## Migration to CI
**(describe which changes you had to make to move it to GitHub CI, which challenges did you encounter and how did you save these challenges.)**

(Key points of what was needed, convert to an actual paragraph near the end)<br/>
Changes:
- Setup the build process in GitHub Actions using **Gradle with Java**.
- Created the gradle wrapper locally allowing for gradle build to be executed.
- Added the `.github/workflows` directory. Within this directory added the `gradle.yml` and the `gradle-workflow2.yml` workflows.

Challenges:
- The `gradle.yml` was failing the gradle execution process due to the missing "`:kitfox-svg-salamander-1.1.1-p1:`" file. 
- The gradle version and JDK version had to be specified in order to have a successful build. This was a difficult issue to fix because of the lack of description returned by the build failures. 
- Attempted to add a new workflow using ANT. However, the repo was not setup to use a `build.xml` file.
- After adding a Matrix Build Strategy to workflow 2, one of the builds failed all versions of OS and JDK versions specified. 

Saves:
- We discovered our `gradle.yml` worked fine on a forked version of the open source project. Thus, Austin compared our seng371 repo with the forked repo.
- The comparison showed that our seng371 repo was missing a `lib` folder, `.gitattributes`, and a `.travis.yml` file which were all present in the forked repo.
- Austin verified in his own private copy of our seng371 repo that the addition of these files indeed cause the gradle.yml file to execute properly and passed all tests.
- Kiana abandoned the Java CI with ANT after realizing that it would be too much work to add a new `build.xml` file. 
 

Migrating Freeplane to continuous integration (CI) was not as smooth as initially presumed. We thought the only change required was the addition of a GitHub workflow to the repo, but we were wrong. After the addition of the Gradle with Java workflow in the `.github/workflows` directory, we also needed to add all the Gradle wrappers for the Gradle build to execute. This is when our problems started to occur.

The first problem we encountered was specifying the correct JDK and Gradle version within the gradle.yml file. This required executing the gradle.yml file numerous times because the build failures did not provide descriptive feedback on why they failed. The solution was using JDK version 11 with the following line, “`gradle/gradle-build-action@v2`” in the Gradle setup, and then everything was built successfully. However, once the builds were successful the executions were failing now.

The next problem we encountered was executing the build.gradle file. Upon the executions failing we received the error that the following file was missing, "`:kitfox-svg-salamander-1.1.1-p1:`" and we were thoroughly confused as to why it was missing a file. Because we had cloned this repository from the original repository. Kiana decided to fork the original repository and run our `gradle.yml`. To properly run the original Freeplane repo, a workflow was added and tested. This build file also failed the preliminary run-through. However, the Gradle version had to be specified in order to properly run. Once that was fixed, the build was successful. Which meant the Freeplane version we had was missing either a dependency that it wasn't properly retrieving or a file was missing. 

With this knowledge in hand, Austin and Kiana started doing a comparison of the forked repository and this cloned repository. This comparison proved to be quite beneficial because we discovered our cloned repository was missing a `.gitattributes` file, `.travis.yml` file, and a `lib` folder. To verify that missing items were indeed the issue a copy of our cloned repository was run with the missing items, and the gradle.yml was built and executed successfully. When we pushed the three missing items to the cloned repository we discovered our last problem.

The last problem we encountered was during the pushing of the missing items the lib folder was not being pushed. We looked all over the repository to figure out why, as the `lib` folder was located in a subdirectory. Within the subdirectory, a `.gitignore` file was present but did not include a line indicating that the lib folder should be ignored. After some more searching and testing, it was discovered that the .gitignore file located in the root of the repository was the culprit. Within the root .gitignore file was a line containing lib. Once this line was commented out we were able to successfully upload the final missing item to our cloned repository and successfully run our `gradle.yml` file.


## CI Workflows
**Workflow 1:**  
The first CI Workflow was set up with the Github built-in Configure `Java with Gradle`. The initial setup required troubleshooting in order to have a successful build. In doing so, the `gradle.yml` file was edited to specify the JDK version as well as run on OS: Mac, Ubuntu, and Windows. This Workflow is different from the other two because it is only triggered when there are changes, additions or deletions on a `Branch-Protection-Rule`. It will use a Matrix Build to build and test the Freeplane code using the most recent versions of Mac OS, Ubuntu OS and Windows OS, as well as the two newest versions of the JDK. 

**Workflow 2:**  
The second CI Workflow was also set up with the Github built-in Configure `Java with Gradle`. Once it was setup, the workflow 2 file, `second_workflow.yml`, was edited to use a Matrix Build that would run on the OS: Mac, Ubuntu and Windows. The Matrix Build also contains the Java JDK versions 11 and 17 to build and test the code of Freeplane. This workflow is triggered whenever there is a change to the code in the repository. If a Pull Request is created, the CI is triggered and the `gradle.yml` file will build with the changes. Alerting if it is successful or not. This workflow also contains a `fail-fast` and `continue-on-error` which is used when the code is tested on an experimental build which may fail. In this case, the experimental build will fail because the JDK version 8 is not compatible with Freeplane. 

**Workflow 3:**   
The third CI Workflow was created originally as a second workflow, and kept for testing purposes. 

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
- 30mins: Wrote the initial rough draft of the Migration to CI section.
### Kiana
- 1 Hour: Setup GitHub repo and initial Wiki page, Added Austin, Ama, TA's, and Jens to repo, Pushed the cloned open source project to the repo
- 1 Hour: Looking into integrating CI. 
- 2 Hour: Searching GitHub Actions for Continuous Integration, set-up initial steps for Gradle build. 
- 1 Hour: Trying to fix failing build in GitHub Actions. 
- 30 mins: Added branch protection.
- 1.5 Hour: Running and editing grade build file to determine the reason for the build failures. Comparing to the parent repository of Freeplane. Troubleshooting with gradle. reviewing the fix made by Austin, merging pull requests, editing the branch protection rule. 
- 1 Hour: Adding a second workflow, looking into how to make it more advanced. Made the mistake of trying to create an ANT workflow, but it did not have the build.xml file. 
- 1 Hour: Looking into different additions that can be made to the build and test file for CI. Added advancements to the workflows, added a Matrix Build and Experimental build. Updating the Wiki as well. 
- 30 min: Renaming files, and running build. 
- 1 Hour: Updating Wiki and Workflows. 
### Ama
- 1 Hour: Searching GitHub Topics
- 1 Hour: Looking into different workflows and their pros and cons. 
- 2 Hours: Created a second workflow with an experimental failure.
- 1 Hour: Updating wiki documentation.
- 1 Hour: Researching advancements for the workflows other than the build matrix.