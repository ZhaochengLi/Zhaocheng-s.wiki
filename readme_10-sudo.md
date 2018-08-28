# What is `sudo`？
## Editor: Zhaocheng
### date: 2018-Jul-15 &nbsp; location: Victoria
By default, the password for the user `root` (the system administrator) is locked. This means you cannot login as root or use su. Instead the **installer** will set up `sudo` to allow the user that is created during install to run all administrative commands.

This means that in the terminal you can use `sudo` for commands that require root privileges. All programs in the menu will use a graphical `sudo` to prompt for a password. When `sudo` asks for a password, it needs ***your password***, this means that a root password is not needed.

to run a command which requires root privileges in a terminal, simply prepend `sudo` in front of it. To get an interactive root shell, `sudo -i`

Of sourse you can let more user to have the privileges as root, for more information, just type `man sudo_root` in the terminal.