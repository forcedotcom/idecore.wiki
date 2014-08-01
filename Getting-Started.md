### Learn about Git

If you are new to Git and GitHub, you might consider completing
this [interactive tutorial](http://try.github.io/levels/1/challenges/1)
or this [guide](https://help.github.com/categories/54/articles) from
GitHub.

### Learn about Eclipse Development

If you are new to Eclipse RCP and RAP development, you might consider
purchasing a copy of [Eclipse Plug-ins 3rd
Edition](http://www.qualityeclipse.com/).

### Set up Eclipse for Development

We are using Eclipse Juno 4.2 as our target platform. As long as we are
not using any special features, we should be able to easily support all
Eclipse 4.x versions. We are no longer able to support the older
Eclipse 3.x versions. Eventually, the goal is to migrate
completely to the E4 Platform.

You should download the Eclipse IDE for RCP and RAP Developers from
http://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/junosr2.

You can _also_ use the Eclipse IDE for RCP and RAP Developers from
https://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/keplerr.

Regardless of which version of Eclipse you use, ensure that you are
building with Java 7 (we do not yet support Java 8, and we are
deprecating support for Java 6).

### Import Projects

1. Clone this repository.
1. Create a new workspace for working with the Force.com IDE. This
   ensures that you can set up a new Target Platform for the plug-ins
and not interfere with your other projects.
1. In Eclipse, choose **File** > **Import** > **General** > **Existing Projects into Workspace**. Import the projects from your cloned Git repository.

Select all of the projects from this ide.core repository. These are the
plug-ins that power the Force.com IDE. If you are an internal committer,
you should have access to other repositories such as ide.test,
ide.build, etc.

### Install Dependencies

This step ensures that you are only referencing plug-ins and features
that are available in Eclipse 4.2 (and not something that's only available in a
later version of Eclipse). For more information see [PDE/Target
Definition](http://wiki.eclipse.org/PDE/Target_Definitions).

1. Open the file ForceIDE_Eclipse42.target in Eclipse.
1. Wait patiently for the list of plug-ins and features to refresh. You
   need to let this step complete before you proceed. You can
monitor the progress in the bottom right corner of your screen.
1. Once list has finished refreshing, click the **Set as Target Platform** link in the upper
   right corner of the editor (see screenshot below). This will import
the necessary prerequisite plug-ins for you. This takes about 5 minutes.
1. At this point, the workspace will build successfully, albeit with
   many warnings. You might notice that we are importing some
plug-ins (such as SWTBot) that are not directly referenced from ide.core.
That's correct. These are the plug-ins that are required for the tests
in the other projects.

![Set as target platform](images/targetplatform.png)

### Launch the Force.com IDE

1. In Eclipse, choose **Run** > **Debug Configurations...**
1. You should see the ForceComIDE launch configuration (see screenshot
   below).
1. Launch the IDE in debug more.

![Launch Force.com IDE](images/launchide.png)

### Additional Resources

Peter Knolle's "[Extending the Force.com IDE](http://peterknolle.com/extending-the-force-com-ide/)" provides a detailed explanation of, "how to get the code, bring it into Eclipse, make changes, run the plug-in, inspect the plug-in, export it, and install it."