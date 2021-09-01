The following example shows a situation where we are running DprojFilter multiple time to accomplish successive text substitutions.  
There are two images to see better the lines in this batch script file.

![Image showing before GroupOptions, left](priorgroupoptions1.png)  
![Image showing before GroupOptions, right](priorgroupoptions2.png)  

This will actually work and that's fine.  
But it also means the application will be launched SIX times.  
If we do that just for a dozen of files, it might be acceptable.  
But if we do the process on hundreds of files, it will take significantly a larger amount of time...

For these situation, we may use the option `--GroupOptions`.
What we do in fact is to put the action in one text file.  
We just put the actions with no executable line and no parameter, just one action per line.
Our file will looks like the following: