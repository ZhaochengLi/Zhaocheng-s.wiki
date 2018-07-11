# Launch GUI app from Terminal Command
## Editor: Zhaocheng
### date: 2018-Jul-10 &nbsp; location: Victoria
We are going to demonstrate how to launch any graphical Mac app from the command line of OS X. including how to open specific files from the command line with a GUI app, and how to edit and open those files with root access if it's necessary.

We will try several commands (noticing that you can always find a fully detailed instruction by just type "open" on command line):
1. `open -a AppName`, which will open the defined app named "AppName";
2. `open -a TextWrangler /etc/motd` helps you open & edit */etc/motd* with TextWrangler, instead of doing it with vim or nano. Notice that you'd give the full path of the desired file location.
3. there are many usages for the open command rather than just editing text files, so use your imagination and get creative. Open could be particularly useful to system administrators who ***utilize it in a shell script, perhaps to launch a specific GUI application at a scheduled time.***
4. FUN FACT: it you a lunching an app with spaces in its name, you'll want to use a backslash before each space.
5. You can even open files with ***sudo*** by using the open command if you need to edit a file as root, for example: `sudo open -a TextEdit /tmp/magicfile`. This will launch the target file into the desired application as root user (ignoring this if you login as a root user already), giving full root privileges to edit and modify the file, which is quite helpful for editing many system files. Of course, DO NOT modify any system file if you do not know what you're doing.
6. A FUN ONE!!! Creating Shell Aliases for frequently launched GUI Apps. just for SAVING TIME. We will take the aforementioned Adobe Photoshop app as an example since the file name id lengthy, so here's how we'll do this with the MAC OS X default Bash shell:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+ First launch the profile or .bash_profile into a text editor: `nano .profile` or `open -e .profile`. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+ Ignoring whatever else may be in this file (it could be empty also), add the following to a new line: `alias photoshop="open -a Adobe\ Photoshop\ CS"`. This create an alias.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+ So next time, instead of typing `open -a Adobe\ Photoshop\ CS`, we simply type `photoshop`. Save .profile and you are on your way! Be sure to pick an alias to a command that does not already exist.

Attaching the full version of the resource: [HERE](https://github.com/ZhaochengLi/Zhaocheng-s/blob/master/source/pdfs/Launch_GUI_Applications_from_Terminal.pdf)