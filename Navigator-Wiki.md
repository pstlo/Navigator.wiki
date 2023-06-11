![title](https://github.com/pstlo/Navigator/assets/119834037/6584a52e-8fbf-4ae0-998d-033bcf2da310)

Feel free to report bugs or leave feedback [here](https://pstlo.github.io/navigator/feedback.html)

# Getting Started

## Players:
* To download the latest version of Navigator, head over to the [downloads page](https://pstlo.github.io/navigator/downloads.html) and select the version for your operating system. 
  * _Versions marked with a 'C' indicate that the python script was first converted to Cython for potential performance improvements. Performance improvements may be negligible, as the code is being converted automatically (as of `v0.4.9`)_
  * _In the event that the download is flagged by your browser, you may have to allow it in order to continue. This will likely persist until Navigator is code signed_
* Extract the .zip file and run Navigator
  * _On Windows, if the program is flagged by Windows Defender, click 'more info' and then 'run'. This will only happen on the first launch_
  * _On MacOS, if the program is marked unsafe, you will have to first right click, then open it. This will also only happen on the first launch_

## Developers:
* You will need Python 3, preferably the latest stable version. 
* Download and install python, and check the box that says "ADD TO PATH"
* Open up your terminal or command prompt and use the following commands to install the required packages:
  * `pip install pygame` core game modules
  * `pip install python-dotenv` for loading environment variables
  * `pip install cryptography` for encrypting and decrypting game records
  * `pip install pypresence` for Discord presence
  * `pip install dnspython` for connecting to leaderboard database
  * `pip install certifi` for certifying leaderboard connection
  * `python -m pip install pymongo==3.11` database drivers
  * _You may need to use `pip3` or `python3` depending on your system_
  * _On Linux, especially Raspberry Pi, you may need to do a few `apt-get`'s to get the drivers necessary for graphics and fonts_
* Navigate to Navigator-main and run the program
  * on Windows, use `python Navigator.py`
  * on MacOS and Linux, use `python3 Navigator.py`
  * to get debug information, use `Navigator.py debug`

_If you are an actual developer, you probably already know what you are doing. This is intended for my friends, or anyone else who wants to mess around with the game_

***

# Documentation (in progress)

I would like to apologize to anyone whose eyes I may have offended whilst attempting to read my code. It is not standardized by any means, nor is it particularly well written. I intend to break the source code up into multiple files if needed, but for now am using indentation folding in my IDEs to keep my sanity while writing.

Here is a brief and unprofessional breakdown of the source code:

## Classes
* ### Settings
  * Variables
    * _list_ `screenSize` define game screen height and width ([800,800])
    * _int_ `fps` clock tick rate (60)
    * _bool_ `fullScreen` indicate screen mode (False)
    * _bool_ `showFPS` display frame rate in window caption (False)
    * _bool_ `useController` allow controller input (True)
    * _bool_ `cursorMode` allow cursor input (True)
    * _int_ `cursorFollowDistance` cursor follow deadzone (25)
    * _int_ `cursorRotateDistance` cursor rotation deadzone (10)
    * _int_ `cursorThickness` set crosshair thickness (2)
    * _bool_ `showHUD` draw game HUD (True)
    * _list_ `shieldColor` shield UI color ([0,0,255])
    * _list_ `fullShieldColor` shield UI color when charged ([0,255,255])
    * _list_ `fuelColor` fuel UI color ([255,0,0])
    * _int_ `timerDelay` game clock tick delay in ms (1000)
    * _int_ `pauseMax` max allowed user pauses per game (5)
    * _list_ `spawnRange` power-up spawn range ([0.15,0.85])
    * _int_ `spawnVertices` power-up spawn area shape vertex count (8)
    * _int_ `pointSize` scaled power-up size (25)
    * _int_ `playerShieldSize` player shield visual size (48)
    * _int_ `shieldVisualDuration` player shield visual duration (250)
    * _int_ `minDistanceToPoint` minimum distance between power-up spawns (100)
    * _int_ `maxRandomAttempts` maximum attempts at generating a valid power-up (100)
    * _bool_ `showBackgroundCloud` draw moving cloud over the background (True)
    * _int_ `cloudSpeed` background cloud movement speed (1)
    * _int_ `cloudStart` background cloud starting Y coordinate (-1000)
    * _float_ `cloudSpeedAdder` background cloud movement speed increment between levels (0.5)
    * _list_ `primaryFontColor` main game font color ([0,255,0])
    * _list_ `secondaryFontColor` secondary game font color ([255,255,255])
    * _int_ `maxIcons` maximum number of meteors on home screen (5)
    * _int_ `maxIconSpeed` maximum home screen meteor speed (5)
    * _int_ `maxIconRotationSpeed` maximum home screen meteor rotation speed (3)
    * _int_ `minIconSize` minimum home screen meteor size (30)
    * _int_ `maxIconSize` maximum home screen meteor size (100)
    * _bool_ `showVersion` show game version on home screen (True)
    * _bool_ `showMenuIcons` show UFO and meteor icons on home screen (True)
    * _int_ `stageUpCloudStartPos` stage up cloud starting Y coordinate (-900)
    * _int_ `stageUpCloudSpeed` stage up cloud movement speed (8)
    * _int_ `mainCreditsSpeed` credits movement speed (1)
    * _int_ `extraCreditsSize` supporter text size (50)
    * _int_ `maxExtras` maximum supporter names on screen at a time (3)
    * _int_ `minBackgroundShipSpeed` minimum supporter movement speed (2)
    * _int_ `maxBackgroundShipSpeed` maximum supporter movement speed (3)
    * _int_ `minBackgroundShipSize` minimum supporter background size  (50)
    * _int_ `maxBackgroundShipSize` maximum supporter background size (100)
    * _int_ `minBackgroundShipSpawnDelay` minimum supporter spawn delay (500)
    * _int_ `maxBackgroundShipSpawnDelay` maximum supporter spawn delay (3000)
    * _bool_ `showBackgroundShips` display supporter backgrounds in credits menu (True)
    * _bool_ `showSupporterNames` display supporter names in credits menu (True)
    * _int_ `musicVolume` game music volume (10)
    * _int_ `sfxVolume` game sound effects volume (5)
    * _int_ `numChannels` number of audio channels (16)
    * _bool_ `musicMuted` mute game music (False)
    * _int_ `menuLoopStart` music menu loop start time (1100)
    * _int_ `menuLoopEnd` music menu loop end time (12800)
    * _int_ `musicLoopStart` music game loop start time (25000)
    * _int_ `musicLoopEnd` music game loop end time (76000)
    * _bool_ `resetPlayerOrientation` player direction reset if no movement held (True)
    * _bool_ `drawExhaust` draw player exhaust animation (True)
    * _int_ `exhaustUpdateDelay` exhaust animation delay (50)
    * _bool_ `defaultToHighSkin` default to highest unlocked skin on startup (True)
    * _bool_ `defaultToHighShip` default to highest unlocked ship on startup (False)
    * _int_ `heatSeekDelay` time before player shot projectile starts heat seeking (15)
    * _bool_ `heatSeekNeedsTarget` explode projectile if target not found (False)

  
* ### Assets

  * Variables
     * Objects loaded using various pygame methods are stored in class variables.

  * Functions

    * `resources(relative)`
      * Returns the correct path to the given asset, depending on being run from executable
      * _relative_ is a string representing the relative path to the asset being loaded
    
    * `storeRecords(records)` Writes _records_ dictionary to file

    * `loadRecords()`Read and return records from file

    * `loadGameOverMusic()` Load and set game over music loop

    * `loadMenuMusic()` Load and set menu music loop
    
    * `loadSoundtrack()` Load game soundtrack and set music queue

    * `getDefaultRecords()` Returns game records dictionary for a new user

    * `getDefaultUnlocks()` Returns game unlocks dictionary for a new user

    * `getLeaderboardClient()` Returns leaderboard database client object using PyMongo

    * `getLeaders()` Returns leaderboard dictionary

    * `uploadRecords(records)` Uploads _records_ dictionary to leaderboard database

    * `getNewID()` get a new user ID for leaderboard database connection

* ### Unlocks
  * Stores user ship unlocks as well as unlock criteria

* ### Game
  * Handles main game functions

* ### Event
  * Handles timed game events

* ### Menu
  * Handles menu loops

* ### Player
  * Player ship object

* ### Obstacle
  * Obstacle object

* ### Cave
  * Cave object

* ### Laser
  * Player-fired laser object

* ### EnemyLaser
  * Enemy-fired laser object

* ### Explosion
  * Handles obstacle explosion animations

* ### Point
  * Powerup objects
* ### Icon
  * Menu meteor icon objects

* ### BackgroundShip
  * Credit screen background objects
***
**Created by Mike Pistolesi**\
with art by Collin Guetta\
music by Dylan Kusenko\
& game over music by Simon Colker