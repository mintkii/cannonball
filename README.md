CannonBall - OutRun Engine
==========================

This is a build/port of CannonBall, an open source game engine for the OutRun arcade game, made for macOS. 

For an overview of CannonBall and its features, please read the original [manual](https://github.com/djyt/cannonball/wiki).

CannonBall is written by Chris White ([Blog](http://reassembler.blogspot.co.uk/), [Twitter](https://twitter.com/djyt)). 


Installation
---------------

This port requires macOS 12
* Download the latest release from GitHub. 
* Extract the CannonBall application.

You will **need** to provide your own OutRun game data:
* Launch CannonBall at least once to perform initial setup.
* Navigate to `~/Library/Application Support/CannonBall`
* Insert game data into the `roms` folder, following the instructions in `roms/roms.txt`
Alternatively, you can change the path in the application itself, or by editing the `config.xml` file.

**The game crashes when launched!**
This is probably because of incomplete ROM data. Double check that all the required ROMs are present in `~/Library/Application Support/CannonBall/roms` and try again.

If the issue persists, open an issue in this repository with the crash report.


Development
---------------

CannonBall is coded in C++ and makes use of the SDL 2 and Boost libraries. 
**Do not use this fork to port to other platforms.** Please use the original repository instead. 

* Install Xcode.
* Install the [Boost Library](http://www.boost.org/) with Homebrew, or any other method.
* Install the [SDL Development Library](https://www.libsdl.org/download-2.0.php) with Homebrew, or any other method.
* Extract the CannonBall code somewhere.
* Launch the .xcodeproj, add the necessary frameworks to the project.
* Build.
