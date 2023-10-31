## What are commands?
Commands are used by the user to communicate with the program in a way that the program and the user understands. Commands can be used to select options and start sections of the app. Whenever the program gives you an opportunity to type, that would be the program asking you to enter a command. 

## Inputting a Command
In order to input a command, the program has to be accepting user input. 
This will look something like this:
```
Welcome to the HTGA!
Type 'help' for a list of commands
▓
```
Once you see that square you know that the program is accepting user input. There what you would type is `help` and it would display a complete list of commands you are able to use with the program. You can enter anything here but if it is not a valid option or invalid the program will let you know in an understanding way...

## Command List
### Help
Usage: `help`  
Num of Options: `0`  
Description:  
This command will give you a complete list of all commands usable with the program. Every usable command will be displayed here unless it is a dev command or similar.  
  
### Credits
Usage: `credits`  
Num of Options: `0`  
Description:  
The **credits** command will list all of the people who are currently working on the program (right now its only me)  
  
### Exit
Usage: `exit` or `quit`  
Num of Options: `0`  
Description:  
This command is used to **exit** the program. I decided to have a little bit of fun with it because, well, it's my program.

### Javascript Playground
Usage: `jsplayground`  
Num of Options: `0`  
Description:  
**Javascript Playground** is a command that can be used to access the javascript playground site on the [hightide coolpage](https://hightide.coolpage.biz/home.html). This is a thing that is only available on Windows computers and Android phones at the moment but will soon be made available on linux machines (ubuntu, debian, mac, etc.)
  
### OS Name
Usage: `osname`  
Num of Options: `0`  
Description:  
This command is a very simple command that will get the name of the operating system you currently are using and output it in the console. Not very useful but cool to see that I can make things in c++

### Window
Usage: `window`  
Num of Options: `0`  
Description:  
This command is a command that is **only** available for use on **Windows** computers. This is because Windows has built in features for opening message box windows. I am currently trying to learn about doing it in Linux but it will take a while more. This command really only does one thing. That on thing is open a window with a message in it. Pretty simple but good for me learning about *c++* and *VBScript*.

### Pattern
Usage: `pattern <Pattern ID (Number)>`  
Num of Options: `1`  
Description:  
This command does nothing else but display a pattern in the console. You can specify the pattern that gets displayed with the _1_ attribute the command requires. 