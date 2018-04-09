# <b>Permissions</b>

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
| `permissions.add.others` | Planned for future implementation |
| `permissions.remove.self` | Allows the user to remove permissions from their own account |
| `permissions.remove.others` | Planned for future implementation |

### Notifications
| Permission | Description |
| --- | --- |
| `notifications.off` | Hide all notifications, excluding warning prompts |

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

The default `data.ruth` file only contains one user, which has the <i>username</i> of `default` and <i>password</i> of `password`. The file will be laid out as follows: 

```xml
<?xml version="1.0" encoding="utf-16"?>
<Game update="0.1.406">
  <User>
    <Username>default</Username>
    <Password>password</Password>
    <Bio>This user does not have a bio.</Bio>
    <UserGroup>User</UserGroup>
    <Permissions />
  </User>
</Game>
```