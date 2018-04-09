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