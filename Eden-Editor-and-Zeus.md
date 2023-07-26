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
When syncing the addUser module to a computer (the laptop for example), the configured file will be added to the computers filesystem. If the path to the file (it's parent folders) does not exist then it will be created. The file content is text unless you don't check "is code?". In this case don't forget to define the 'execute' permissions for owner and others. The file owner does not necessesarily need to be an existing user, but the owner permissions are related to this user. The user can be created on a later point in time. Optionally, you can enable encryption. Choose the encryption algorithm to your liking ,for example caesar or columnar. Check that the given key (which ist the password) meets the requirements of the chosen algorithm. The caesar algorithm for example needs a number between 1 and 26 whereas the the columnar algorithm accepts all characters but has a minimal length of 2 characters.

![Eden-Editor-Module-Add-File](https://github.com/y0014984/Advanced-Equipment/assets/50139270/887baff4-6d2c-41a1-92d0-c63917369eb3)

### addDir

### addGames

### addSecurityCommands

## Eden Editor Connections