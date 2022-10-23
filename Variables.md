# Namespace Computer
* `AE3_computer_mutex` (== `player` if in use, else `objNull`)
* `AE3_terminal` (HASHMAP of various settings like `AE3_terminalLoginUser`, 
* `AE3_filesystem` (HASHMAP of filesystem objects with format `[_name, [_content, _owner, [[_ownerX,_ownerR,_ownerW],[_otherX,_otherR,_otherW]]]`)
* `AE3_filepointer` (ARRAY of actual filepointer, like `["tmp", "subfolder1", "subfolder2"]`)
* `AE3_Links` (HASHMAP of available commands with format `[_name, [_path, _description, _man]`)
* `AE3_Userlist` (HASHMAP of users with format `[_user, _pwd]`)
* `AE3_ipAddress` (STRING containing IP address like `"127.0.0.1"`)

# Namespace Power Devices
* `AE3_power_powerState` (== `1` if turned on, else `0`)
* `AE3_power_connectedDevices` (ARRAY of connected devices, like `[???]`)
