This howto works only on Windows machines. There should be a way to get it working on Mac and Linux using Wine.

### Required:
* StarCraft with the Broodwars Expansion
  * patch the game to Version 1.16.1 
* Visual Studio 2013 (Express)
* [BWAPI 4.1.1Beta](https://github.com/bwapi/bwapi/releases/download/v4.1.1-Beta/BWAPI_411B_nosetup.7z)

### Setup the Environment:
* Install the game and patch to version 1.16.1 
  * (the patch needs to be run as administrator otherwise it won't install)
* for simplicity and future reference I assume you installed the game into `C:\Program Files (x86)\StarCraft`
* download and unpack/install BWAPI
  * use a location where you normally store projects, lets assume `C:\Users\[User]\Documents\Projects\BWAPI`
* copy the Chaos Launcher into your StacrCraft folder `C:\Program Files (x86)\StarCraft\chaoslauncher`
  * give the Chaos Launcher admin priviliges otherwise some things simply won't work
* Copy all files from inside `C:\Users\[User]\Documents\Projects\BWAPI\Starcraft` into `C:\Program Files (x86)\StarCraft` *(do not copy the folder like you did with the Chaos Launcher)*
* install `C:\Users\[User]\Documents\Projects\BWAPI\vcredist_x86` as well otherwise you could run into an issue where the game will tell you you are missing a library

Now its time to test if everything works so far:
* Start the Chaos Launcher
  * switch on W-mode to start the game in a regular sized window
  * The game folder in the settings tab should be correct
  * The bottom drop down menu should show "StarCraft 1.16.1"
  * Start the game
  * If everything worked to game will pop up as a 640x480 window, if it goes full screen you missed switching on `W-mode` in the Launcher. If the game does not start check that the Launcher has admin priviliges and that the install path in the setings screen is correct.
* Quit the game... We now are ready to set up BWAPI and a template project




