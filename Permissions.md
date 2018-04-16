# <b>Permissions</b>

## <b>Table of Contents</b>
1. [Permissions](https://github.com/KithM/Ruthenium/wiki/Permissions)
    1. [User Type](https://github.com/KithM/Ruthenium/wiki/Permissions#user-type)
    1. [Settings](https://github.com/KithM/Ruthenium/wiki/Permissions#settings)
    1. [Permission Management](https://github.com/KithM/Ruthenium/wiki/Permissions#permission-management)
    1. [Group](https://github.com/KithM/Ruthenium/wiki/Permissions#group)
    1. [Notifications](https://github.com/KithM/Ruthenium/wiki/Permissions#notifications)
1. [Formatting Permissions](https://github.com/KithM/Ruthenium/wiki/Permissions#formatting-permissions)
    1. [Adding Permissions](https://github.com/KithM/Ruthenium/wiki/Permissions#adding-permissions-within-the-xml-file)

### User Type
| Permission | Description |
| --- | --- |
| `user.type.permanent` | Permanent users cannot be deleted, regardless of having `settings.manage.self` |
| `user.type.hidden` | Hidden users are not displayed in the user database unless the viewing user has `settings.see.hidden` |

### Settings
| Permission | Description |
| --- | --- |
| `settings.see.hidden` | Allows the user to see all users, regardless of having `user.type.hidden` |
| `settings.manage.self` | Allows the user to change their own <i>username</i>, <i>password</i>, and delete their account |
| `settings.manage.others` | Planned for future implementation |

### Permission Management
| Permission | Description |
| --- | --- |
| `permissions.add.self` | Allows the user to add permissions to their own account |
| `permissions.add.others` | Allows the user to add permissions to the selected user's account |
| `permissions.remove.self` | Allows the user to remove permissions from their own account |
| `permissions.remove.others` | Allows the user to remove permissions from the selected user's account |

### Group
| Permission | Description |
| --- | --- |
| `group.promote` | Allows the user to promote another user to Admin |
| `group.demote` | Allows the user to demote another user to User | 

### Notifications
| Permission | Description |
| --- | --- |
| `notifications.off` | Hide all notifications for the current user, excluding warning prompts |

# <b>Formatting Permissions</b>
In most cases, permissions can be tricky to deal with. To properly format your permissions within the `data.ruth` file, make sure the file is opened with a XML compatible text program, such as <i>NotePad++</i>, as it will make editing the file much more fluent and easier to understand. 

When you first start the game, or your `data.ruth` file is absent, a new one will be created. Opening the file will reveal formatted text in tags, which appear as: `<tag>` (opening) and `</tag>` (closing). Their contents appear within the tags such as in either of the following ways: 

```xml
<tag>text</tag>
```

```xml
<tag>
text
</tag>
```

The default `data.ruth` file contains two users, the first which has the <i>username</i> of `default` and <i>password</i> of `password` and second with the <i>username</i> of `admin` and <i>password</i> of `password`. The file will be laid out as follows: 

```xml
<?xml version="1.0" encoding="utf-16"?>
<Game update="0.1.409">
  <User>
    <Username>default</Username>
    <Password>password</Password>
    <Bio>This user does not have a bio.</Bio>
    <UserGroup>User</UserGroup>
    <Permissions />
  </User>
  <User>
    <Username>admin</Username>
    <Password>password</Password>
    <Bio>This user does not have a bio.</Bio>
    <UserGroup>Admin</UserGroup>
    <Permissions>
      <Permission>permissions.add.self</Permission>
      <Permission>permissions.remove.self</Permission>
      <Permission>permissions.add.others</Permission>
      <Permission>permissions.remove.others</Permission>
    </Permissions>
  </User>
</Game>
```

Notice how since the permissions are empty, the game saves the permissions as a <i>self-closing tag</i>, or as an empty tag with no content. 

<b>There are multiple ways to add permissions</b> to a user.
1. You may add permissions within the game (this required the user to already have the permissions `permissions.add.self`
1. You may add permissions outside of the game (directly editing the `data.ruth` file)
1. You may both add permissions outside of the game and within the game in any order

## Adding Permissions within the XML file
Permissions are read similarly to the way the `username`, `password`, `bio`, and `usergroup` are laid out. <b>Change the permissions tag to a starting tag and add an ending tag</b>. For each permission you want to add, <b>create a new starting and end tag `Permission`</b>. Then, you may add as many permissions as you wish. After that, the file should look like this:

```xml
<?xml version="1.0" encoding="utf-16"?>
<Game update="0.1.406">
  <User>
    <Username>default</Username>
    <Password>password</Password>
    <Bio>This user does not have a bio.</Bio>
    <UserGroup>User</UserGroup>
    <Permissions>
        <Permission>settings.manage.self</Permission>
        <Permission>permissions.add.self</Permission>
    </Permissions>
  </User>
</Game>
```

