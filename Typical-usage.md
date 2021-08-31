If we have just one file to modify, DprojFilter  is not the appropriate tool. Even if you have a batch of files to modify, if these modification are to be done just once, DprojFilter  is not the appropriate tool. We use Notepad++ or SublimeText! for this.

No. The pertinence of using DprojFilter is when we have a repetitive tasks we need to do from time to time that we could script.

Let suppose we have a dozen of Delphi applications parts of a suite. The field Product Version in integrated in Version Info of each application is maintained identical for the suite. When we have an update, we do not want to open each project, open the requester, change the Product Version, save it, go to the next, etc.

This information of Product Version are stored in our .dproj project:


It will be the case in all our project of the same suite. Let us suppose we are at version 10.46 and we want to move the version number to 10.47, we may script in a batch file the following using DprojFilter:
![Sample of a command](sample1.png)

We have
* --RegExReplaceFrom the text we are searching for
* --RegExReplaceTo represent the test to be used to replace the previous one
* files to apply the modification

d



