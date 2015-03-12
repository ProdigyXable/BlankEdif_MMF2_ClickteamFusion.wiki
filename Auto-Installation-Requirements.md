# Auto Installation

To have the extension auto-install to MMF2 and/or Clickteam Fusion, define two _**system variables**_
* MMF2_Path: Uses the directory of the head MMF2 installation path, such as
     * C:\Program Files (x86)\Multimedia Fusion Developer 2
* ClickteamFusion_Path: Uses the directory of the head ClickteamFusion installation path, such as
     * C:\Program Files (x86)\Clickteam Fusion Developer 2.5

![System Variables](https://dl.dropbox.com/u/25332369/ShareX/2014-05/May-07-2014%20-%2025.png)

If done properly, when you compile the project as a whole, excluding the debug options, the extension will install themselves to MMF2 and/or Clickteam Fusion.

If any error appears after building the project, you may need to adjust the values in the system variables. Be sure the path in these variables _**do not end in a '\'**_ or the .mfx files will not auto install.

### ---Note---
The SYSTEM must have write access to the specified folders. You may need to take ownership of the folder or disable the UAC if the AutoInstall.bat continuously fails.