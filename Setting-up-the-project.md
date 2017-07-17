/*
**OUTDATED**
*/

This is an Eclipse plug-in.
The following manual describes how to set up and run the project under Eclipse IDE. 

1. Clone repo
2. Switch to a new workspace
3. Import RegressionFinder as an existing project: <br>
Package Explorer -> (right-click anywhere) -> Import... -> Existing Projects into Workspace -> (choose root directory containing RegressionFinder) -> Finish
4. Wait for the build completion.
5. In the Package Explorer, find Eclipse launch configuration file (Eclipse Application.launch). <br>
Right-click on it -> Run As -> Eclipse Application.
6. A new instance of Eclipse will launch. This instance starts with a workspace provided in folder examples-workspace. File *StagingArea/src/simple/Example.java* will be opened in editor.
7. Press Ctrl + 6 to run the plug-in. Wait for the completion.
8. In the end you will see a opened file *Regression/src/simple/Example.java* with the highlighted first failure-inducing change. In the Console view of a main Eclipse window (from which you launched the application), you will see a full list of failure-inducing changes:
    `[Insert: int factor = 12;, Update: (param * 10);]`