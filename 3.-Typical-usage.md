If we have just one file to modify, DprojFilter  is not the appropriate tool. Even if you have a batch of files to modify, if these modification are to be done just once, DprojFilter  is not the appropriate tool. We use Notepad++ or SublimeText! for this.

No. The pertinence of using DprojFilter is when we have a repetitive tasks we need to do from time to time that we could script.

Let suppose we have a dozen of Delphi applications parts of a suite. The field Product Version in integrated in Version Info of each application is maintained identical for the suite. When we have an update, we do not want to open each project, open the requester, change the Product Version, save it, go to the next, etc.

This information of Product Version are stored in our .dproj project:
![Image showing ProductVersion inside a .dproj file](showingproductversion.png)

Certainly we could use Notepad++ to open all our .dproj to do a Search-and-Replace to change that through all the files. But we will need to remember what to change each time. Also, we might want to change other fields. Being able to script this task for next time is useful.

For the example here, let us suppose we are at version 10.47 and we want to move the version number to 10.48, we may script in a batch file the following using DprojFilter:
![Image showing an example of command with parameters](samplecommand.png)

We have
* --RegExReplaceFrom the text we are searching for
* --RegExReplaceTo represent the test to be used to replace the previous one
* files to apply the modification

The output of this command will be the following.
![Image showing a sample of output](sampleoutput.png)




