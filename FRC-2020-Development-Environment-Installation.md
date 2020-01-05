These are the steps to follow to install the FRC 2020 development environment.

Components:
* [Git for Windows](#git-for-windows)
* [TortoiseGit](#tortoisegit)
* [FRC Update Suite (National Instrument Software)](#frc-update-suite-national-instrument-software) (2019)
* [Development tools](#development-tools) for Java and C++
* [Vendor Libraries](#vendor-libraries)
* [Building robot code](#building-robot-code)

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

NOTE: being edited from here down...



1. Install "ni-frc-2020-game-tools_19.0_online.exe" 

1a. DO NOT move, be careful to copy "ni-frc-2020-game-tools_19.0_online.exe" from Google Drive "Downloads/2020/" folder 
to local download folder.

1b. Run "ni-frc-2020-game-tools_19.0_online.exe"

1c. "User Account Control" dialog. Click yes.

1d. "NI Package Manager" dialog. 

1d1. select the "I accept..." radio button. Click "Next".

1d2. ensure "Disable Windows fast startup" is checked. Click "Next".

1d3. "Review...". Click "Next".

1e. "Installing FRC Game Tools". 

1e1. Ensure "NI Certificates Installer" is checked. Click "Next".

1e2. "You must accept the license...". Select the "I accept..." radio button. Click "Next".

1e2. "Review the following...". Click "Next".

1f. "NI Licensing Wizard" dialog.

1f1. Click "jtechau@gmail.com" and click "Log out".

1f2. "NI User Account" dialog.  Email: 1388programming@gmail.com  Password: Team1388   and click "Login"

1f3. Serial Number: B04P86750

1f4. Click "Activate"

1f5. Click "Next"

1f6. Click "Close"

1g. "Installing FRC Game Tools" dialog. click "Reboot Now".






2. DO NOT move, be careful to copy "WPILibInstaller_Windows64-2020.1.2.zip" from Google Drive "Downloads/2020/" folder 
to local download folder.

2a. Right click on local download folder only and click "ExtractAll"
 
2. Run "WPILibInstaller_Windows64-2020.1.2.exe"

2a. If Windows Defender warns you, click ?"" then click ?"Install anyway"

2b. "AdminChecker" dialog. click "Current User"

2c. "WPILib Installer" dialog.  

2c1. "Select/Download VS Code" and from "Selector" dialog, click "Download".

2c2. click "Execute Install"

2d. "Finished! Use Desktop Icon to Open VS Code". click "OK"
