# Namespace Computer
* `AE3_computer_mutex` (== `player` if in use, else `objNull`)
* `AE3_terminal` (HASHMAP of various terminal settings like:
   * `AE3_terminalComputer` (OBJECT referencing the computer, the current terminal is running on)
   * `AE3_terminalLoginUser`
   * `AE3_terminalApplication` (STRING contains actual mode like `"LOGIN"`, `"PASSWORD"`, `"SHELL"` or `"INPUT"`)
   * `AE3_terminalPrompt` (STRING contains actual terminal prompt, like `"admin@armaOS:/home/admin/>"` or `LOGIN>` or `PASSWORD>`)
   * `AE3_terminalInputBuffer` (ARRAY)
   * `AE3_terminalBuffer` (ARRAY)
   * `AE3_terminalBufferVisable` (ARRAY)
   * `AE3_terminalCursorLine` (NUMBER)
   * `AE3_terminalCursorPosition` (NUMBER)
   * `AE3_terminalScrollPosition` (NUMBER)
   * `AE3_terminalMaxRows` (NUMBER)
   * `AE3_terminalMaxColumns` (NUMBER)
   * `AE3_terminalAllowedKeys` (HASHMAP of currently allowed keys for input into terminal as formatted strings with `format ["%1-%2-%3-%4", _key, _shift, _ctrl, _alt]`)
   * `AE3_terminalProcess` (???)
   * `AE3_terminalCommandHistory` (HASHMAP of STRING containg last commands, like `["cd /", "ls -l"]`)
   * `AE3_terminalCommandHistoryIndex` (NUMBER)
   * `AE3_terminalOutput` (OBJECT referencing the current ui control for output)
* `AE3_filesystem` (HASHMAP of filesystem objects with format `[_name, [_content, _owner, [[_ownerX,_ownerR,_ownerW],[_otherX,_otherR,_otherW]]]`)
* `AE3_filepointer` (ARRAY of actual filepointer, like `["tmp", "subfolder1", "subfolder2"]`)
* `AE3_Links` (HASHMAP of available commands with format `[_name, [_path, _description, _man]`)
* `AE3_Userlist` (HASHMAP of users with format `[_user, _pwd]`)
* `AE3_ipAddress` (STRING containing IP address like `"127.0.0.1"`) (DEPRECATED?)
* `AE3_network_address`
* `AE3_terminalKeyboardLayout` (STRING defining current keyboard layout, like `"US"` or `"DE"`) >> should be migrated into AE3_terminal

# Namespace Power Devices
* `AE3_power_powerState` (== `1` if turned on, `0` if turned off `2` if on standby)
* `AE3_power_connectedDevices` (ARRAY of connected devices, like `[???]`)
* `AE3_power_internal` (OBJECT referencing current internal battery or `false` if not existing)

# Namespace Display/Dialog or Control
* `AE3_computer` (OBJECT referencing a computer)
* `AE3_handleUpdateBatteryStatus` (SCRIPTHANDLE referencing the update battery status script, that is running in a while loop)

# uiNamespace
* `AE3_activeEquipment`
* `AE3_animationMain`
* `AE3_animationModifiedShift`
* `AE3_animationModifiedCtrl`
* `AE3_animationModifiedAlt`
