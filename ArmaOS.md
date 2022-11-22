# AE3 Computer
![20221122115132_1_crop](https://user-images.githubusercontent.com/50139270/203297206-1b067b4d-4ae2-448c-95f2-67ea1a78896f.png)

First you need to power on the Computer via ACE3 Interaction. If it's a laptop, you first need to open it. Then you can access armaOS via ACE3 Interaction.

![armaOS-Startup-Procedure](https://user-images.githubusercontent.com/50139270/203300052-ce4c09be-f1f3-42a4-b428-705e0e10541d.png)

# Terminal
You can access every computer by using the terminal. This is a basic text-based command interface. Type `help` to get a list of availble commands. Type `man <command>` to get a basic description of the individual command. You can't quit the terminal by hitting ESC key. Instead use the exit button in the lower right corner. 

Beside this button is a button to toggle through the available keyboard layouts. Due to technical reasons the set keyboard layout is not synced to your real world keyboard layout. You can set your default keyboard layout in the user related CBA settings for Advanced Equipment 3.

The terminal title bar shows the battery state. If you want to shutdown the computer or activate the standby function, use the corresponding terminal commands `shutdown` and `standby`. Or you could leave the UI by hitting the exit button and use the ACE3 "turn off" or "standby" interaction options.

You can access the recently used commands with the up and down arrow keys or by typing the `history` command.

# Authentication
To get access to a computer, you need to login with username and password, either directly or via ssh from another computer. The local users are assigned in Eden Editor via the addUser Module. You will need one Module for each user on the computer. You need to define a username and a password. Don't forget to connect the module to the computer.

![Eden Editor showing add user module settings](https://raw.githubusercontent.com/y0014984/Advanced-Equipment/master/wiki/20220121161950_1.jpg)

While logged into the computer, you can logout every time by typing the `logout` command.

# Commands
ArmaOS supports a variety of commands. Some of them are very familiar to linux users, some are a little bit different. All of them have basic functionality. See this list for all available commands and their function.

| command  | status | usage | function |
| --- | --- | --- | --- |
| cd  | implemented | `cd <directory>` | change the current working directory  |
| chat  | re-work | `chat <ip address>` | chat with another computer |
| clear | implemented | `clear` | clear the terminal window/output buffer |
| date | implemented | `date` | prints ingame date and time |
| history | implemented | `history` | prints latest used command lines |
| ipconfig | re-work | `ipconfig` | prints current ip adresses of the computer |
| logout | implemented | `logout` | logs you out of the computer |
| ls | implemented | `ls` or `ls <directory>` | lists contents of directories |
| man | implemented | `man <command>` | prints informations about given command |
| mv | implemented | `mv <source> <destination>` | moves or renames files |
| ping | re-work | `ping <ip address>` | tests if ip address is reachable |
| print | implemented | `print <file>` | prints the content of a textfile |
| rm | implemented | `rm <file>` | removes/deletes a file |
| shutdown | implemented | `shutdown` | shuts down the computer |
| standby | implemented | `standby` | activates computers standby mode |
| edit | planned | `edit <file>` | texteditor for text files |
| reboot | planned | `reboot` | rebooting the computer |
| hostname | planned | `hostname` or `hostname <ip address>` | print computers dns name |
| ssh | planned | `ssh <ip address>` | log into another computer on the network |
| find | planned | `find <text>` | find a file by filename or file content |
| chuser | planned | `chuser <username>` | change the actual user |


![ArmaOS Terminal commands](https://raw.githubusercontent.com/y0014984/Advanced-Equipment/master/wiki/20220121180929_1.jpg)

# Permissions
The file location in the base filesystem decides about the permissions to access an individual file oder folder. See the filesystem list for further informations. The exact implementation isn't decided yet. Perhaps there will be detailed file permissions.

# Filesystem
Every computer starts with a basic filesystem, that means some folders in the root directory. See the list below. Every additional file that the mission creator or the player wants to have on the computer has to be put on the computer by using the add file Eden Editor Module or by creating the file live while in game.

| folder/directory | permissions | usage |
| --- | --- | --- |
| /bin/ | root and users | comtains user commands |
| /sbin/ | root | comtains essential system commands |
| /home/ | root (users in subfolders) | contains subfolders for avery local user |
| /root/ | root | home directory of the root user |
| /mnt/ | root and users | contains mountpoints for external filesystems |
| /tmp/ | root and users | comtains temporary files, that are deleted upon reboot |

Perhaps there will other kinds of filesystems like on usb sticks. They wont have the default folders but you will still be able to create, delete, rename oder move files and folders. 

# Eden Editor Modules
## add file Module
For every additional file thar you want to add to a computer, you need one add file Eden Editor Module, that is connected to the computer. In the module settings you define the path/filename, the content and the fileowner. There will be a global function, that allows you to add files by script. Here's an example (not yet implemented).

```sqf
private _computer = cursorObject;
private _fullFilePath = "/home/user1/desktop/secret.txt";
private _content = "My darkest secret is black.";
private _owner = "user1";

private _result = [_computer, _fullFilePath, _content, _owner] call AE3_filesystem_addFileToComputer;
```

If the user does not exist before the file is created, the command will fail. Check the `_result` variable for the success status. If the file already exists the command will also fail (Or the file will be overwritten. This isn't decided yet).

## add user Module
There will be only one default user on every computer, that is the root user. Besides that every additional user must be created on the device by using the add user Eden Editor Module and syncing it to the computer. If you want to add additional users on startup or on runtime, use code like in this example (not yet implemented).

```sqf
private _computer = cursorObject;
private _username = "user1";
private _password = "keepersfinders";

private _result = [_computer, _fullFilePath, _content, _owner] call AE3_filesystem_addUserToComputer;
```

![Eden Editor showing add file module settings](https://raw.githubusercontent.com/y0014984/Advanced-Equipment/master/wiki/20220121180807_1.jpg)

For every added user a home folder in the /home/ directory will be automatically created. If the user already exists, the command fails or the user will be replaced. (Isn't decided yet.) Always check `_result` for the success status.
