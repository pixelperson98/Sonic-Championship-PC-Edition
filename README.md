Sonic Championship PC Edition 1.0.0


An unofficial fan-made launcher for the arcade game Sonic Championship.


This project is not made by, endorsed by, or affiliated with SEGA. It does not contain any ROMs or SEGA game files.


What you need




m2-hle2 emulator: Build it on your computer by following the instructions in its README: https://github.com/biggestsonicfan/m2-hle2


Sonic Championship ROM: Supply your own legally obtained ROM in .zip format.




Download and run






Download SonicChampionshipLauncher-x86_64.AppImage from the release assets.






Verify the downloaded file using its SHA-256 checksum:


sha256sum -c SonicChampionshipLauncher-x86_64.AppImage.sha256






Make the AppImage executable:


chmod +x SonicChampionshipLauncher-x86_64.AppImage






Launch it:


./SonicChampionshipLauncher-x86_64.AppImage






On first launch, select your m2-hle2 build folder and your ROM file. The launcher will handle the remaining configuration.






What's included


Play




Game preview.


Coin/Freeplay status indicator.


On-screen controls reminder.


Game launching interface.




Game Settings




All 16 arcade test-menu options available through dropdown controls.


Options include match count, timer, enemy rank, energy levels, barriers, damage, and display type.




Coin/Credit Settings




Coin chute type selection.


Freeplay and credits-per-coin modes.


All 26 original coin/credit configurations.




Video Settings




Picture scaling from 1x to 4x.


CRT scanlines filter.


Original arcade picture appearance.


Depth-per-pixel option.


Fullscreen mode.


Game profile and region selection.




Profiles




Save and switch between launcher configurations.


Profiles store launch options such as picture size and fullscreen mode.




Arcade Settings (Debug View)




Save Backup RAM snapshots.


Inspect changed bytes.


Reset arcade settings to factory defaults.


Open the Backup RAM backups folder.




Safety




A backup is created before every settings save and factory reset.




Known issues and limitations




The emulator and ROM are not included. Players must build the emulator and supply their own ROM.


The game preview uses a generated animation by default. You can replace it with your own screenshot or video at:
~/.config/sonic-launcher/preview.png or preview.mp4


Picture scaling is an upscale, not true HD rendering. The 3D graphics are still rendered at the original arcade resolution of 496x384.


Widescreen rendering is not supported.


When Freeplay is selected, the credits-per-coin dropdown displays #1 after reloading. The previous credit configuration is not remembered.


Close the game before saving arcade settings. The launcher warns you, but cannot prevent changes while the game is already running.


Factory reset has not been tested on every system. A backup is always created before resetting.


Profiles store launcher options only. Arcade settings are shared across all profiles because the game stores them in a single save file.


AppImage on Ubuntu 22.04 and newer may require libfuse2:
sudo apt install libfuse2


Preview video may display a black screen if the required Qt Multimedia FFmpeg codecs are missing. On Ubuntu, install the appropriate Qt multimedia FFmpeg package.


Controls use the emulator's default configuration. Gamepad setup must be performed inside the emulator.


Tested on Omarchy (Arch Linux) and Ubuntu. Other Linux distributions have not yet been tested.




Credits and licensing




Launcher: MIT License, Copyright © 2026 Pixel Kernel.


Emulator: m2-hle2 by biggestsonicfan. Not included in this release. Visit the original project page for its source and build instructions.


Third-party components: Qt and PySide6 (LGPL-3.0), and PyInstaller. See THIRD_PARTY.md for details.


Game and characters: Sonic and Sonic Championship are intellectual property of SEGA.



