_**Setting Up Matlab Path**_

In order to properly use the CATSMatlabTools in Matlab, you will need to set up your path to find it on your local computer. To do this, open Matlab and click on the "Set Path" button in the Environment grouping within the Home tab (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%20Ex%202%20-%20Working%20with%20Matlab/Set%20Path%20Button.JPG)

In the pop-up menu, you will see a list of all of the file paths that Matlab will search through on your computer while running scripts (see figure below). 

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%20Ex%202%20-%20Working%20with%20Matlab/Setting%20Path%201.JPG)

Click the "Add with Subfolders" button and navigate to your "CATS-Methods-Materials" folder (or whatever you have called your CATS toolkit folder) and select it. This should now populate the "MATLAB search path:" box with all of the folders and subfolders within your selected CATS toolkit folder (See figure below). Quickly scroll through and ensure that this is the case. If so, you are ready to "Save" your new paths.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%20Ex%202%20-%20Working%20with%20Matlab/Setting%20Path%202.JPG)

_Note:_ If you are getting an error - either at this stage or in any of the other processing scripts - that mentions an "**Undefined function or variable...**", this suggests that you have not set up your Matlab environment/path correctly. Make sure that you have added _all_ of your CATS toolkit files and folders to the path by using the "Add with Subfolders" option at the highest level of your toolkit folder structure. To set up your folder structure automatically when you start Matlab, you could create or edit a "startup.m" file that is in the default Matlab directory on your local computer. This file should contain a line pointing to the CATS toolkit folder, e.g.: “addpath(genpath(‘C:\Users\Dave\Documents\GitHub\CATS-Methods-Materials\CATSMatlabTools’));”.

_**A Few Matlab Tips**_

This will not be an exhaustive set of instructions for matlab use, but rather a few tips to get you started if you have never used the program. If you would like a more in-depth tutorial, please see the [Onramp](https://www.mathworks.com/learn/tutorials/matlab-onramp.html) tutorial on the MathWorks website.

When you open Matlab for the first time, there will be a series of moveable windows set up around the screen. Here we give brief descriptions of each window, as well as a examples of each window below.

1) To the left of the screen you will see the "Current Folder" window, which displays the current file directory that you are working from. To check that you have set-up your path correctly, make sure that the folder (and all subfolders) pertaining to your CATS toolkit are blackened, rather than grayed out. 

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%20Ex%202%20-%20Working%20with%20Matlab/Current%20Folder%20Window.JPG)

2) In the center of the screen is the main script window displaying the currently script (multiple scripts can be open at the same time, with tabs near the top of the window). The yellowed area is the current cell that will be run if you decide to use the "Run Section" function (described below). If there is an asterisk next to the script name (in the tab near the top of the window), you have unsaved changes to the script that should be saved before running. If you try to run a script in an unsaved state, the script may try to run the previously saved version instead and give you errors or inaccurate/confusing results. The red circle is a breakpoint (described below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%20Ex%202%20-%20Working%20with%20Matlab/Main%20Script%20Window.JPG)

3) The "Command Window" at the bottom of the screen is the place where you can give Matlab specific commands, such as "run importCATSdata;", which will run the "importCATSdata" script from start to finish. This window is also the place where any relevant results or specific display commands from the script will be output for you to view.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%20Ex%202%20-%20Working%20with%20Matlab/Command%20Window.JPG)

4) The "Workspace" window to the right of the screen displays any variables that have been created from the scripts that have been run.

1[](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%20Ex%202%20-%20Working%20with%20Matlab/Workspace%20Window.JPG)

5) The GUI along the top of the screen has an array of buttons for different purposes including: setting your file path (described above), opening/saving files (Under the Home or Editor tabs), running a script or cell (in the Run grouping of the Editor tab). In order to make the Editor, Publish, and View tabs appear, you may have to click somwhere on the text portion of the main script window. For the purposes of these data processing steps (especially within the "MainCATSprhTool" script) we recommend that you use the "Run Section" button to run the steps cell-by-cell, as opposed to the "Run" button which will try to run the entire script all at once. If you are encountering errors and would like to step through the code or stop at specific lines, you can use "Breakpoints" function list under the Editor tab or simply click on the small horizontal line next to a line of code to set up a breakpoint. This will cause the code to stop once it reaches that line, leaving everything (all variables created and altered up to that point) intact and allowing you to troubleshoot.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%20Ex%202%20-%20Working%20with%20Matlab/Matlab%20Gui.JPG)