Based on the Tutorial from the Nice people over at [Hondy Groghut Stuff](https://hondygroghut.wordpress.com/) we can now also use Starcraft BW Remastered




* Download required packages:

  * Download the game ( requires ~7Gb space initally, you can free up a lot later)
    There is a link to download the game from official web:
    [StarCraft Installer](https://www.battle.net/download/getInstallerForGame?os=win&locale=enUS&version=LIVE&gameProgram=STARCRAFT&id=193033459.1482448021)

* Next we should have game version pre 1.16.1 so we need to patch: [BW-1161 patch](http://ftp.blizzard.com/pub/broodwar/patches/PC/BW-1161.exe)
* Installation for Use With BWAPI:
  * downloaded and install the game 
  * go to the game installation folder (you can find there 2 CD MPQ format and game files – mainly is this path `C:\Program Files (x86)\StarCraft`).
  * rename the files:
    `BroodWar.mpq –> BroodWar.exe`
    `StarCraft.mpq –> Install.exe`
* Next step will be game installation:
    * Either delete the original installation and only keep the two files or Run `Install.exe`,
    * If you want the same path (it will overwrite remastered version if you press default path – probably this `C:\Program Files (x86)\StarCraft`)
    * upon installation use universal key “1234567890123”
    * run the `BroodWar.exe` and install BroodWar expansion too
  * update the game by installing 1.16.1 game patch
  * rename install files back their original mpq and copy them into bw 1.16.1 directory


In this step required additional tools. There is a link to download MPQ Editor:
http://zezula.net/download/mpqediten64.zip
and list files (required).
http://zezula.net/download/listfiles.zip

Run unpacked editor with list files and configure pathes (required to lookup files from mpq).
Go to remastered game path (default “C:\Program Files (x86)\StarCraft”) and open BroodWar.mpq (if you want Starcraft without expansion then StarCraft.mpq).
When you opened archive with know names (with corrected file list path configuring) go to “files” directory,
Make directory for StarCraft game (eg “C:\StarCraft” or “C:\Games\StarCraft”) and unpack all files there (form “files” directory – placed on archive).
Go into unpacked starcaft directory and delete “fonts” directory (it’s optional but it isn’t in use).
Next copy this files from remastered path “StarDat.mpq”, “BroodWar.mpq” (optional if you don’t want to use exapnsion set), “StarCraft.mpq” into unpacked directory.
Run “StarCraft.exe” and leave game (It should ask you to pass CD).
Next go to download directory and install patch 1.16.1 (if patch don’t auto-update then you have to run “StarEdit.exe” – this should correct missing path to patching).

