# OSX Convertion of Terminal Command into A Double-clickable Desktop File
## Editor: Zhaocheng
### date: 2018-Jul-09 &nbsp; location: Victoria
Very Often, in OS X, when one has a terminal command that needs to be used often, it's convenient to turn that UNIX command into a double-clickable desktop file with a recognizable icon. How?<br/>
[Bonus: OS X is based on BSD UNIX](https://github.com/ZhaochengLi/Zhaocheng-s/blob/master/source/pdfs/Berkeley%20Software%20Distribution%20-%20Wikipedia.pdf)<br/>
![UNIX](https://github.com/ZhaochengLi/Zhaocheng-s/blob/master/source/images/What-is-UNIX.jpg)<br/><br/>
***BASIC OUTLINE***:
1. Create a UNIX script with a text editor that contains one or more terminal commands.
2. Make it executable.
3. Double click it in the Finder.

Very simple Hum!  `by the way this is how code can be implemented right?! GOT IT`<br/>
Then we will illustrate more in detail.<br/><br/>
I. CREATE A SCRIPT
- UNIX script is similar to *AppleScript*
- consisted of commands and a syntax
- Note: Scripts are a sequence of commands, managed by the scripting language, to achieve a task. The easiest way of writing a script is to use a text editor, like OS X's build-in TestEdit.<br/><br/>

Let's take an example:<br/>
`#!/bin/bash`<br/>
`echo "My Script is running." `<br/>
`# your command is next`<br/>
`uptime`<br/>
`echo "Done!"`<br/>
The first line tells OS X to use Bash as Scripting language.<br/><br/>
Save and make the file with extension .txt.<br/><br/>
II. Make the Script Executable.<br/><br/>
III. Double click to run.<br/><br/>
For more info about these two steps, please reference [here](https://github.com/ZhaochengLi/Zhaocheng-s/blob/master/source/pdfs/OS%20X_%20How%20to%20Convert%20a%20Terminal%20Command%20Into%20a%20Double-Clickable%20Desktop%20File%20%E2%80%93%20The%20Mac%20Observer.pdf)