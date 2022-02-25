## Introduction
The Open-Source project we chose was Freeplane. 
Freeplane is an open-source application developed to aid in thinking, information sharing, and increasing productivity at work, home, and school. To achieve this Freeplane has integrated mind mapping and mapped information software into its core. Finally, Freeplane can be executed locally or portably on any operating system that has the latest version of Java installed. Freeplane was developed in Java using both OSGi and Java Swing.  

We discovered Freeplane on the SourceForge website and the main factor in our decision was the lack of a continuous integration script. However, we did like what Freeplane was trying to achieve with their software. As students, we are always looking for tools to improve our productivity. Another deciding factor was that Freeplane had a build script already completed. Which helped immensely when adding continuous integration

## Migration to CI
Migrating Freeplane to continuous integration (CI) was not as smooth as initially presumed. We thought the only change required was the addition of a GitHub workflow to the repo, however, there was much more troubleshooting involved. After the addition of the first workflow using `Gradle with Java` in the `.github/workflows` directory, we also needed to add all the Gradle Wrappers for the Gradle build to execute. The Gradle Wrapper is used to ensure every user is using the proper build script. However, once the Gradle Wrapper was added to the repo, the workflow 1 build was not successful.

The first problem we encountered was specifying the correct JDK and Gradle version within the `gradle.yml` file. This required executing the `gradle.yml` file numerous times because the build failures did not provide descriptive feedback on why they failed. The solution was using JDK version 11 with the following line, “`gradle/gradle-build-action@v2`” in the Gradle setup, and the build process in workflow 1 was successful. 

However, once the build was successful in workflow 1, the executions were failing the overall workflow 1. The execution of the build `.gradle file` was failing. We received the error that the following file was missing, "`:kitfox-svg-salamander-1.1.1-p1:`" and we did not know why it was missing a file. Because we had cloned this repository from the original repository. To troubleshoot this error, we forked the original repository and ran our `gradle.yml`.  To troubleshoot our current repo in comparison to the original Freeplane repo, a workflow was added to the original Freeplane repo. This workflow file also failed the preliminary build run-through. However, it was determined that the Gradle version had to be specified in order to properly run. Once that was fixed, the build was successful. Which meant the Freeplane version we had was missing either a dependency that it wasn't properly retrieving or a file was missing.

With this in hand, Austin and Kiana started doing a comparison of the forked repository and this cloned repository. This comparison was quite beneficial because we discovered our cloned repository was missing a `.gitattributes` file, `.travis.yml` file, and a `lib` folder. To verify that missing items were indeed the issue a copy of our cloned repository was run with the missing items, and the `gradle.yml` was built and executed successfully. When we pushed the three missing items to the cloned repository we discovered another issue.

Workflow 1 was still failing in Github Actions. This was due to missing items in the `lib` folder that was not being pushed. We troubleshot why the `lib` folder was not being pushed to the Main branch. The `lib` folder was located in a subdirectory, and within the subdirectory, a `.gitignore` file was present but did not include a line indicating that the `lib` folder should be ignored. After some more searching and testing, it was discovered that the `.gitignore` file located in the root of the repository was the culprit. Within the root, the `.gitignore` file was a line containing `lib`, which excluded this folder from being included in the push to the Main branch. Once this line was commented out we were able to successfully upload the final missing item to our cloned repository and successfully run our first workflow, `gradle.yml` file.

Once the first workflow was built successfully, it was straightforward on creating the other workflows. Initially, an ANT workflow was added to the repository. However, after realizing a `.xml` file would be required to build successfully, this workflow was abandoned. A second workflow was added. After tinkering with the possible advancements for the build system, an experimental parameter was added. The Experimental parameter allows for the build system to test the program and if it fails safely. The build will continue even if the experimental parameters fail.

A third workflow was created as well. This workflow was mainly used for testing purposes. In this workflow, a Docker Container was tested, but after testing with an additional dockerfile, it became too complicated to ensure a successful build and passing of tests. The third workflow was then edited to contain a `triage` feature, which it currently uses to detect if the Pull Request was from a bot and to ignore it if it is a bot.

All three workflow files contain a Build Matrix that will build and test the program on different OS versions. The first workflow is triggered when there are any edits to the Branch Protection Rule and is set up as a cron job to run every Friday at 8:30 am. The second and third workflows are triggered whenever a Pull Request is created or edit is pushed to the Main Branch. The third workflow also will build when there are open Pull Requests.

A limitation of using Github Actions is that it only allows for 3,000 minutes per month on Private Repositories. In a professional setting, a Private Repository is preferred since some businesses are selling a service their program provides. In our instance, it was preferred to keep the repository private, however, we were limited to a maximum time our Github Actions have to build the workflows. To test and build the changes made to the Workflow files required a lot of failing builds and troubleshooting to determine the reason for the failure. In doing this, we quickly used a lot of minutes given in the Github Actions plan. For a professional workplace, this limitation could be expensive due to the number of changes the code endures. Due to this limitation, the repository was made public, as there is no minute limitation.

To track these changes, the Kanban method was used. We used the Github Issues section as our Kanban board, where we added comments and addressed our remaining tasks for Milestone 1.


## CI Workflows
**Workflow 1:**  
The first CI Workflow was set up with the Github built-in Configure `Java with Gradle`. The initial setup required troubleshooting in order to have a successful build. In doing so, the `gradle.yml` file was edited to specify the JDK version as well as run on OS: Mac, Ubuntu, and Windows. This Workflow is different from the other two because it is either triggered when there are changes, additions, or deletions on a `Branch-Protection-Rule`, as well as is set up as a cron job that runs weekly at 8:30 am on Fridays. It will use a Matrix Build to build and test the Freeplane code using the most recent versions of Mac OS, Ubuntu OS, and Windows OS, as well as using the JDK version 11. Having this workflow on a cron job allows for Continuous Integration and Testing, and ensures the success of the builds if the latest OS versions change or any maintenance is required on the program. 

**Workflow 2:**  
The second CI Workflow was also set up with the Github built-in Configure `Java with Gradle`. Once it was set up, the workflow 2 file, `second_workflow.yml`, was edited to use a Matrix Build that would run on the OS: Mac, Ubuntu, and Windows. The Matrix Build also contains the Java JDK versions 11 and 17 to build and test the code of Freeplane. This workflow is triggered whenever there is a Push or Pull Request to the Main branch. If a Pull Request is created, the CI is triggered and the `gradle.yml` file will build with the changes and test. Alerting if it is successful or not. This workflow also contains a `fail-fast` and `continue-on-error` which is used when the code is tested on an experimental build that may fail. In this case, the experimental build will fail because the JDK version 8 is not compatible with Freeplane, but the build will still be successful because it is an experimental parameter. The Experimental feature is very helpful in a professional setting because it allows for a Pull Request to run safely and test the program on a new programming language version or Gradle version in this instance. 

**Workflow 3:**   
The third CI Workflow was created originally as a second workflow and kept for testing purposes. It is triggered when a Push or Pull Request is created on the Main branch, as well as if there is an open PR. This workflow uses the variable `triage` where it first detects if the PR is written by a bot. The `triage` feature can be quite helpful in a professional setting because it allows for a build to triage and find the next priority build.  In our case, the `triage` feature was used only if the Pull Request was not from a bot. This feature is also quite useful in a professional setting because it can specify who is allowed to run specific builds, especially if the builds deploy into a commercial setting. This feature can be used to specify if a person should not have build permissions and can also filter through spam PRs from bots.  
The third workflow then uses a Matrix Build to build and test the most recent OS, Windows, Ubuntu, and Mac, and uses the JDK version 11 and 17. The Gradle version is specified to 7.4 because the program uses deprecated Gradle features.    

## CI Change Scenario
**For Triggering Workflows 2 & 3:**   
To begin, a branch is created locally. On this branch, file changes are made, including additions or deletions. 
Once the changes are finalized the changes can be committed and pushed to the Main Branch. The screenshot below includes the current branch is being pushed to the Main branch. 
![](https://user-images.githubusercontent.com/49790257/155460414-655f1df1-1f9d-4d40-b6be-cb5d9c0f6597.png)
In Github, a Pull Request is now made to merge the changes from the local branch onto Main. 
The below image shows how the Workflow 2 & 3 are triggered to ensure the build and tests run successfully. 
![](https://user-images.githubusercontent.com/49790257/155460448-4061a33d-2592-4621-a3f1-9148fcba9952.png)
Once successful, another team member will review and approve the changes made. Once approved and merged, the Pull Request will again do another build. The image below shows that Workflow 2 & 3 were again triggered by the merge. Ensuring the build and tests were successful with the new changes. 
![](https://user-images.githubusercontent.com/49790257/155461012-dc74729a-97f8-435b-aa63-6879419ece33.png)

If there are any comments made to the PR, the user will then update their branch with those comments and re-push. This will again trigger a build for Workflow 2 & 3 until it is merged. 
Below is an image that outlines the control flow for Workflow 2 & 3. Both workflow 2 & 3 have the same control flow because they are triggered on Push to the Main branch and Pull Request on the Main branch.  

![](https://user-images.githubusercontent.com/49790257/155465964-1d47eb54-6982-477b-b0d8-2b4c658d1485.jpg)
  

**For Triggering Workflow 1:**    
To trigger Workflow 1, changes to a Branch Protection Rule will automatically trigger Workflow 1 in Github Actions. If a person edits the Branch Protection rule with any additions or deletions, it will trigger the build. This ensures that the changes are tracked continuously.
Workflow 1 is also set up as a cron job. It will build and test the Freeplane Repository every Friday at 8:30 am. This workflow is useful in a professional setting since it allows for continuous integration and checks for any maintenance needed on the code. 
Below is an image that outlines the control flow for Workflow 1.
![](https://user-images.githubusercontent.com/49790257/155644889-336be189-9dd2-4827-81f3-e8fc3c374475.jpg)

## Team Work Log
**A log book that tracks our work times and tasks performed of all work that team members.**
### Austin
- 1 Hour: Searching SourceForge
- 2 Hours: Searching GitHub Topics
- 1 Hour: Add information to ReadMe and Introduction on Wiki page
- 1 Hour: Researching which workflow template would work best and build instructions for open source project.
- 1 Hour: Setup Kanban board and created the initial 5 issues.
- 1.5 Hours: Researching the gradle.yml errors, comparing the seng371 repo with the forked repo for differences, Verifying that the missing files were the problem, pushing the verified missing files to the NeededFiles branch on the seng371 repo, creating the pull request to merge the NeededFiles branch with the main branch.
- 30 mins: Wrote the initial rough draft of the Migration to CI section.
### Kiana
- 1 Hour: Setup GitHub repo and initial Wiki page, Added Austin, Ama, TA's, and Jens to repo, Pushed the cloned open source project to the repo
- 1 Hour: Looking into integrating CI. 
- 2 Hour: Searching GitHub Actions for Continuous Integration, set-up initial steps for Gradle build. 
- 1 Hour: Trying to fix failing build in GitHub Actions. 
- 30 mins: Added branch protection.
- 1.5 Hour: Running and editing grade build file to determine the reason for the build failures. Comparing to the parent repository of Freeplane. Troubleshooting with gradle. reviewing the fix made by Austin, merging pull requests, editing the branch protection rule. 
- 1 Hour: Adding a second workflow, looking into how to make it more advanced. Made the mistake of trying to create an ANT workflow, but it did not have the build.xml file. 
- 1 Hour: Looking into different additions that can be made to the build and test file for CI. Added advancements to the workflows, added a Matrix Build and Experimental build. Updating the Wiki as well. 
- 30 mins: Renaming files, and running build. 
- 1 Hour: Updating Wiki and Workflows. 
- 30 mins: Working on the CI walkthrough example.
### Ama
- 1 Hour: Searching GitHub Topics
- 1 Hour: Looking into different workflows and their pros and cons. 
- 2 Hours: Created a second workflow with an experimental failure.
- 1 Hour: Updating wiki documentation.
- 1 Hour: Researching advancements for the workflows other than the build matrix.
- 30 mins: Merging a PR. 