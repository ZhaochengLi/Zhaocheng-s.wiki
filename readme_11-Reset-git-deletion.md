You are always vary careful about what you do on your repository. But sometimes bad happens. Such as you mistakenly delete a valuable file and you want to get it back. Here is a idea.

1. first use `git reset Head filename` to realize what movement you just did, and which file you actually want to reset.

***notice*** that remember to check status using `git status` from time to time.

2. use `git checkout -- filename` to get it back!!!