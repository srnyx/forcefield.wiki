# Commands

| Command                                      | Description                                                                    | Permission                    |
|:---------------------------------------------|:-------------------------------------------------------------------------------|:------------------------------|
| `/forcefield reload`                         | Reloads the plugin (config and player data)                                    | `forcefield.command.reload`   |
| `/forcefield [toggle] [on/off] [<player>]`   | Toggles forcefield on/off                                                      | `forcefield.command.toggle`   |
| `/forcefield inverse [on/off] [<player>]`    | Toggles inverse forcefield on/off                                              | `forcefield.command.inverse`  |
| `/forcefield mobs [on/off] [<player>]`       | Toggles forcefield on/off for mobs                                             | `forcefield.command.mobs`     |
| `/forcefield blocks [on/off] [<player>]`     | Toggles forcefield on/off for blocks (**[[Enabling forcefields for blocks]]**) | `forcefield.command.blocks`   |
| `/forcefield radius [<number>] [<player>]`   | Sets the radius of the forcefield                                              | `forcefield.command.radius`   |
| `/forcefield strength [<number>] [<player>]` | Sets the strength of the forcefield                                            | `forcefield.command.strength` |
| `/forcefield special [<special>] [<player>]` | Toggles special forcefields                                                    | `forcefield.command.special`  |

# Permissions

| Permission                    | Description                                                                                 | Default |
|:------------------------------|:--------------------------------------------------------------------------------------------|:--------|
| `forcefield.bypass`           | Allows bypassing other players' forcefields                                                 | `op`    |
| `forcefield.others`           | Allows using the commands on other players                                                  | `op`    |
| `forcefield.special.SPECIAL`  | Allows using the specified special forcefield (**[[Special forcefields]]**)                 | `op`    |
| `forcefield.command`          | Allows access to the base command                                                           | `op`    |
| `forcefield.command.reload`   | Allows access to reload the plugin (config and player data)                                 | `op`    |
| `forcefield.command.toggle`   | Allows access to toggle the forcefield                                                      | `op`    |
| `forcefield.command.inverse`  | Allows access to toggle the inverse forcefield                                              | `op`    |
| `forcefield.command.mobs`     | Allows access to toggle the forcefield for mobs                                             | `op`    |
| `forcefield.command.blocks`   | Allows access to toggle the forcefield for blocks (**[[Enabling forcefields for blocks]]**) | `false` |
| `forcefield.command.radius`   | Allows access to change the radius of the forcefield                                        | `op`    |
| `forcefield.command.strength` | Allows access to change the strength of the forcefield                                      | `op`    |
| `forcefield.command.special`  | Allows access to change the special forcefield type                                         | `op`    |