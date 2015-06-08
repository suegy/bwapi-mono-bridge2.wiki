# BWAPI-MonoBridge-Setup
If you have setup [StartCraft and BWAPI](StarCraft-Setup-BWAPI) you can continue here to configure the bridge to develop StarCraft AI in `C#`*

### following steps are assumed to have been done:
* StarCraft installed and patched to 1.16.1 
* BWAPI 3.7.4 downloaded and extracted, let's assume it is extracted to `C:\Users\[User]\Documents\Projects\BWAPI`
* Visual Studio 2010 (express) installed
    * if you want to debug your bot you also need to install [Visual Studio 2008 express](https://go.microsoft.com/?linkid=7729279)
     (ChaosLauncher needs VisualStudio 2008 for the injector to work otherwise it will complain)

## Building a Bridge:
* in your BWAPI folder create a folder called `bwapi-mono-bridge2`
* either dowload the BWAPI Bridge as an archive and extract in the bwapi folder into the bridge folder or `git clone https://github.com/suegy/bwapi-mono-bridge2.git`into the same folder


