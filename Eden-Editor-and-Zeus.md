# Introduction
Advanced Equipment for Arma 3 supports Eden Editor and Zeus. In both cases you can place assets and modules. Also you can connect modules to assets. In each case the way how to handle it varies slightly.

# Eden Editor
Some Advanced Equipment assets have custom Eden Editor Attributes, like power level (laptop, battery, solar panel) or fuel level (all generators). You can change them. The asset will start with the given level into the mission.

![Eden-Editor-Attribute-Power-Level](https://github.com/y0014984/Advanced-Equipment/assets/50139270/496e2410-a314-4090-8d20-95bd2876085d)

![Eden-Editor-Attribute-Fuel-Level](https://github.com/y0014984/Advanced-Equipment/assets/50139270/bfff65a1-52c0-4feb-a502-efff67aa3988)

## Eden Editor Attributes

## Modules
Advanced Equipment uses multiple modules to allow manipulating the starting conditions of the assets, see this screenshot. 

![Eden-Editor-Modules](https://github.com/y0014984/Advanced-Equipment/assets/50139270/748bc88c-23c9-4b48-9d76-b2b139548f6d)

### addUser
When syncing the addUser module to a computer (the laptop for example), you will be able to log into this computer with the given username and password. 

If you use `root` as username, this will enable the `root` user. The `root` user is the most powerful user and can do everything ignoring the current permissions on files and directories.

![Eden-Editor-Module-Add-User](https://github.com/y0014984/Advanced-Equipment/assets/50139270/db6819af-2b48-474c-88b0-7d54e823e05e)

https://github.com/y0014984/Advanced-Equipment/assets/50139270/98016bb6-c97b-4d2e-a741-bc46c9f22ab6

### addFile
When syncing the addFile module to a computer (the laptop for example), the configured file will be added to the computers filesystem. If the path to the file (it's parent folders) does not exist then it will be created. The file content is text unless you don't check "is code?". In this case don't forget to define the 'execute' permissions for owner and others. The file owner does not necessesarily need to be an existing user, but the owner permissions are related to this user. The user can be created on a later point in time. Optionally, you can enable encryption. Choose the encryption algorithm to your liking ,for example caesar or columnar. Check that the given key (which ist the password) meets the requirements of the chosen algorithm. The caesar algorithm for example needs a number between 1 and 26 whereas the the columnar algorithm accepts all characters but has a minimal length of 2 characters.

See addUser module on how to sync a module to a computer.

![Eden-Editor-Module-Add-File](https://github.com/y0014984/Advanced-Equipment/assets/50139270/887baff4-6d2c-41a1-92d0-c63917369eb3)

### addDir
When syncing the addDir module to a computer (the laptop for example), the configured directory will be added to the computers filesystem. If the path to the directory (it's parent folders) does not exist then it will be created. The directory owner does not necessesarily need to be an existing user, but the owner permissions are related to this user. The user can be created on a later point in time. Keep in mind while configuring the permissions, that a user (as owner or as everyone) needs the 'execute' permission to enter the directory and the 'read' permission to list it's contents.

See addUser module on how to sync a module to a computer.

![Eden-Editor-Module-Add-Directory](https://github.com/y0014984/Advanced-Equipment/assets/50139270/c5558240-9d32-4f4b-91ca-dbbc8ff6bb3e)

### addGames
When syncing the addGames module to a computer (the laptop for example), the selected games (currently only `snake` but perhaps more in the future) will be added to the computer. Just type `snake` in the armaOS terminal and hit enter. This will start the game. The game is also listed as a filesystem object in the `/games` directory.

See addUser module on how to sync a module to a computer.

![Eden-Editor-Module-Add-Games](https://github.com/y0014984/Advanced-Equipment/assets/50139270/5007fa9e-ac84-4681-9ea9-7fc04a4c0e11)

### addSecurityCommands
When syncing the addSecurityCommands module to a computer (the laptop for example), the selected commands (currently only `crypto` and `crack` but perhaps more in the future) will be added to the computer. The [this](https://github.com/y0014984/Advanced-Equipment/wiki/armaOS-Commands) article on how to use these commands. The commands are also listed as filesystem objects in the `/bin` directory.

See addUser module on how to sync a module to a computer.

![Eden-Editor-Module-Add-Security-Commands](https://github.com/y0014984/Advanced-Equipment/assets/50139270/1855d38c-31de-405e-87f7-64bc81c46d38)

## Eden Editor Connections
These connections are custom connections and differ from the common syncing method, see the Screenshot and the video. Rightclick on a asset. Then select connect and the one of the two AE3 connection types (power or network). These connections have different colors. You will get error messages if a connection is not allowed, for example has the wrong direction or you try to connect unsupported assets for that connection type. The connection will be removed automatically.

![Eden-Editor-Connections](https://github.com/y0014984/Advanced-Equipment/assets/50139270/51d54de7-d646-4090-8ae6-ac66b10e3e13)

https://github.com/y0014984/Advanced-Equipment/assets/50139270/aa82f537-b2cc-4966-9efb-fe3d77dff197

# Zeus
