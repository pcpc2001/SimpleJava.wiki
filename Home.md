# Welcome to the SimpleJava wiki!

Go to https://github.com/pcpc2001/SimpleJava/wiki

Download new version of Portable Development Environment ([x86](https://drive.google.com/open?id=1UqscB8IG71StruIaNztqAJPHINDvpF4m) or [x64](https://drive.google.com/open?id=1hVa-cOx4pWNVBMiMmrlGyAfXX_iEawmG)). 
Most likely, your Windows is x64.  If unsure, google to how to identify x64 vs x86.

For those who had downloaded the previous version, you should still download this new version.  This version includes Git, Make tool, Java JDK and Visual Studio Code.  Even though all of those tools can be downloaded and installed separately, this portable version also includes some of the settings that I pre-configured.

## Portable Development Environment
### Overview
The portable development environment is modified from Git thumbdrive version found at [here](https://git-scm.com/download/winhttps://git-scm.com/download/win), which contains MingWG Windows Bash.  This Windows version of Bash allows Linux style commands and environments in Windows.

### Setup
1. After PortableGitDev is downloaded, extract the content to a folder.  For example, extract to your Documents folder or Downloads folder.  You can also extract to an USB device if you do not have permission to write on C: Drive.

2.  Now, use file explore and open the new folder you just extracted.  It should be either PortableGitDevX64 or PortableGitDevX86.  Be sure you are opening the PortableGitDev folder not the zip file (If you had opened the zip file, Windows will ask you to extract the files again when trying to open a file for edit).  We will need to make couple modifications before we start Bash terminal.

3.  In the ProtableGitDev folder, you should be able to see a file named "run.bat" (or "run" if Windows hides the file extension).  Right click and select "Edit" or open a Notepad.  Then, drag and drop the file into Notepad.  This should be the content of "run.bat":
``` bat
rem Setup environment (replace 'user' with your desired username)
set HOMEDRIVE=%~d0
set HOME=/home/user
set USERPROFILE=%HOME%
set APPDATA=%HOME%/appData

rem Launch the git bash
start git-bash.exe
```
Change "user" in the line "set Home=/home/user" to your user name.  This can be anything you like, but make sure it is all lower cases and no spaces.
For example:
``` bat
set HOME=/home/joe
```
Save and close the file.

4.  From the PortableGitDev folder, double click on "home" folder.  You should see a sub-folder named "user".  Rename the "user" folder to the same user name you just created in step 3.  (Right click on the icon and select rename.)  You should have a folder within "home" folder that is your user name.

5.  You are ready to start Bash.  Go back to PortableGitDev folder and double click on "run.bat".  DO NOT USE "git-bash.exe" DIRECTLY.  You should see a Bash terminal in couple seconds (First login may take longer).

6.  Verify everything works by typing the following commands into the bash terminal:
```
java -version
```
Java version should be printed.

```
javac
```
Javac options should be printed.

And finally:
```
code . &
```
A Visual Studio Code (VSCode for short) editor should be opened.

7.  Close the VSCode editor.  We still need to setup ssh key with your GitHub account.  In the Bash terminal, type:
```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
Use the email you used to register GitHub account.  Keep pressing "enter" until the key is generated and back out to terminal prompt.  Print the public key to terminal by:
```
cat ~/.ssh/id_rsa.pub
```

Select the the key starting from "ssh-rsa" all the way to the end of your email.  Copy the key.

8.  Open GitHub in your web browser and login.  Click your icon at upper right corner and select "Settings".
9.  Select "SSH and GPG Keys" in the left menu.  Click on "New SSH Key" green button.
10.   Paste the public key you copied into Key textbox.  You may add a title to this key, but it is optional.  Click "Add SSH Key" when you are done.
11.   Go back to Bash terminal and use the following command to test your SSH connection:
```
ssh -T git@github.com
```
Type "yes" when "Are you sure you want to continue connecting (yes/no)?" is prompted.

You should see a "successfully authenticated" message.

12.   Congratulations~~  You just finished setting up your portable development environment.

### What to do next?
There are more software or plug-ins you can add to this environment.  I will cover that later as needed.

