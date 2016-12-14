To install the beta version of the Force.com IDE, follow these instructions: [Downloading the Beta Version of the Force.com IDE](https://github.com/forcedotcom/idecore/wiki/Downloading-the-Beta-Version-of-the-Force.com-IDE).

Changes in this beta version of Force.com IDE v38.0 include the following.

## Create and Edit Apex Test Suites

You can now create and edit suites of Apex tests in the Force.com IDE.

To create a test suite, select **File** > **New** > **Apex Test Suite**, or right-click your project in the Package Explorer and then select **New** > **Apex Test Suite**.

To edit a test suite, edit its XML file: `/src/testSuites/`_YourTestSuite_`.testSuite`. Apex test suites are represented in Metadata API as `ApexTestSuite` components.

## Refresh Standard Objects Metadata from the Server

We’ve resolved the bug that you pointed out in [GitHub Issue #203](https://github.com/forcedotcom/idecore/issues/203). You can once again refresh your standard objects from the Salesforce server.