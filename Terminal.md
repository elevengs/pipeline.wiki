I recommend using the [Visual Studio Code](https://github.com/elevengs/pipeline/wiki/Visual-Studio-Code) terminal if you are not acquainted with the terminal.

## Visual Studio Code Terminal

1. Open a folder in Visual Studio Code using the File > Open... menu item.
2. Find the Terminal menu at the top of your window or screen (it will be a few entries to the right of the File and Edit menus).
3. Click it and then click on "New Terminal."
4. A new panel with a terminal should appear at the bottom of your window.
    1. You can open multiple terminals and switch between them by pressing the "+" button to the right of where it says "Terminal" in the new panel that opens.
5. To run a command, click inside the blank region of the panel, type your command, and press enter.

However, you can also use any terminal that is installed by default on your computer.
1. MacOS: [Terminal](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac)
2. Windows: [Windows Terminal](https://apps.microsoft.com/detail/9n0dx20hk701)
3. Linux (if neither of these are installed, you probably know what you're doing anyway):
    1. GNOME: [GNOME Terminal](https://wiki.gnome.org/Apps/Terminal)
    2. KDE: [Konsole](https://apps.kde.org/konsole/)

## Changing directories

Commands run in a specific folder. 
To change the current folder, run `cd XXX`, replacing `XXX` with the path of the folder you want to change directories to.
To check the current folder, run `pwd` (**p**rint **w**orking **d**irectory). A more detailed guide can be found [here](https://terminalcheatsheet.com/guides/navigate-terminal).

### Quick `cd`

On MacOS and most Linux systems, you can drag and drop a folder onto the terminal to paste its path. For example, if you want to go to your `data` folder in the terminal:
1. Type `cd ` (make sure you include the space at the end). Do not run the command.
2. Find the `data` folder in Finder or your file explorer.
3. Drag it onto the command line. It should now say something like: `cd /XXX/YYY/ZZZ/data`.
4. Press enter to run the command.
