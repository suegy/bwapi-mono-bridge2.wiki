## Project Goal ##
The aim of this project is to allow people developing bots in a managed language to interface BWAPI without the need to create a wrapper themselves. SWIG offers great capabilities in keeping up with the constant changes in the original BWAPI.

## First Steps ##
* [Setting up](StarCraft-Setup-BWAPI) StarCraft and BWAPI
* [Creating](MonoBridge-Setup) the BWAPI-mono-Bridge2 to allow us to connect Csharp (or Java,ruby,Prolog) to StarCraft
* [Building](CsharpAI) your first example bot in VisualStudio



## About this project ##
This project is based on the original [bwapi-mono-bridge](http://code.google.com/p/bwapi-mono-bridge/) by dpershouse which seems to be no longer maintained. The project uses the version of BWAPI which is still used in tournaments like [SSCAI](http://www.sscaitournament.com/) or [AIIDE StarCraft competition](http://webdocs.cs.ualberta.ca/~cdavid/starcraftaicomp/)

It just updates the code so that you can run the latest version of BWAPI 3.7.4 with mono and Visual Studio 2010.

_[09/2014] We are currently thinking of upgrading the wrapper to be able to work with BWAPI 4.0.1_
_[06/2015] Upgrade currently not possible due to some issues of BWAPI and C++11 and SWIG


The project was created so that other people can easily use BWAPI 3.7.4 with mono as well.