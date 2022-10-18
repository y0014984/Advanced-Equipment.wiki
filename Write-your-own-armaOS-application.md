If you add a file to a computer via the addFile module, you will be able to flag that file as code. Now you can set the file input to something like this. This example takes a text user input and uses the hint command to show a notification with that custom text.

```sqf
params['_computer', '_options'];
[_computer, 'input: '] call AE3_armaos_fnc_shell_stdout;
output = [_computer] call AE3_armaos_fnc_shell_stdin; hint output;
```

![Eden Editor showing addFile module with code example](https://raw.githubusercontent.com/y0014984/Advanced-Equipment/master/wiki/20221018144235_1.jpg)