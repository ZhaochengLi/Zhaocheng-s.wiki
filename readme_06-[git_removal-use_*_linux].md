# git remove trick and the use of * in command line
## Editor: Zhaocheng
### date: 2018-Jul-11 &nbsp; location: Victoria
Wow it's been a roller-coaster today, and indeed I learn a lot from the incident that I almost empty my GitHub!

PART ONE:

Here I am going to talk about the git remove trick. Usually when you delete something in git then you use command `got rm (-r) fileName`, you are going to delete it from both the remote and local location. the **Unstaged changes** mean you have not commit such changes, while **staged changes** mean otherwise.

**But** when you use `git rm (-r) --cached fileName`, you actually are going to delete them remotely while you keep them locally. So naturally, next time when you delete them locally, the remote will not reflect. Starting treating them as new files to remote again.
![src](https://github.com/ZhaochengLi/Zhaocheng-s/blob/master/source/images/git%20rm%20--cached.png)

REFERENCING FROM STACKOVERFLOW.COM

PART TWO:

Next we are talking about the some usages of * in command line.

![pic1](https://github.com/ZhaochengLi/Zhaocheng-s/blob/master/source/images/use_star_01.png)

![pic2](https://github.com/ZhaochengLi/Zhaocheng-s/blob/master/source/images/use_star_02.png)

It is very often used when you working on a pile of files with similar characters in their names or their extension.