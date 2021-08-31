If we have just one file to modify, DprojFilter  is not the appropriate tool. Even if you have a batch of files to modify, if these modification are to be done just once, DprojFilter  is not the appropriate tool. In these cases, using Notepad++ or SublimeText! would be more appropriate. They allow to edit more than one file at the time and duplicate the same edition in many files, it will be fine.

No. The pertinence of using DprojFilter is when we have a repetitive tasks, with slight modification, that you need to do from time to time. It's useful when you can script it, do it once in a while and would be hard to remember each time the steps to do.

Here is an typical usage of DprojFilter.

Let us suppose we have a dozen of Delphi simple applications that are parts of a suite. In the Project Options > Application > Version Info we have setup the Product Version field to be the same in in all and each project file to the same value since these applications are part of the same suite to be deployed. When we will need to pass from a version to another, we would need to open individually each and every of these project one by one to go to edit that info to update it. These action will need to be repeated possibly next month when a new version is released and so on. 

This information of Product Version are stored in our .dproj project in a line like the following one where we see the Product Version field:


It will be the case in all our project of the same suite. Let us suppose we are at version 10.46 and we want to move the version number to 10.47, we may script in a batch file the following using DprojFilter:
![Sample of a command](sample1.png)

So we see we have invoke the application DprojFilter.exe providing options, the ones beginning with double hyphens, and with the parameter.
The parameter at the end represent the file we want to modify which are all the .dproj's file present in the working directory. The options in this example work in pair. We have specified with --RegExReplaceFrom the text we are searching for and --RegExReplaceTo represent the test to be used to replace the previous one.



