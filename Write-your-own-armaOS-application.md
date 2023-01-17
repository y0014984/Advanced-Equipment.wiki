# Creating your armaOS application

If you add a file to a computer via the addFile module, you will be able to flag that file as code. Now you can set the file input to something like this. This example takes a user text input and uses the Arma 3 `hint` command to display a notification with that custom text.

You can stop every running, active program or command by pressing CTRL+C

```sqf
params["_computer", "_options", "_commandName"];
[_computer, "input: "] call AE3_armaos_fnc_shell_stdout;
output = [_computer] call AE3_armaos_fnc_shell_stdin; hint output;
```

![Eden Editor showing addFile module with code example](https://raw.githubusercontent.com/y0014984/Advanced-Equipment/master/wiki/20221018144235_1.jpg)

In Arma you can execute the file like in this screenshot.

![armaOS stdin and stdout example](https://raw.githubusercontent.com/y0014984/Advanced-Equipment/master/wiki/20221018145217_1.jpg)

# Adding a parser of options and arguments

