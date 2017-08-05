This is a standalone Java application.
The following manual describes how to set up and run the project under Eclipse IDE.

Prerequisite: installed [Maven](https://maven.apache.org/) + environment variable `MAVEN_HOME` pointing to the location of installation.

1. Clone repo
2. Switch to a new workspace
3. Import RegressionFinder as an existing Maven project: <br>
Package Explorer -> (right-click anywhere) -> Import... -> Existing Maven Projects -> (choose root directory containing RegressionFinder) -> Finish
4. Wait for the build completion.
5. In the Package Explorer, find launch configuration file (ApplicationRunner.launch). <br>
Right-click on it -> Run As -> Application Runner.
6. An application will be launched. This instance starts with input parameters pointing to provided example in folder `examples-filesystem`:

`-r ${project_loc}\examples-filesystem\reference -f ${project_loc}\examples-filesystem\faulty -cn package1.ExampleTest -mn tenMultipliedByTenIsOneHundred`

7. Wait for the completion (~1 minute).
8. In the end you will see an opened browser tab with the page containing results of fault localization. Failure inducing changes are highlighted in the right-most column.


Application does not have any Eclipse-specific dependencies, it can be run under any IDE of your choice (as well as from command line).