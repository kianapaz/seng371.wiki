## Introduction

We decided to reuse our project from milestone 1, the open-source project, Freeplane. Freeplane is an open-source application that makes it easier to create, edit, view, and share mind maps. Freeplane is an application that is meant to aid in information sharing, mind mapping, and increase productivity. It is a java-based application that runs on Linux, Windows, and MacOS. The Freeplane repository is mainly written in Java, and therefore will be relatively helpful when using an IDE. Another reason we choose to continue using this Open Source project was that it has established test files in all the folders. These tests were run and tested in an IDE, which helps when refactoring code. 

In Milestone 1, Continuous Integration was implemented to the Freeplane repository. Multiple workflow files were added to the repository that tracks and runs Github Actions, for Continuous Integration. Freeplane is a large Open Source project so it is bound to have deprecated code and code smells. The goal of Milestone 2 is to identify examples of code smells then refactor and test the refactored code.

## Code Smells
Code Smells are not very apparent when skimming through a repository. In order to find examples of code smells, we had to search through the Java files and read through the code to understand what the file was doing. A useful tool to find and refactor the code smells was using an IntelliJ IDE. The repository was previously built to be compatible with Eclipse to optimize its tools. To better understand the Freeplane code and search through the code, the IntelliJ IDE was set up and allowed for easier testing.  Originally there is a builder file for easy usage meant for Eclipse, but Eclipse was not compatible with the current project due to a missing Eclipse build file, IntelliJ was used instead and allowed for us to do an initial run through and ensure the tests already created were successful.  
 
In order to search for examples of Code Smells, we had to individually search each Java file and determine if we believed the code needed refactoring. It was difficult because this Open Source Project makes use of Google Guice Imports which can be confusing when seeing when and where a method is called. However, the imports use `Override` and `Injects` which tell the program how to inject dependencies. The code itself contains methods and `@Override` methods within. This complicates the code since it was placed in that order for a specific reason and called upon in a specific order.  

The Open Source project has several Bloated and Dispensable examples of Code Smells. For this Milestone, we only choose two examples. We found examples of Code Smells: Dispensables, where the code is not in use, i.e. dead code,  or the code is duplicated. These code smells are easier to find because they are evident. Another code smell that was apparent in the repository was Bloaters: Long Methods. These methods were very verbose and were separated into methods to easier read the code. 

To help search for code smells, we imported the repository into IntelliJ. Using this IDE, it was easier to run all the tests as well as search each file for duplicate code, long methods, dead code as well as search for other code smells. There wasn't much luck in finding more code smells without spending a long time trying to understand the code and each function. 


## Refactoring
Once the code smells were determined, they had to be refactored. To begin this process, the repository was set up on a preferred IDE or code editor to then understand the code smell and create a better function to eliminate the code smells.

### Bloater: Long Method
The method `layoutContainer` contained two chunks of code which were updating a `Component center` values for the North, South, East, and West positions if their initially calculated values were 0. Theses updates were in pairs North and South, East and West. Austin noticed this and deduced that `layoutContainer` could be refactored with using the `Extract Method` approach, which reduce the bloat while also improving the readability.

For the first step Austin examined the code in its current state, using VSCode, to determine which parts were similar and which were different. This part was crucial in determining the new method's parameters, as he didn't want to create the code smell `Long Parameter List` accidentally. Austin decided to create a method which took in the following 5 parameters,
```java
Component[] cardinals, 
int[] cardinalValues, 
int minimumCenterValue,
Component centerComp, 
boolean northSouth
```
Austin was able to replace the 26 lines of code in `layoutContainer` with 6 lines. However, the 26 lines of code were moved into his newly created private method `cardinalAdjustments`. Austin couldn't reduce the code anymore due to North, South, East, and West requiring specific methods themselves. Nevertheless, Austin was able to successfully reduce the bloat of `layoutContainer` by 20 lines of code.

### Dispensables: Duplicate Code
Ama discovered that the method `showUpdateDialog` contained two sections of code that were nearly identical. The only difference between the two sections were the `Component` objects being passed, but both sections were adding 5 items to the `gridPane` variable. Adding headers, changing log buttons and updating the Freeplane’s labels were the items being added to `gridPane`. Austin and Ama analyzed these two code sections to determine which refactoring method would be best. We determined that the `Extract Method` refactoring would be the most simplistic and beneficial method.

Using VSCode Austin was able to determine which objects `gridPane.add()` took as a parameter. The `gridPane` is an object with type `JPanel` and `add()` takes two parameters, one is a `Component` and the other is a general `Object`. The general `Object` that was being passed was a variable `c` with an object type of `GridBarConstraints`, and this variable was passed to all the `gridPane.add()`. Whereas, the `Component` object was different for each call of `gridPane.add()`. Therefore, Austin created the `addItemsToGridBag` method which took the following 3 parameters:
```java
final GridBagContraints gBag,
final JPanel gPane,
Component[] pComp

// method call of Austin’s function
addItemsToGridBag(c, gridPane, paneComponents);
```
the `paneComponents` is a `Component` array which stored the 5 components that were initially being passed to `gridPane.add()`. Austin’s method was able to replace 20 lines of code from `showUpdateDialog` with 8 lines of code. 


### Bloater: Long Method 2
We discover that the method `createAddIns` was bloated with code that was executing the `modeController.addAction()` method, but with different parameters being passed with `addAction()`. Austin analyzed this code to determine the best refactoring method, he concluded that, once again, the `Extract Method` approach was best. This was because `modeController.addAction()` was sprinkled all over the `createAddIns` method due to its new parameters being initialized.

Using VSCode to edit the code Austin had to first determine which type of object `addAction` takes. Determining this would dictate which type of data structure he could use. Upon hovering over `addAction` within VSCode Austin learned that `addAction` accepts objects of type `AFreeplaneAction` as its parameter. With this knowledge Austin decided the best approach was to store all the parameters within a `AFreeplaneAction` array and created the method `modeActionAddition`. The `modeActionAddition` method takes a `AFreeplaneAction` array called `addThese` as its parameter. A for-loop then iterates over all the elements, `i < addThese.length`, of the `addThese` array and executes the following code, `modeController.addAction(addThese[i])`. With this new method Austin was able to replace 18 lines of code with 6 lines. However, for readability purposes some of the initialized arrays have their values on separate lines instead of one. Here is an example of such an array,
```java
AFreeplaneAction[] actionsToAddTwo = new AFreeplaneAction[]{
             new IconSelectionPlugin(),
             new NewParentNode(),
             new SaveAll(),
             new SortNodes(),
             new SplitNode()    
       };
```
instead of this,
```java
AFreeplaneAction[] actionsToAddTwo = new AFreeplaneAction[]{new IconSelectionPlugin(), new NewParentNode(), new SaveAll(), new SortNodes(), new SplitNode()};
```

## Testing Code
Once the code was refactored, Kiana took the changes and imported them into the IntelliJ IDE. From this point, it was much easier to understand the code and navigate to the newly created test files. The first step was to examine the refactored code and compare to the original code. Once there was an idea on what the changes have done and how to implement new changes it was time to begin testing. 

To test the code, the IntelliJ IDE has a `Run All Tests` feature that can run all the tests and display if any are failing. 
![](https://user-images.githubusercontent.com/49790257/158737583-4fce184c-9cb9-4bc7-80b9-df6c21d1eb97.png)
This feature was utilized throughout the entire testing process because it shows exactly where a test would fail and why it failed. In this case all the tests were successful before the test additions and after the test additions. 
![](https://user-images.githubusercontent.com/49790257/158737644-6c6fe3b1-cb8d-48f1-a49b-19ac6e80fb6f.png)
This image shows that after all the tests were added the 267 total tests were successful. 

### Bloater: Long Method - BorderLayoutTest
The test, `BorderLayoutTest` was the second test file created to test the refactored code. At first, the test appeared to be straightforward. The refactored function `cardinalAdjustments` also had to be adjusted to be `public static` for it to be called in the test file. To test the function, Kiana had to re-create the environment in which the refactored function was used for. Kiana copied a test environment in initializing the variables:
```java
        int minimumCenterHeight = 5 / 10;
        Component north = getLayoutComponent(NORTH);
        int northHeight = north != null ? north.getHeight() : 0;
```
However, there was an issue when trying to call `getLayoutComponent(NORTH);`. The method was not found, even though it is a public method from third party code. Kiana searched the internet for a solution as to why it was not importing, but no luck. After trying to call the refactored function without a component, we realized it wasn't properly testing the function. 
It took time searching the entire repository and all the uses throughout the repository to understand why the third party function was not being imported. Kiana found the solution to add an `extends` to the main test class. 
```java
public class BorderLayoutTest extends BorderLayout {}
```
This was the determined solution. Once the `extends BorderLayout` was implemented, Kiana was able to test the cardinal adjustments and assert if they were present after calling the refactored code. Once running the test file, the refactored function was successful and so was the test file. The below image shows the test file as well as its success after running. 
![](https://user-images.githubusercontent.com/49790257/158739575-48d06ccc-dbf9-489b-ac40-f9d7ec7ce67e.png)

### Dispensables: Duplicate Code - UpdateCheckActionTest
After examination, a test file, `UpdateCheckActionTest` was created. The tests used the Junit library because it was already used in the other test files in the Freeplane repository. The first step for the test file is to re-create the environment that uses the refactored code. In this test file, it was to use the newly created function `addItemsToGridBag` where it accepts a GridBagConstraint, JPanel, and a Component.  

The first issue encountered was that the function itself would not import. The IDE was unable to find the function and it was unclear why it couldn't. After some investigation and googling, Kiana determined it was because the function was private. After changing it to the public, it still ran into an issue, however, the IDE changed the function to be public static and this corrected these issues.
Once the method was imported, the environment that calls the method had to be setup. In this case, Kiana made use of the Google Guice Imports and used a `@Before` method. This method runs beforehand every time this test is excuted. This is where it calls the refactored function.
```java
    @Before
    public void gridSetUp() {
        paneComponents = new Component[] {emptyLabel, emptyLabel, emptyLabel, emptyLabel, emptyLabel};
        addItemsToGridBag(gridConstraints, gridPane, paneComponents);
    }
```
The remainder of the test was relatively straightforward. The test now ensured the `addItemsToGridBag` function properly created and added items to the grid. In order to test these items, the `assert` tests were used. 
```java
        Arrays.stream(paneComponents).collect(Collectors.toList()).stream().forEach(value -> {
            assertEquals(value.getAlignmentX(), 0.0, 0);
            assertEquals(value.getAlignmentY(), 0.5, 0);
        });
```
This is an image demonstrating that the test passed, and the refactored code was successful in removing the long method by splitting it into another method. 
![](https://user-images.githubusercontent.com/49790257/158737609-43b22840-4cfa-434a-8963-8d0d379862e4.png)


### Bloater: Long Method 2 - MModeControllerTest
This test, `MModeControllerTest` was by far the most difficult test for the refactored code. The initial steps for setup were the same. The refactored function `modeActionAddition` was changed to be `public static`, to allow for the test function to call and test this function. Once the environment was set up, the refactored function was then called. But the test file kept throwing a `NullPointerException`.
  
Kiana again searched the internet and believe that it was the environment setup that was incorrect. There wasn't any luck found googling a solution. Kiana then searched the IDE for the same implementations in the repository, and found that it was this line of code throwing the exception: `MModeController modeController = new MModeController(controller);`. This line of code should've properly functioned but was not. It was found in the other files that it appeared that the `super()` calls were called before the data was initialized, causing this exception. However, Kiana found that it was in fact the code in the repository that was not functioning correctly. This was quite time-consuming to find the root problem as well as determine that it was in fact the code `MModeController` and not the implementation that was causing the issue.  

Kiana spent some time trying to fix the problem but to no avail. She then changed her direction and created another refactored function `modeActionAdditionController` that used a `Controller control` as opposed to the `MModeController`.
The original refactored function that is used: 
```java
    public static void modeActionAddition(MModeController controller, AFreeplaneAction[] addThese){
		Arrays.stream(addThese).forEach(itemToAdd -> {
			controller.addAction(itemToAdd);
		});
    }
``` 
The newly created function alongside the other refactored function:
```java
	public static void modeActionAdditionController(Controller controller, AFreeplaneAction[] addThese){
		Arrays.stream(addThese).forEach(itemToAdd -> {
			controller.addAction(itemToAdd);
		});
	}
``` 
The `modeActionAdditionController` was also used as a refactored function, and replaced other calls that are
`controller.addAction();`, whereas the `modeActionAddition` replaced the function calls `modeController.addAction();`. Kiana refactored other portions of the file for easier readability by re-arranging the function calls, variable initializations and adding white space. 
This function was then tested in the test file instead. Kiana found it was completely successful, which shows that the refactored function is working how it was intended.  

Overall, in a real-world application, the MModeController problem would be solved and the test function would also call the other refactored function. However, this was too time-consuming and too much to learn in a short period of time, especially since we had to learn all about the code and how it was functioning. 
Below is an image of the test running successfully and testing the second refactored function created. 
![](https://user-images.githubusercontent.com/49790257/158739778-c070aea6-abcd-4528-8817-a5cc4e59c630.png)

### Dispensables: Dead Code
This refactoring is the easiest because dead code is commented out and is no longer in use. To refactor the code, the commented out portions are simply removed. The files then look cleaner and are easier to read and understand. There is no testing involved because the tests passed beforehand and continue to pass afterwards. 


The testing position of Milestone 2 was a great learning experience on how not just refactoring code can be difficult, but testing the refactored code can be difficult. If a mock environment cannot properly recreate the refactored environment, then it isn't properly tested if the refactoring was successful. It is helpful to have a basic knowledge of Java and Junit tests to set up and test the refactored code. However, it is most difficult to test if the code in the repository doesn't function properly. This was the case found in `MModeControllerTest` file. But the refactored code was then also tested. 

## Team Work Log
A log book that tracks our work times and tasks performed of all work that team members.

### Austin
- 1 Hour: Researching topics related to the JUnit tests used in Freeplane.
- 1 Hour: Setting up the repo locally and running the JUnit test files.
- 1 Hour: Scanned the Java files in the freeplane directory for code smells. Found a bunch of Bloater: Long Method ones, but only created an issue for one. Wanted to wait and see if other code smells were present.
- 30 minutes: Searched more files for other types of code smells, but was unsuccessful, therefore added another bloater code smell to bring our total to 4 code smells found.
- 2 Hours: Refactored all 3 (Long Method, Duplicate Code, and Long Method 2) code smells that were discovered.
- 30 minutes: Created the Pull Request for the refactored code, Closed all the relevant issues, Updated the Kanban board, Updating the Wiki page.
- 50 minutes: Writing the Bloater: Long Method information on the planned refactoring and the steps performed.
- 50 minutes: Writing the Bloater: Long Method 2 information on the planned refactoring and the steps performed. Added Formatting to both Bloater sections.
- 50 minutes: Added the information on the planned refactoring and the steps performed to the Dispensables: Duplicate Code section
- 20 minutes: Final read over of Wiki page.
### Kiana
- 20 minutes: Filing in the Milestone 2 section with the initial information.
- 1 Hour: Looking into the code of the Freeplane Repository and searching through each file to find examples of code smells.
- 1 Hour: Scanned the Java files in the freeplane directory for code smells. Found a bunch of Bloater: Long Method ones, but Austin already created an issue for one. Discovered possibly a Dispensable: Dead Code smell and created an issue for this section of code. 
- 1 Hour: Making additions to Milestone 2 Wiki, and creating new tests for the Code Smells determined. 
- 2 Hours: Writing the tests to test the refactored code. Learning more about Junit and its implementations. Creating a new test file for each refactored file. Ran into issues when importing libraries, found I had to ensure the functions were public and static. Once that was sorted, I had to recreate a test environment. 
- 1 Hour: Spent the whole day trying to find why the test environment wasn't functioning properly, realized it was the code that wasn't running properly. But it wasn't straightforward to run and understand that it was not working properly. Created another refactored function that was testable. 
- 1 Hour: Update the wiki to reflect what I learnt about creating the tests and ensuring the tests were working. Added images and code examples to display the testing process. 
### Ama
- 30 mins: Filling out introduction of milestone 2 report
- 1 hour: Looking for code smells in Freeplane Repository, searching through each file.
- 1 hour: searching through each java file for code smell. Found other instances of long method for which Austin had created an issue.
- 2 hour: Searching through java files for code smells. Found an instance of a Dispensable: Code Duplicate and created an issue for the code smell and added it to the kanban board. Analyzed the code and identified that refactoring could be done with "Extract method".
- 1 hour: Updating Milestone 2 wiki with code smell information as well as updating the introduction. 
- 30 mins: Researching more on junit tests and how to implement them for the refactored code.
- 1 hour: Overview of the final wiki page and making edits where needed.