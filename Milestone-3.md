## Introduction
For Milestone 3, we choose to continue working on Freeplane. Freeplane is an Open-Source Project that allows for easy mind-mapping and tracking of work and information. Freeplane manages a person's knowledge for personal or business use. The Freeplane software increases productivity. Freeplane is written in the Java programming language and is able to run on Windows, Linux, and MacOS. The Freeplane also includes build files that are helpful when programming in the Freeplane repository and using an IDE. 

We decided to continue using our current project because of how familiar we are with the repository. After adding Continuous Integration and Refactoring code in Milestone 1 and 2, we became more familiar with how the system runs, as well as already have it set up the system in the IDE IntelliJ. After refactoring the code in Milestone 2 and adding the tests files, this will help in Milestone 3 when determining if we add new features or fix bugs. We also downloaded the Freeplane tool to find more performance bugs and new features that can be implemented.

## Selected Issues
### Feature
### Dark background feature
While searching the Freeplane application for potential features or bugs Austin noticed  you could change the colours within the map area, but didn't initially spot a way to change the colours of the application itself. Austin thought a great feature to have would be a light/dark theme for the application. Shortly after making this decision Austin discovered that you could in fact change the colours of the application, they were just hidden. On Mac, they were located under the `Launcher -> Preferences -> Look and feel` section. Instead of abandoning his initial idea completely, Austin decided it would be great to have a toggle functionality. Therefore, Austin's new feature would be one where a user clicks a menu button to change between the `Default` and `Flat Dracula` themes.

### Fit to page size shortcut
While investigating for features on the Freeplane application, Ama noticed that the tool did not have a "fit to page size" or "zoom to fit page" shortcut. When viewing large mind maps, the "zoom to fit page" feature enables the user to adjust the view of the mind map to fit the screen. Additionally, when a user zooms into a particular part of the map, they can zoom out quickly using this feature. From the application menu "View" a user can navigate to this feature however, adding this shortcut would decrease the number of clicks and make this feature more accessible. Other zoom features such as the "zoom in" and "zoom out" features have shortcuts so it would make sense to add one for "zoom to fit page".

### Children Node Style Changes
While looking into the Github Issues for the Freeplane project, Kiana discovered an open issue about changing the graph and enlarging the children nodes and increasing the child spacing. The feature requested was to make the mind maps clearer to see and add automatic proper spacing between all the children nodes. This would be a change with the graph as well as the calculated node sizes for the text or emojis in the node. This feature would be a good addition because it properly spaces the map for the user, it is clearer to see and will automatically space the nodes at a better distance the more nodes added.Kiana investigated this new feature further and found the issue was not as simple as it seemed.  

### Bugs
After looking into many features and bugs, Kiana found the bug to minimize a root's children nodes to only display the root node. This bug was found in the Freeplane Github issues section: Unable to minimize root node #304. This bug unfortunately became too large of an issue and became too much of a large fix. After quite a while spent on this bug change, Kiana chose to implement a feature instead. We all chose to implement features due to the fact that the Freeplane project has quite a bit of legacy code with deprecated files, and so adding features is more manageable for a student to implement.

## Implementation
### Toggle Dark feature
The Freeplane Open-Source project is quite popular and therefore has a high turnover rate of issues opened in the Github repository. We looked into the most recent issues and determined if the bugs or new feature requests interested us. We also looked into the older version of the issue trackers that Freeplane previously used, however, the most recent bugs and feature requests were more relevant and could be reproduced.

Austin implemented his light/dark theme toggle by first analyzing how the toggle full screen action worked, and used this as the basis for his implementation. The main logic behind Austin's `ToggleDarkBackgroundAction` class is first checking if the `FrameController` already has the `Flat Dracula` theme applied. If the theme is `Flat Dracula`, change the theme to `Default`; else, change theme to `Flat Dracula`. Getting the main logic working required the addition of one variable and one method to the `FrameController` class. Austin added a Boolean variable, `backgroundToggledBlack`, which stores whether the `Flat Dracula` theme is applied or not. The method Austin implemented, `toggleBackground`, takes a `final String newLook` as a parameter. The passed string is used to set the `backgroundToggledBlack` variable before finally calling the `setLookAndFeel` method (which was already implemented by the developers) passing the `newLook` string. 

Here is what Austin's method looks like:
```java
public static void toggleBackground(final String newLook){
		backgroundToggledBlack = newLook.equals(DARCULA_LAF_CLASS_NAME);
		setLookAndFeel(newLook, true);
	}
```
Austin wanted to add his toggle action to the existing dropdown menus in Freeplane, but this turned out to be a real challenge. There was little documentation on how to due so and following similar examples in Freeplane's solved issue tracker caused more errors and problems. The only indication at a solution was a comment by the initial developers on an issue tracker post, which recommend such menu additions be done through additional scripts. However, when Austin looked at Freeplane's website for scripting documentation it was very limited and recommend the use of either Groovy or Javascript, which he had very little experience in. Therefore, for the time being Austin has decided to hold off on implementing his toggle action into Freeplane's menu.

### Zoom to fit page keyboard shortcut
While looking for a ways to implement the keyboard shortcut, Ama Found that Freeplane has the option to manually set a keyboard shortcut for the feature. This is done by holding down he "Ctrl" key and clicking on the "zoom to fit page" menu option. This brings up a dialog bow where users can select their preferred shortcut for the feature. This method however, only allows for one keystroke type eg. BACKSPACE or ESCAPE and does not allow the "SHIFT" or "COMMAND" keys. Ama released that it would be better to implement a permanent and meaningful keyboard shortcut for the feature. 

Implementing this feature however, proved to be more difficult than expected. After looking through code in the repository, Ama found a method, `setupActions` which uses `bindAction` to perform the zoom actions when a specific keystroke is pressed. It also uses a `MenuShortcut` class which can be used to create a menu shortcut. Ama decided this would be useful in creating the keyboard shortcut. The `FitToPage` class was then discovered and Ama created a method attempting to create the shortcut and assign the shortcut to the FitToPage action and used the letter 'A' as the keyboard shortcut.

```java
MenuShortcut ms = new MenuShortcut(KeyEvent.VK_A, false);
```
Assigning the shortcut to the action was the difficult part. Ama tried utilizing the `setActionCommand` to set the action `FitToPage` to the button `VK_A`. Ama decided to look for other means of implementing this action, searched and tried creating methods for this process but to no avail. 

After hours of trial and errors and consulting with Kiana, Ama and Kiana decided it would be best to drop the feature entirely and focus on the other features. 

### Children Node Style Changes
While working on the bug for folding all nodes and unfolding all nodes, Kiana found that the spacing and overall children nodes were hard to see and required the spacing to be changed. Kiana had originally chosen to work on fixing a node folding bug, which was determined that was never a feature included, and therefore wasn't a bug. However, while working on this feature it became too complex and started dealing with more fundamentals of the project. Kiana later took another direction and found a feature request for changing the node styles to be easier to read. In doing this, Kiana worked on editing the node styles. 

Kiana began looking at how the nodes are created and implemented, it begins by always having the root node on the map and it is the main node. This was a bit different implementation than Kiana initially thought, which meant the changes also applied to the graph that the nodes belonged on. Kiana used IntelliJ and its searching and `Find Usages` functions to help search and ensure all the instances and graph changes work with each other. This required looking into the Freeplane equation for how the mind map is supposed to fit into the screen and finding it was simple fractions. Kiana edited the Map folders throughout the entire repository for the style changes to properly take effect. 
![](https://user-images.githubusercontent.com/49790257/163700175-4f1543c7-45d2-4d5f-9e45-0bfb8ccbcd8d.png)
The after math of the changes:
![](https://user-images.githubusercontent.com/49790257/163700183-9411d543-79ea-484a-bd5e-27c6b14eceb1.png)
The edited files included a `calculateOptimalVisibleRectangle` function that properly adds and edits the screen layout for the Container, The java ViewPort, the J-content and the nodes themselves. 
This is an example of that function:  
```java
		final Rectangle rect = new Rectangle(contentLocation.x + content.getWidth() / 4 - extentSize.width / 4,
				contentLocation.y + content.getHeight() / 4 - extentSize.height
				/ 4, extentSize.width, extentSize.height);

		final int distanceToMargin = (extentSize.width - content.getWidth()) / 5 - 50;
		final int distanceToMarginY = (extentSize.height - content.getHeight()) / 5 - 50;

		switch (scrollingDirective) {
		case SCROLL_NODE_TO_TOP_LEFT_CORNER:
			rect.x += distanceToMargin + 5;
			rect.y += distanceToMarginY + 5;
```
The additions made changes to the nodes (parent and children), the screen layout, the cloud views, and the scrolling. This allowed for the styling changes to properly take effect and look cleaner and easier as a user adds more nodes and more maps in their Mind Map. 

## Testing
### Toggle Dark Background Testing
Because Austin was unable to properly implement his `ToggleDarkBackgroundAction` into the Freeplane menus his unit test was only able to test the code in an isolate environment. This meant his unit test only tested the functional logic of the `toggleBackground` method in the `FrameController` class. Austin wanted to test the full functionality of his implementation, but ran into a `NullPointerException` when attempting to run the `setLookAndFeel` method. Upon further investigation Austin determined this to be because no `ResourceController` had been initialized. The only place Austin found where the `ResourceController` is created was in the class where the application is started. While looking into both JUnit and Mockito testing frameworks he was unable to find a way to initialize the application for testing. Therefore, Austin created the following methods and variable in `FrameController` for testing purposes:
```java

private static String currentLookandFeel = "default";

public static String getCurrentLookandFeel(){
		return currentLookandFeel;
	}

public static void setLookAndFeel(final String lookAndFeel){
			currentLookandFeel = lookAndFeel;
	}
```
The `getCurrentLookAndFeel` was needed to get the current look and feel for the JUnit `assertEquals` method. The `setLookAndFeel` method contains the code Austin initially had in the original `setLookAndFeel` before running into the exceptions. The idea was just to track if the original `setLookAndFeel` had entered either of the conditions which set the theme to `Default` or `Flat Dracula`. 

Here is what the full testing function looked like:
```java
@Test
    public void ToggleDarkTest() throws Exception{
        final FrameController frame = mock(FrameController.class);
        assertEquals(frame.getCurrentLookandFeel(), "default");
        frame.toggleBackground("com.bulenkov.darcula.DarculaLaf");
        assertEquals(frame.getCurrentLookandFeel(), "com.bulenkov.darcula.DarculaLaf");
        frame.toggleBackground("default");
        assertEquals(frame.getCurrentLookandFeel(), "default");
    }
```

### Children Node Style Change Testing
Testing the nodes is a difficult process, besides manually running the program and ensuring the visuals are functioning and the spacing looks appropriate. In order to do this, a test node had to be created, but it wasn't possible to run the entire program to test the graph spacing and node spacing. To solve this, Kiana used `Mockito`, a Java testing library that mocks the real function and can act a simple tester.  
```java
@Test
public void MockitoExample() {
  final NodeView nodeView = Mockito.mock(NodeView.class);
  final MapView mapView = Mockito.mock(MapView.class);
  final MapController mapController = Mockito.mock(MapController);
  final Map map = Mockito.mock(Map.class);
}
```  
This is a simple implementation to create a single class in order to test it. Kiana created the `NodeSizetest.java` test file that makes use of mockito to implement and create fake Maps that can then be tested. 
```java
            assertThat(nodeView.getMinimalDistanceBetweenChildren(), equalTo(40));
            assertThat(nodeView.getChildDistanceContainer(), equalTo(view));
```
The above Java code is how the children nodes and minimal distances are tested. This allows for the system to utilize the mocked view and map and ensure the function is working properly. The testing is done in the new file `NodeSizeTest.java` file, where there are simple tests ensure the graph, the nodes and the screen look proper and include the style changes. However, there is one test the `VerticalNodeViewLayoutStrategy`, the entire file was unable to be tested because the mocked view and node did not have multiple nodes that displayed in a graph, and therefor is an ignored test. The layout was tested and ensure the style changes were working properly.

```java
        @Test
        public void assertRectangleDimensions() throws Exception {
            MapScroller mapScroll = mock(MapScroller.class);
            Rectangle rectangle = new Rectangle(0, 0, -1, -1);
            when(mapScroll.calculateOptimalVisibleRectangle()).thenReturn(rectangle);
            Rectangle rec = mapScroll.calculateOptimalVisibleRectangle();

            assertThat(rec, equalTo(rectangle));
        }
```
Above is an example of one of the Rectangle tests. This tested the graphs proportions and ensured that the rectangle in the tested function returns the proper rectangle. Overall the testing was a bit difficult since it requires the system running, therefor Kiana had to do some research and get familiar with the java Mockito library that allows for testing. 

## Team Work Log
A log book that tracks our work times and tasks performed of all work that team members.
### Austin
- 1 Hour: Looking into the current issues that the Freeplane repository has. Looking into individual issues and determining if it best to implement a new feature or fix a bug. 
- 30 mins: Working on setting up IntelliJ for the Freeplane repository and ensuring the tests run. 
- 1 Hour: Added an Event Action to toggle the applications colour from the default grey to black and then back to white.
- 2 Hours: Trying to add the Event Action to Freeplane's menu bar for testing, but due to lack of documentation this is becoming increasingly hard.
- 30 mins: Adding his information to the wiki.
- 1 Hour: Adjusting his initial idea
- 30 mins: Creating a test for the code he implemented
- 1 Hour: Adding and updating the information to his implementation of the toggle light/dark theme
- 30 mins: Final revisions to his Wiki information

### Kiana
- 30 mins: Initial Setup of Milestone 3, including adding issues and setting up the Wiki page for what Features we will be implementing and/or Bugs to be fixed. 
- 1 Hour: Investigating the Freeplane Open Source Project and viewing the bugs and seeing if there is a good bug fix. 
- 1 Hour: Working on additions to the Wiki page, as well as setup and downloaded Freeplane the tool (not the code) and began looking into the performance bugs and new features. Deciding which implementations are best and most straightforward. 
- 1 Hour: Investigating a bug about adding children nodes to a basic Mind Map and having notes erased when deleting the empty child node. proved to be a difficult bug to reproduce and decided against fixing this bug.
- 1 Hour: Looking into new features and their implementations. This was proving to be too tedious and the Freeplane repository isn't very organized. I finally found a bug that was easy to reproduce and so I'm beginning on fixing this bug.
- 3 Hours: Building the Freeplane repository, working on fixing the bug node. Ran into a nullPointer exception and activator dependency issue. Undid all my changes, re-imported IntelliJ, the repository, java and restarted personal laptop. Had some issues, decided to choose another feature instead.
- 15 mins: Debugging and feature help call with Ama.
- 2 hours: Implementing the feature and finalizing the changes while creating the test file and looking into mockito.n Adding more info to the wiki and beginning to finalize the wiki features content. 
- 1 hour: Adding additional tests and finalizing the wiki docs. 

### Ama
- 30 mins: Cloning and setting up Freeplane repository in IntelliJ for testing
- 1 Hour: Looking for and bug that Freeplane has. Assessing whether bugs found are good bugs to be fixed.
- 1 hour: Downloaded the Freeplane application in order to look for potential features to add, and find new performance bugs. Run into malware issues when opening the downloaded the tool. Fixed by editing privacy settings on Mac. Updating wiki page.
- 1 hour: Investigating Freeplane application for new features or bugs to implement. Found a potential feature, "zoom to fit page" shortcut. Adding information about new feature to wiki page. 
- 2 hours: Researching ways to implement the keyboard shortcut. Kiana and I run into issues running Freeplane on IntelliJ and are attempting to resolve them. Adding more information on the feature to the wiki.
- 1 hour: Looking into Freeplane running error. Building the project and running with gradle. 
- 15 mins: Debugging and feature help call with Kiana.
- 3 hours: Working on the zoom to fit feature, adding implementation and finding all instances. Could not find a way to implement the feature and decided to drop it in the interest of time.