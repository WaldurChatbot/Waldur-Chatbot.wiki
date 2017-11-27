**Project we reviewed: Bring the Farmers to the Space Age!**  
**Contact for the project: toomasveromann@gmail.com**  

## Code review
Application is written in python, no need to build the project. :)  
### HTML - Markup seems to be in order
* Anti patterns: Javascript is not written into separate file. Style is set correctly from CSS file, this is good.

### JavaScript - Some additional spaces would be nice
* Bugs: Code has unexpected type coercion, might result in a bug.  
* Style issues: Two lines do not have a semicolon in the end of the statement, but others have it as a statement terminator.  
* Anti patterns: You should create a method that takes the values as parameters instead of writing the same thing down twice.  
* Inefficient code: button.value = "Show field" is unnecessary if you are not planning to change the value to something new. Which does not seem to be reasonable in our opinion.  

### CSS - Good that you have defined values for different browsers
* Inefficient code: We do not know much about CSS, but seems that some of the things could be simplified.

### Python - There’s not much code
* Bugs: Doesn’t seem to contain any visible bugs. 
* Design issues: Configuration like username and password is defined inside the code.
* Anti patterns: Too many separate files containing just a few lines of code, which most could be in the same file - you could make all it inside one class as it seems like you are using this code just for downloading pictures and will have to implement totally different kind of functionalities later.

### Overall
* Code style: we really recommend using blank lines between elements correctly, it helps you read and write the code. In python you could follow PEP8 code analysing, assuming that you are using some kind of IDE that supports it.

* .idea folder could be removed from repository, also there should be configuration files that do not contain passwords, usernames, ... , and other data that has to be defined depending on system and user. (You could add these files to .gitignore and provide examples/tutorials for configuration)

## Installation test

### Intro
We went through all the steps provided to get things working, got a nice 397KB picture for downloading about 800MB of data. Seems like a lot of work, but we guess you will get all other pictures from that data, right? In the end, everything worked like it should have, although, we encountered some issues. 
### Issues
1. It was mentioned to download all toolboxes, but turns out it was meant as a package named “All Toolboxes”, one of us managed to download first “Sentinel Toolboxes” package instead, thinking it was the correct thing. Fortunately he noticed that there was also “All Toolboxes” package.
2. It would be nice if it was mentioned that Python configuration option should be ticked in SNAP installation. Although this was not enough to make the program run, as the snappy library had to be added to Python libraries manually anyway.
3. The link you provided us to fix the snappy configuration for snappy module was a bit unclear in some cases, we do not expect that it’s your problem of course.
4. “Make sure all required files (6 python files, geojson file) and folders (unzipped and zipped) are in the same directory.” Is this stating that we should already have 2 empty folders named zipped and unzipped in this directory? Why not directly say to create these folders or make the script create them. Turns out you just need to create “zipped” folder for this to program to work currently.
5. Could not run the file ‘help_eAgronom_win_life.py’ unless had more than ~2GB of disk space.
6. In one case, when one of us ran ‘help_eAgronom_win_life.py’ for the first time, the program started downloading products, but got stuck at 1%, and after that it did not do or say anything. Apparently pressing Enter/Return key did the thing, though the program was not asking for anything.
7. “Read the help_eAgronom_win_life.py file comments to see more about possible arguments to give from the command line.” Is there somewhere a documentation describing each argument? Also, cannot find any comments about arguments in that file.
8. It’s not sure how this process is related to the actual application (can’t see any other application either), only that it’s about receiving a picture that is not used anywhere, at least automatically. 

## Acceptance test
### Use cases
#### UC1 - Does not seem to be implemented
1. “User is redirected to our application website from eAgronom website through any major, up-to-date web browser (currently, our development website, www.chelseafc.cs.ut.ee)” - Do not know if it works, we do not have access to eAgronom home page (found via Google) - could provide a link if that was incorrect page. Does not seem to be part of code provided in repository.
2. “ESA satellite picture of the general area of the coordinates is displayed by the application (picture previously acquired automatically from ESA).” - Does not seem to be implemented, as currently we have to move and rename the pictures manually in application we set up locally.
3. “A colored outline of the user's field using the coordinates that were given at step 3 is drawn.” - We could not determine any outlines on the output picture. 

#### UC2 and UC3 - Not implemented

### Requirements
#### High priority Requirements
1. “The system gets up to date satellite pictures from ESA, either manually or automatically” - Manual approach seems to be working, does not seem to be automatic approach. If you have some script that is not in repository… Well, it probably should be.
2. “The system takes WGS 84 coordinates as input and displays a satellite picture of that general area for the user.” - Current system takes command line arguments, not input. System generates the picture and currently does not display it.
3. “The system draws the users' field outline using the coordinates given as input.” - Not implemented.

#### Low priority Requirements
1. “The system calculates the size of the field that is displayed to the user and displays it on the field” - Does not seem to be implemented.
2. “The user can view an archive which consists of previous pictures of his/her field” - Cannot find any archives at the webpage. Does not seem to be implemented.