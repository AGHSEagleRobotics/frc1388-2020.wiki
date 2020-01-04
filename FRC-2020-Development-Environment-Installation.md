# Git For Windows

Git client for windows

Download the latest version of Git for Windows. <br/>
Download page: https://git-scm.com/download/win

Run the downloaded installer. <br/>
While installing, use defaults except:

* In **Select Components**: <br/> Unselect `Windows Explorer integration`

* In **Choosing the default editor used by Git**: <br/> `Use Visual Studio Code`

* In **Configuring the line ending conversions**:<br/> `Checkout Windows-style, commit Unix-style line` <br/> (This is the default, but make sure it's set to this!)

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