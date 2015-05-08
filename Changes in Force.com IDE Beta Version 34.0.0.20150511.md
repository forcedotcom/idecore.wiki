The 34.0.0.20150511 beta version of the Force.com IDE includes these new features.

* [Select a specific test class or test method in the test run to be executed in the background](## Select a specific test class or test method in the test run to be executed in the background)
* [Invoke auto-completion of system namespaces, types, and members](## Invoke auto-completion of system namespaces, types, and members)

## Select a specific test class or test method in the test run to be executed in the background

We’ve made changes to the way you enqueue and view the results of Apex tests. You can now select a specific test class or test method in the test run to be executed in the background. This prevents the user interface from being blocked due to a long test run.

Previously, you could right click a source and select **Force.com** > **Run Tests**. This option is no longer available.

![Old test run UI](https://org62--c.na1.content.force.com/sfc/servlet.shepherd/version/renditionDownload?rendition=THUMB720BY480&versionId=06830000005Of8G&operationContext=CHATTER&contentId=05T3000000FTO0D)

The entry point has been changed to Run Configurations. To access this entry point, expand Run (![Eclipse Run icon](https://org62--c.na1.content.force.com/sfc/servlet.shepherd/version/renditionDownload?rendition=THUMB720BY480&versionId=06830000005OYjy&operationContext=CHATTER&contentId=05T3000000FSzcq)) and select **Run Configurations**.

![Expand Run, then select Run Configurations](https://org62--c.na1.content.force.com/sfc/servlet.shepherd/version/renditionDownload?rendition=THUMB720BY480&versionId=06830000005Of9E&operationContext=CHATTER&contentId=05T3000000FTO3R)

After navigating to Run Configurations, click Apex Test and then click New launch configuration (![New launch configuration icon](https://org62--c.na1.content.force.com/sfc/servlet.shepherd/version/renditionDownload?rendition=THUMB720BY480&versionId=06830000005OYkN&operationContext=CHATTER&contentId=05T3000000FSzew)).

![Setting up a new launch configuration](https://org62--c.na1.content.force.com/sfc/servlet.shepherd/version/renditionDownload?rendition=THUMB720BY480&versionId=06830000005Of9T&operationContext=CHATTER&contentId=05T3000000FTO3g)

In this new launch configuration:
1. Set the name of the configuration.
1. Select a Force.com project.
1. Leave the test class as **all classes** or select a specific test class in the previously selected Force.com project.
1. Leave the test method as **all methods** or select a specific test method in the previously selected test class.

![Choose one test method](https://org62--c.na1.content.force.com/sfc/servlet.shepherd/version/renditionDownload?rendition=THUMB720BY480&versionId=06830000005Of9i&operationContext=CHATTER&contentId=05T3000000FTO40)

These configurations allow one of these test run scenarios:
* Run all Apex test methods in all Apex test classes in a Force.com project.
* Run all Apex test methods in one Apex test class in a Force.com project.
* Run one Apex test method in one Apex test class in a Force.com project.

To save the launch configuration, click **Apply**. If you want to revert your launch configuration to the last saved state, click **Revert**. To execute the test run, click **Run**.

You can abort the test run by clicking the **Cancel Operation** button in the Progress view.

![Cancel Operation](https://org62--c.na1.content.force.com/sfc/servlet.shepherd/version/renditionDownload?rendition=THUMB720BY480&versionId=06830000005Of9s&operationContext=CHATTER&contentId=05T3000000FTO4P)

You can view the status of the test run at the bottom of the Apex Test Runner view. Hover your mouse over the status bar to view the numbers of finished and total tests.

![Test run progress bar](https://org62--c.na1.content.force.com/sfc/servlet.shepherd/version/renditionDownload?rendition=THUMB720BY480&versionId=06830000005OfAC&operationContext=CHATTER&contentId=05T3000000FTO5I)

When the test run has finished, you can view the test results in the Apex Test Runner view. This view is available in both the Force.com and Debug perspectives. On the left hand side of the Apex Test Runner view, you can clear the test results, analyze the test results tree, or set the logging category and level of a test run. The first level of the test results tree is the test classes. Within each test class are the test methods. Green indicates that all test methods passed. Red indicates that the test method, or at least one test method in that test class, failed. Yellow indicates that the test method, or at least one test method in that test class, was skipped or had a compilation failure. Test outcome is based on ApexTestResult object of Tooling API (see the _[Force.com Tooling API Developer's Guide](https://developer.salesforce.com/docs/atlas.en-us.api_tooling.meta/api_tooling)_). Selecting a test class or test method in the tree will open the source code of that Apex test and show the Stack Trace, System Debug Log, or User Debug Log.

![Select a test](https://org62--c.na1.content.force.com/sfc/servlet.shepherd/version/renditionDownload?rendition=THUMB720BY480&versionId=06830000005OfAH&operationContext=CHATTER&contentId=05T3000000FTO5c)

On the right hand side of Apex Test Runner view, you can select one of three tabs: Stack Trace, System Debug Log, or User Debug Log. If a test method had an issue during execution and a stack trace was produced, it will be shown in the Stack Trace tab. If Apex Log was enabled for that test run, the log will be shown in the System Debug Log tab. Additionally, if there were System.debug statements in the log, they will be shown in the User Debug Log tab. There must be a test method selected in the test results tree for any of those three tabs to display values.

![System Debug Log](https://org62--c.na1.content.force.com/sfc/servlet.shepherd/version/renditionDownload?rendition=THUMB720BY480&versionId=06830000005OfAW&operationContext=CHATTER&contentId=05T3000000FTO66)

To re-run the tests with the same configuration, expand Run and select the shortcut to the last configuration that was launched. To modify the configuration, go back to Run Configurations window.

### Not-So-Frequently Asked Questions

_Q. Why don’t I see my test class when I clicked search for test classes?_  
A. Make sure the class is annotated with @IsTest or ‘testmethod’. The dialog will not show test classes that do not have static methods with one of these two annotations.

_Q. What if I add/edit/delete a test class/method?_  
A. After you add, edit, or delete, a test class or method, update the Run Configurations. Otherwise, the change may not be reflected appropriately in the test results. If you would like this to magically happen, and it would increase your productivity by exactly 133.7%, [submit an Issue on GitHub](https://github.com/forcedotcom/idecore/issues).

_Q. Why do the System Debug Log and User Debug Log seem inconsistent? Sometimes, I see logs for another test class._  
A. The mechanism under the hood is simply setting a trace flag before the test run and deleting the trace flag after the test run finishes. This enables Apex Log with the categories and levels you specified. We retrieve the ApexLog object after receiving the ApexTestResult object. If there are any inconsistencies with logging, the problem is most likely with trace flags. We have a trace flag improvement project in progress.

_Q. What if I want to select some test classes in a project? Or some test methods in a test class? Or test methods in different test classes?_  
A. Our Force.com Eclipse plug-in is open source. You are welcome to contribute.

_Q. Where is my code coverage info?_  
A. A teleportation mishap occurred in our laboratory and our highly trained monkeys are working hard to locate the other end of the portal. Meanwhile, [submit an Issue on GitHub](https://github.com/forcedotcom/idecore/issues) to let us know where and how in the Apex Test Runner view you would like to see the code coverage info.

_Q. Why doesn’t right click do anything different to the test results tree?_  
A. Left click paid more money to achieve benevolent dictatorship.

_Q. Why isn’t there anything in the Not-So-Frequently Asked Questions about cats? I insist on a cat tax!_  
A. If you find our NSFAQ inadequate, we invite you to watch [this video](https://youtu.be/dQw4w9WgXcQ).

---------------------------------------------------------------------------------------------------------

## Invoke auto-completion of system namespaces, types, and members