These are the steps to follow to install the FRC 2020 development environment.

Components:
* [Git for Windows](#git-for-windows)
* [TortoiseGit](#tortoisegit)
* [NI FRC 2020 Game Tools](#ni-FRC-2020-Game-Tools)
* [WPILibInstaller](#WPILibInstaller) for Java and C++
* [CTRE Phoenix Framework](#ctre-phoenix-framework)
* [Installing VS code Library for WPILib and CTRE](#Install-VS-Code-Libraries)
* [Updating WPILib](#updating-wpilib)


# Git For Windows

Git client for windows

Download the latest version of Git for Windows. <br/>
Download page: https://git-scm.com/download/win

Run the downloaded installer. <br/>
While installing, use defaults except:

* In **Select Components**: <br/> Unselect `Windows Explorer integration`

* In **Choosing the default editor used by Git**: <br/> `Use Visual Studio Code`

* In **Configuring the line ending conversions**:<br/> `Checkout Windows-style, commit Unix-style line` <br/> (This is the default, but make sure it's set to this!)

***
# TortoiseGit

GUI-based git interface with a Windows-like look and feel

*Note: Install [Git](#git-for-windows) **before** installing TortoiseGit*

Download the latest version of TortoiseGit. <br/>
Download page: https://tortoisegit.org/download/ <br/>
-> For programming team laptops, download the 64 bit installer

Run the downloaded installer. <br/>
While installing, use all defaults.

On the final page of the Setup Wizard, make sure `Run first start wizard` is checked, and click `Finish`.

In the First Start Wizard, use defaults *except*:

* In **Configure git.exe**: <br />
Click `Check now` and make sure your git version shows up to the left of the button. <br/>
-> If the version doesn't show up, Git may not be installed correctly.

* In **Configure user information**: <br/>
Name: Team1388 <br/>
Email: programming@eaglerobotics.com <br/>
*(Note: You should **always** check `Set author` and use your own email address when committing. This user information is a default value, which is required by Git.)*

***
# NI FRC 2020 Game Tools

Install the latest "ni-frc-202x-game-tools_xxxx_offline.xxx".

1. Run the installer.
   * **2020**
     * Copy the file. DO NOT move, be careful to copy "ni-frc-2020-game-tools_xxx_offline.zip" from Google Drive "Downloads/2020/" folder to local download folder.
     * Extract contents of "ni-frc-2020-game-tools_19.0_offline.zip"
   * **2021**
     * Copy the file. DO NOT move, be careful to copy "ni-frc-2020-game-tools_xxx_offline.iso" from Google Drive "Downloads/2020/" folder to local download folder.
     * Open the .iso file.  You do not need to extract this file, as an .iso file will open as a folder on Windows 10.
   * Run "Install.exe"
   * "User Account Control" dialog. Click yes.

1. "NI Package Manager" dialog. 
   * select the "I accept..." radio button. Click "Next".
   * ensure "Disable Windows fast startup" is checked. Click "Next".
   * "Review...". Click "Next".

1. "Installing FRC Game Tools". 
   * Ensure "NI Certificates Installer" is checked. Click "Next".
   * "You must accept the license...". Select the "I accept..." radio button. Click "Next".
   * "Review the following...". Click "Next".

1. "NI Licensing Wizard" dialog.
   * Click "jtechau@gmail.com" and click "Log out".
   * "NI User Account" dialog.  Email: 1388programming@gmail.com  Password: Team1388   and click "Login"
   * Serial Number: B04P86750 (2020)
   * Serial Number: B05P02206 (2021)
   * Click "Activate"
   * Click "Next"
   * Click "Close"

1. "Installing FRC Game Tools" dialog. click "Reboot Now".

***
# WPILibInstaller

   * Copy the file. DO NOT move, be careful to copy "WPILibInstaller_Windows64-202x.x.x.xxx" from Google Drive "Downloads/2020/" folder to local download folder.
   * **2020**
     * Right click on local download folder only and click "ExtractAll"
   * **2021**
     * Open the .iso file.  You do not need to extract this file, as an .iso file will open as a folder on Windows 10.
   * Run "WPILibInstaller_Windows64-2020.1.2.exe"
   * If Windows Defender warns you, click ?"" then click ?"Install anyway"
   * "AdminChecker" dialog. click "Current User"
   * "WPILib Installer" dialog.
      * **2020**
        * "Select/Download VS Code" and from "Selector" dialog, click "Download".
        * click "Execute Install"
      * **2021**
        * "Download VS Code for Single Install"; when "Valid VS Code Selected" appears, click "Next".
        * click "Install for all Users"
   * "Finished! Use Desktop Icon to Open VS Code". click "OK"

---
# CTRE Phoenix Framework

Install `CTRE Phoenix Framework v5.17.3.1.exe`

1. Run `CTRE Phoenix Framework v5.17.3.1.exe` from google drive downloads folder
1. Ensure only roboRIO-FRC -> C++/Java is checked.
1. Agree to all licenses and wait for install to complete.

---
# Install VS Code Libraries

Installing the Library for CRTE and WPILib 
1. In VS Code, press the WPILib Command Palette
1. Select Manage Vendor Libraries
1. Select Install new Library (Offline) 
1. Click Both WPILib and CRTE libraries
1. Hit ENTER and pat yourself on the back


# Updating WPILib

Updating the installed version of WPILib to the latest 2020 version

1. Extract the latest `WPILibInstaller_Windows64-2020.*.zip` file (`WPILibInstaller_Windows64-2020.2.2.zip` at time of writing) to the Desktop
1. Run the `WPILibInstaller_Windows64-2020.*.exe` on your desktop
1. Choose "Current User"
1. Do **NOT** select a VSCode installer as we already have VSCode installed.
1. Click "Execute" and wait for completion
1. Close VSCode and re-open it.
1. VSCode will recommend that you run a build. Click yes and ensure that the build completes.