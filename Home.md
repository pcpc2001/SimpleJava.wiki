# Welcome to the SimpleJava wiki!

Go to https://github.com/pcpc2001/SimpleJava/wiki

Download new version of Portable Development Environment ([x86](https://drive.google.com/open?id=1UqscB8IG71StruIaNztqAJPHINDvpF4m) or [x64](https://drive.google.com/open?id=1hVa-cOx4pWNVBMiMmrlGyAfXX_iEawmG))
Most likely, your Windows is x64.  If unsure, google to how to identify x64 vs x86.

For those who had downloaded the previous version, you should still download this new version.  This version includes Git, Make tool, Java JDK and Visual Studio Code.  Even though all of those tools can be downloaded and installed separately, this portable version also include some of the settings that I pre-configured.

## Portable Development Environment
### Overview
The portable development environment is modified from Git thumbdrive version found at [here](https://git-scm.com/download/winhttps://git-scm.com/download/win), which contains MingWG Windows Bash.  This Windows version of Bash allows Linux style commands and environments in Windows.

### Install
1. After PortableGitDev is downloaded, extract the contain to a folder.  For example, extract to your Documents folder or Downloads folder.  You can also extract to an USB device if you do not have permission to write on C: Drive.

2.  Now, use file explore and open the new folder you just extracted.  It should be either PortableGitDevX64 or PortableGitDevX86.  Be sure you are opening the PortableGitDev folder not the zip file (If you had opened the zip file, Windows will ask you to extract the files again).  We will need to make couple modifications before we start Bash terminal.

3.  In the ProtableGitDev folder, you should be able to see a file named "run.bat".  Right click and select "Edit".  Or open a Notepad and drag and drop the file into Notepad.  This should be the content of "run.bat":
``` bat
rem Setup environment (replace 'user' with your desired username)
set HOMEDRIVE=%~d0
set HOME=/home/user
set USERPROFILE=%HOME%
set APPDATA=%HOME%/appData

rem Launch the git bash
start git-bash.exe
```
.... Work in Progress
