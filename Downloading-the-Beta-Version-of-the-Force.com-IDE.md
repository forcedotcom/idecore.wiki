We are making a beta version of the Force.com IDE available so that you can try out the latest features. If you are interested in using the beta (unstable) version, please follow these steps. Please note that installing the beta version will override your current installation of the Force.com IDE; you cannot have two versions installed at the same time.

1. In Eclipse, click **Help** > **Install New Software...**
1. Add this new update site: https://developer.salesforce.com/media/force-ide/beta
1. Be sure that “Group items by category” is not selected.
1. Select the checkbox next to “Force.com IDE”.
1. Select the checkbox next to "Force.com IDE Debugger".
1. Click **Next >** and [proceed with the installation](https://developer.salesforce.com/page/Force.com_IDE_Installation).

_Notes_

As reported in [#88](https://github.com/forcedotcom/idecore/issues/88), you might see some exceptions in the form of
`org.eclipse.equinox.p2.core.ProvisionException: Artifact not found: http://media.developerforce.com/force-ide/beta/features/com.salesforce.ide.feature_30.0.0.201404021749.jar`

This can be safely ignored.

This means that the beta site does not contain the jars for version 29, 30, etc. Basically the beta site only contains the installation jars for the latest version of the IDE.
