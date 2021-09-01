The following example shows a situation where we are running DprojFilter multiple time to accomplish successive text substitutions.  
There are two images to see better the lines in this batch script file.

![Image showing before GroupOptions, left](C:\tmp\Tes\DprojFilter.wiki\priorgroupoptions1.png)  
![Image showing before GroupOptions, right](C:\tmp\Tes\DprojFilter.wiki\priorgroupoptions2.png)  

This will actually work and that's fine.  
But it also means the application will be launched many times.  
Also, many times a file will be opened and then saved.  
If we do that just for a dozen of file it might be acceptable but if we do the process on hundreds of files, it will take significantly a larger amoung of time...

For these situation, we may use the option --GroupOptions