# Namespace Computer
* `AE3_computer_mutex` (== `player` if in use, else `objNull`)
* `AE3_terminal` (HASHMAP of various terminal settings like:
   * `AE3_terminalLoginUser`
   * `AE3_terminalApplication` (STRING contains actual mode like `"LOGIN"`, `"PASSWORD"`, `"SHELL"` or `"INPUT"`)
   * `AE3_terminalPrompt` (STRING contains actual terminal prompt, like `"admin@armaOS:/home/admin/>"` or `LOGIN>` or `PASSWORD>`)
   * `AE3_terminalInputBuffer` (ARRAY)
   * `AE3_terminalBuffer` (ARRAY)
   * `AE3_terminalCursorLine` (NUMBER)
   * `AE3_terminalCursorPosition` (NUMBER)
   * `AE3_terminalMaxColumns` (NUMBER)
   * `AE3_terminalAllowedKeys` (HASHMAP of currently allowed keys for input into terminal as formatted strings with `format ["%1-%2-%3-%4", _key, _shift, _ctrl, _alt]`)
   * `AE3_terminalProcess` (???)
   * `AE3_terminalCommandHistory` (HASHMAP of STRING containg last commands, like `["cd /", "ls -l"]`)
* `AE3_filesystem` (HASHMAP of filesystem objects with format `[_name, [_content, _owner, [[_ownerX,_ownerR,_ownerW],[_otherX,_otherR,_otherW]]]`)
* `AE3_filepointer` (ARRAY of actual filepointer, like `["tmp", "subfolder1", "subfolder2"]`)
* `AE3_Links` (HASHMAP of available commands with format `[_name, [_path, _description, _man]`)
* `AE3_Userlist` (HASHMAP of users with format `[_user, _pwd]`)
* `AE3_ipAddress` (STRING containing IP address like `"127.0.0.1"`) (DEPRECATED?)
* `AE3_network_address`

# Namespace Power Devices
* `AE3_power_powerState` (== `1` if turned on, else `0`)
* `AE3_power_connectedDevices` (ARRAY of connected devices, like `[???]`)

# Namespace Display or Control
* `AE3_computer` (OBJECT referencing a computer)
