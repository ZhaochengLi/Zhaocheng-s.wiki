# GPG/pull-request/find/hidden-files
## Editor: Zhaocheng
### date: 2018-Jul-09 &nbsp; location: Victoria
Here we introduce some interesting topic we discovered. Some of them are totally new to me, while some are known by me but I never dig any deeper on those.<br/>
1. First of all, is an introduction to ***pnupg*** software to encrypt/decrypt sensitive information. [Click](https://github.com/ZhaochengLi/Zhaocheng-s/blob/master/source/pdfs/pnupg/intro_to_gpg.pdf) to see full info, or see another simple file in the ***source/pdfs/pnupg*** directory.
2. Secondly, what is ***PULL REQUEST*** for in GitHub exactly?
>In general, the PULL REQUEST let you tell others about changes you've pushed to a git repository. Once a pull request is sent, interested parties can review the set of changes, discuss potential modifications, and even push follow-up commits if necessary. Check [here](https://github.com/ZhaochengLi/Zhaocheng-s/blob/master/source/pdfs/pull_request_tutorial.pdf)

It is very commonly used for team collaboration. <br/>

&nbsp;&nbsp; 3. This idea is a huge help when you want something but you forgot the directory of it. By using ***find*** in command line properly, you can have the directory for the desired location of a file/folder. Check [here](https://github.com/ZhaochengLi/Zhaocheng-s/blob/master/source/pdfs/find_file_command_line.pdf)<br/>

**Also, at the meantime, if you want to know more about bash shell command, please check [here](https://github.com/ZhaochengLi/Zhaocheng-s/blob/master/source/pdfs/bash_shell_programming_linux.pdf)**<br/>

&nbsp;&nbsp; 4. There are alway lots of files starting at . so that you can not see them directly using ***ls*** in command. You can see them by typing ***ls -a***, ***ls -al*** to check all files including hidden files. The command ***ls -ld .?**** checks hidden files only. NOTICE that is you type ***hello.****, you want a file named hello with any datatype.




