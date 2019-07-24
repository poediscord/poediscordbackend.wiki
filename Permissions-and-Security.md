## Setting user permissions
User permissions should be based on their roles in discord. The system should allow us to map bot permissions to actual roles in discord. When a mods roles change the backend needs to get that ASAP as a high priority message. Meaning these messages in the MQ should be processed first.

We have both individual roles on discord like `Edit Bans` `Edit Roles` `Manage Messages`. We also have more general roles intended to for members to tag us with such as `Chat-Moderator`. We can either give each command a permission name that shows up on the role options list that would have to be granted to relevent roles. In theory we could have a hard coded internal role id that the site lets us map to an actual discord role, however that would make the [Lesser Permissions](#lesser-permissions) code more complex.

We can also config some userid's as bot admins ofc, to protect us from errors. These should generally be in a read only form like a config file or something so they cant be removed easily by bugs/malicious individuals.

### Lesser permissions
Some commands will be permitted to be used by 'non mods' in custom roles. For example exiles and tooldevs. Thus we would have the ability to map some commands over to dynamic roles. This includes custom commands generated and updated in server like !leagues, !vague, !resists and so on.