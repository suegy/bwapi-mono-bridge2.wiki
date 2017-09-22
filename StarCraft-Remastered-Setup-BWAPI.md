Based on the Tutorial from the Nice people over at [Hondy Groghut Stuff](https://hondygroghut.wordpress.com/) we can now also use Starcraft BW Remastered


Main Bot/AI plan:

1) How to start, 
1.a) Download required packages, 
1.b) How to install them, 
1.c) How to correct configure. 
2) My first Bot/AI, 
2.a) For beginners, 
2.b) Launch the Bot/AI. 
3) Thanks.



1.a) Download required packages:

At first we have to download the game (now is free so take a let’s and enjoy!):
Game required ~7Gb space right now, because it is a remastered version now.
There is a link to download the game from official web:
[https://www.battle.net/download/getInstallerForGame?os=win&locale=enUS&version=LIVE&gameProgram=STARCRAFT&id=193033459.1482448021](https://www.battle.net/download/getInstallerForGame?os=win&locale=enUS&version=LIVE&gameProgram=STARCRAFT&id=193033459.1482448021)

Next we should have game version equal to 1.16.1 so we have to download old patches too.

BroodWar v1.16.1 link:
[http://ftp.blizzard.com/pub/broodwar/patches/PC/BW-1161.exe](http://ftp.blizzard.com/pub/broodwar/patches/PC/BW-1161.exe)

If you wanna make bots in StarCraft v1.16.1 there is a link:
[http://ftp.blizzard.com/pub/starcraft/patches/PC/SC-1161.exe](http://ftp.blizzard.com/pub/starcraft/patches/PC/SC-1161.exe)

If you don’t have development enviroment yet. You can download it too from this link (warrning! disc space ~5Gb+ required):
https://download.visualstudio.microsoft.com/download/pr/11152782/045b56eb413191d03850ecc425172a7d/vs_Community.exe

Last downloading step is a required that is a BW API. Link to instalation version you can find here:
https://github.com/bwapi/bwapi/releases/download/v4.2.0/BWAPI_420_Setup.exe

If you want to compile API with full debug information, you have to download API source and compile it with debug state (API source in this link):
https://github.com/bwapi/bwapi/archive/v4.2.0.zip

If all you have now you can go to installation step.

1.b) How to install them:

When you downloaded and installed game. You can take two another different steps to downgrade the game (unfortunately it is required to BWAPI).

— Basic Step —

Game Preparing: 
In basic step you have to go to the game installation folder (you can find there 2 CD MPQ format and game files – mainly is this path “C:\Program Files (x86)\StarCraft”).

When you will be in there you have to rename this files:

BroodWar.mpq –> BroodWar.exe
StarCraft.mpq –> Install.exe
Next step will be game installation:
-Run “Install.exe”,
-If you want the same path (it will overwrite remastered version if you press default path – probably this “C:\Program Files (x86)\StarCraft”),
but I prefer to install in another location like “C:\StarCraft” or “C:\Games\StarCraft”.
-When installation will be ask you to pass installation CD-key I preferred to use universal key “1234567890123”,
-If you want make BroodWar Bot/AI too, just run a BroodWar.exe and install BroodWar expansion too,
-When installation be a complete you have to install 1.16.1 game patch (go to download directory and install “BW-1161.exe” or “SC-1161.exe” if you like).

(Remember to rename instalators to mpq and copy them into bw 1.16.1 directory).

API Preparing: 
-Go to download directory and install “BWAPI_420_Setup.exe”,
-When API installed, then go to instalation path (it will required installed development enviroment – “vs_Community.exe” instalation),
-Now run “ExampleProjects.sln”. You will have to sacrifice little more time to understand how it works but if you have little problems there is a link that could help you with it:
http://bwapi.github.io (all about making bot/ai-s you can easy find there and you can also take a look for extended version of bots/ai-s take a look here:
http://www.sscaitournament.com/index.php?action=downloads
and here for examples (much more extended):
https://docs.google.com/spreadsheets/d/1gW6qOr0Ye_DVjsHopDAb6UH6YQBZfuORzDCrkrR3c-Q/edit#gid=0

— Expert Step — (if you not be able to do nothing with it just skip – it’s additional step for Nueerds! :)))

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

API Preparing (look into basic step).

1.c) How to correct configure:
To configure your bot/ai (or spy tool hehe 🙂 too could be) go to Starcraft (1.16.1) instalation directory and go to the “bwapi-data” directory.
Next step is run “bwapi.ini” file by Notepad or Notepad++ (if you don’t have but you wanna have it? there is a link: https://notepad-plus-plus.org/repository/7.x/7.5/npp.7.5.Installer.x64.exe )
In this line with:
ai = …
ai_dbg = … (debug mode)
just put your path to the bot/ai. if you make bot with debug flag then change this line:
ai_dbg = for example:
ai_dbg = C:\Program Files (x86)\BWAPI\Debug\ExampleAIModule.dll
if you bot/ai is ready for release for example:
ai = C:\Program Files (x86)\BWAPI\Release\ExampleAIModule.dll
For more information about configure go here:
http://www.teamliquid.net/blogs/485544-intro-to-scbw-ai-development
and here
http://www.starcraftai.com/wiki/Main_Page

2) My first Bot/AI:

In this section I give you instruction how to run bots, ai-s and prepare it for tournament.

2.a) For beginners:

Back to step 1.c, and make correct configure pathes to test modules.
When you done, go to BWAPI instalation directory (probably this path I guess 🙂 -> “C:\Program Files (x86)\BWAPI\”),
There is a directory with name “Chaoslauncher” open it,
Run “Chaoslauncher – MultiInstance.exe” and configure path (if game was not found!),
Eg Settings>>Installpath: “C:\Games\Starcraft” (remember 1.16.1 only works!),
Restart and run it with windowed mode (if you wish W-MODE should be checked)
Check BWAPI 4.2.0 Injector (Debug Mode),
Run and choose game play to test bot/ai.

2.b) Launch the Bot/AI:

If you want make bot/ai tournament by local then do just this steps:
-Run “ChaosLauncher” (look at 2.a step),
-Choose Check BWAPI 4.2.0 Injector (Release Mode),
-Open directory with StarCraft game and go in to “bwapi-data” directory,
-Open configure file “bwapi.ini” and set “ai = ” (eg “ai = bwapi-data/AI/AI_krasi0_2_35.dll”) and save configuration, (remember to passing correct pathes)

TIP: 
For me best thing in this step is commenting ai by this (eg):
ai = bwapi-data/AI/AI_krasi0_2_35.dll
;ai_dbg = bwapi-data/AI/InteractiveIron.dll
And only uncomment before start.

-Run first window by “Start” button in “ChaosLauncher”, (to run configuration with first bot/ai)
-Next step to configure next bot
-Just comment and uncomment second bot/ai,
-And run next window (remember to use Chaos Launcher with multiinstance mode and administrator privileges).

To prepare battle go to click in to one of two opened windowed games and select multiplayer game,
In select connection choose Local IP (its will allow you to connect between one pc),
In profile registration make 2 nicks (dosent meter whatever you named just make 2 another profiles like eg “MaryianBot” and “LuigyBot”), (do not select the same nick in 2 windows)
Choose one of opened game and create basic game (it should be shown in the second window like normal local created game on LAN),
Configure game and start enjoy the battle :).

TIP:
Sometimes bots are written in exec modules (like “ExampleClientModule.exe”).
They are required only BroodWare API injected in game (you just run ChaosLauncher with injected API).
This should enough to run tournaments in your home :).

3) Thanks:

In first step I would like to apologize for my weak english (I hope you will forgive me for :).
I hope soo that my “mini tutorial” helps you (in tiny extent :).
If you want once more tips about this stuff you can look here too:
http://www.teamliquid.net/forum/brood-war/484849-improving-mineral-gathering-rate-in-brood-war

Have a fun and make enjoy yourself ^^.
