![title](https://github.com/pstlo/Navigator/assets/119834037/6584a52e-8fbf-4ae0-998d-033bcf2da310)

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

_If you are an actual developer, you probably already know what you are doing. This is intended for my friends, or anyone else who wants to mess around with the game_

***

# Documentation

## Classes
* Settings
* Assets
* Unlocks
* Game
* Event
* Menu
* Player
* Obstacle
* Cave
* Laser
* EnemyLaser
* Explosion
* Point
* Icon
* BackgroundShip

***

**Created by Mike Pistolesi**\
with art by Collin Guetta\
music by Dylan Kusenko\
& game over music by Simon Colker