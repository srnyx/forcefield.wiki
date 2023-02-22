# Commands

| Command                                      | Description                                                                                                  | Permission                    |
|:---------------------------------------------|:-------------------------------------------------------------------------------------------------------------|:------------------------------|
| `/forcefield reload`                         | Reloads the plugin (config and player data)                                                                  | `forcefield.command.reload`   |
| `/forcefield [toggle] [on/off] [<player>]`   | Toggles forcefield on/off                                                                                    | `forcefield.command.toggle`   |
| `/forcefield inverse [on/off] [<player>]`    | Toggles inverse forcefield on/off                                                                            | `forcefield.command.inverse`  |
| `/forcefield mobs [on/off] [<player>]`       | Toggles forcefield on/off for mobs                                                                           | `forcefield.command.mobs`     |
| `/forcefield blocks [on/off] [<player>]`     | Toggles forcefield on/off for blocks (**[Enabling forcefields for blocks](https://github.com/srnyx/forcefield/wiki/Enabling-forcefields-for-blocks)**) | `forcefield.command.blocks`   |
| `/forcefield radius [<number>] [<player>]`   | Sets the radius of the forcefield                                                                            | `forcefield.command.radius`   |
| `/forcefield strength [<number>] [<player>]` | Sets the strength of the forcefield                                                                          | `forcefield.command.strength` |
| `/forcefield special [<special>] [<player>]` | Toggles special forcefields                                                                                  | `forcefield.command.special`  |

# Permissions

| Permission                    | Description                                                                                     | Default |
|:------------------------------|:------------------------------------------------------------------------------------------------|:--------|
| `forcefield.bypass`           | Allows bypassing other players' forcefields                                                     | `op`    |
| `forcefield.others`           | Allows using the commands on other players                                                      | `op`    |
| `forcefield.special.SPECIAL`  | Allows using the specified special forcefield (**[Special forcefields](#special-forcefields)**) | `op`    |
| `forcefield.command`          | `/forcefield`                                                                                   | `op`    |
| `forcefield.command.reload`   | `/forcefield reload`                                                                            | `op`    |
| `forcefield.command.toggle`   | `/forcefield toggle`                                                                            | `op`    |
| `forcefield.command.inverse`  | `/forcefield inverse`                                                                           | `op`    |
| `forcefield.command.special`  | `/forcefield special`                                                                           | `op`    |
| `forcefield.command.mobs`     | `/forcefield mobs`                                                                              | `op`    |
| `forcefield.command.blocks`   | `/forcefield blocks` (**[Enabling forcefields for blocks](https://github.com/srnyx/forcefield/wiki/Enabling-forcefields-for-blocks)**)    | `false` |
| `forcefield.command.radius`   | `/forcefield radius`                                                                            | `op`    |
| `forcefield.command.strength` | `/forcefield strength`                                                                          | `op`    |