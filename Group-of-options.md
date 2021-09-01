The following example shows a situation where we are running DprojFilter multiple time to accomplish successive text substitutions.  
There are two images to see better the lines in this batch script file.

![Image showing before GroupOptions, left](priorgroupoptions1.png)  
![Image showing before GroupOptions, right](priorgroupoptions2.png)  

This will actually work and that's fine.  
But it also means the application will be launched SIX times.
If we have 100 files, it means we will open and save 600 files.  
If we do that just for a dozen of files, it might be acceptable.  
But if we do the process on hundreds of files, it will take significantly a larger amount of time...

For these situation, we may use the option `--GroupOptions`.  
What we do in fact is to put the action in one text file.  
We just put the actions with no executable line and no parameter, just one action per line.  
Our file will looks like the following:  
![Image showing GroupOption files](groupoptionsinafile.png)  

Then, when we invoke DprojFilter, we will place the filename as the value of the --GroupOptions  
![Image showing command line with GroupOptions](groupoptionscommandline.png)  

We may add comments in our files of options by preceeding the text line with `//`.  
Also, all the empty lines are ignored and won't cause error like this:  
![Image showing ignored lines in GroupOptions](groupoptionswithlinesignored.png)  

We may also include --GroupOptions inside a file passed to --GroupOptions.  
This will look like this:  
![Image showing GroupOptions inside GroupOptions](groupoptionsinsidegroupoptions.png)  

Finally, if and error is detected deep in a series of nested --GroupOptions, DprojFilter will try to show us all the steps it went through prior to come to the error.  
Here is an example of this:  
![Image showing error with GroupOptions](groupoptionsnestederror.png)  

