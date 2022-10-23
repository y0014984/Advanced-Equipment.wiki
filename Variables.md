# Namespace Computer
* `AE3_computer_mutex` (== `player` if in use, else `objNull`)
* `AE3_power_powerState` (== `1` if turned on, else `0`)
* `AE3_terminal` 
* `AE3_filesystem` (HASHMAP of filesystem objects with format `[_name, [_content, _owner, [[_ownerX,_ownerR,_ownerW],[_otherX,_otherR,_otherW]]]`)
* `AE3_Links` (HASHMAP of available commands with format `[_name, [_path, _description, _man]`)
* `AE3_Userlist` (HASHMAP of users with format `[_user, _pwd]`)
