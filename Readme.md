<i>This file and all other saves and data files are located in `AppData\LocalLow\Orion Games\Ruthenium`.</i>

## <b>Table of Contents</b>
1. [Modification](https://github.com/kithywithy/Ruthenium/wiki/Readme#modification)
2. [User Permissions](https://github.com/kithywithy/Ruthenium/wiki/Readme#user_permissions)
3. [User Groups](https://github.com/kithywithy/Ruthenium/wiki/Readme#user_groups)

## Modification
To modify the game, open any .ruth file (located in the Data folder) in a text editor and change any values as you wish. However, note that modifications could cause the game to crash or stop working, so make sure to back up the game first. For debugging purposes, you can find and see what the game is doing by reading the debug.log file. You can always delete the file if it gets too large.

## User Permissions
Permissions for a user can be set by opening the permissions start tag and adding an end tag, similar in how the Username and Password appear in the file. You can then add in as many permissions that are available in the game.

### Permission List:
`User.Type.Permanent`, `User.Type.Hidden`, `Settings.See.Hidden`, `Settings.Manage.Self`, `Settings.Manage.Others`, `Permissions.Add.Self`, `Permissions.Remove.Self`, `Permissions.Add.Others`, `Permissions.Remove.Others`, `Notifications.Off`

## User Groups
UserGroups are simple groups that allow or restrict certain actions performed by the user, similar to user permissions. By default, only the UserGroups 'User' and 'Admin' exist. Users with the 'User' UserGroup are given basic permissions, while 'Admin' Users are given administrative permissions, such as deleting accounts, changing passwords, and so on.