# **Welcome to the Alpha-Apps wiki!** 
The home to our Habit Tracker app (name pending), in development for CMPUT 301's team project. 

## Team Members (CCID) [GitHub Username]
- Eric (ebrisson) [ericrbrisson]
- Mathew (lisowski) [Mathew-Lisowski]
- Jesse (jgrywach) [jegrywacheski]
- Moe (numasawa) [moenuma]
- Leah (lren) [grapse]
- Arthur (aiuwalak) [arthuruwalaka]

## Project Milestones
### Project Part 1
-team.txt file is linked [here](https://github.com/CMPUT301F21T03/Alpha-Apps/blob/main/doc/team.txt), with each team member's CCID and GitHub username, also stated above.

### Project Part 2
- The Backlog deliverable has been split into two sections:
     - User Stories, along with their risk level and story points, can be found under the Projects panel, under User Stories [here](https://github.com/CMPUT301F21T03/Alpha-Apps/projects/2). It is currently sorted by Haven't Started, In Progress, and Completed categories.
     - Our team backlog, with actionable development tasks, currently sorted per Java class, can be found under the Projects panel, under Backlog [here](https://github.com/CMPUT301F21T03/Alpha-Apps/projects/1). Each card contains references to relevant user stories pertinent to that functionality. This project board's cards may eventually be converted into GitHub Issues for more organized tracking, and it makes more sense to have the items on this project board converted into Issues rather than the User Stories themselves.
- CRC cards can be found [here](https://github.com/CMPUT301F21T03/Alpha-Apps/blob/main/CRC%20cards%20part3.pdf).
- Application UI Mockups and Storyboard Sequences can be found on the Wiki, [here](https://github.com/CMPUT301F21T03/Alpha-Apps/wiki/User-Interface-Mockups-and-Storyboard-Sequences).

### Project Part 3
_Changes made based on Project Part 2 feedback:_
* Product backlog: a few user story cards had story points that didn't correspond to the risk level. The User Stories were updated to meet the new requirements as discussed in class, as well as the following changes to risk level:
     * 1.5.1 risk level low -> medium
     * 2.6.1 risk level low -> medium
     * 3.1.1 risk level medium -> low
     * 5.2.1 risk level low -> medium
* All cards on the User Stories Project page have been converted into GitHub Issues, for easy tracking of progress, along side commentary throughout the solution.
* [CRC Cards](https://github.com/CMPUT301F21T03/Alpha-Apps/blob/main/CRC%20cards%20part3.pdf): Interaction with HabitEvents was noted, and new cards to reflect changed internal design have been made.

_And as for the deliverables for Project Part 3:_
1. Addressing Feedback
Please see changes made above this section pertinent to what was asked from TA feedback.

2. Code Base of Prototype
Our Android Studio project code base is in the root of our repository. As per our User Stories project board, our goals for the halfway point have essentially been met, with roughly half of the user stories completed, with others having partial work done towards them. All functionality as required is there for a "done" user story -- but overall look and feel of application will be tailored as we go long to further match our storyboards.

3. Code Documentation
All code files are commented where necessary, each with a header containing a description of the file, but additionally a changelog to see which team member made what change and when to a particular file. Javadoc interface documentation has been provided for our model classes and their public methods as required. 

4. Test Cases
     * Intent testing: comprehensive Intent testing has been created using Robotium upon all of our control classes to test a wide array of edge cases in development, and has proven very useful when making big changes to the project being able to rerun all of the Intent testing making sure nothing has broken in the process. Each control class has an accompanying Intent test class. For example, our LogIn class now has an accompanying LogInTest class, which tests many aspects of logging in: entering a correct username and a correct password, entering a correct username and incorrect password, entering an incorrect username with any password, leaving the username field empty but something in the password field, vice versa, as well as leaving both fields empty, and attempting a log in. 
     * Unit testing: we have fleshed out our model classes as much as necessary to allow for unit testing. Due to Firestore limitations, we are not able to test the functionality of Firestore through unit testing, despite the methods for our Firestore database interaction belonging to a model class. Therefore, we have intrinsically tied the fields and the views of our app to work with Firestore, so that it can be tested through Intent testing. For example, if a user adds a new habit, it should populate in the All Habits frame -- and the ListView on the All Habits frame will _only_ populate from the Firestore database -- meaning if a habit was successfully added, it will appear in the All Habits ListView.
