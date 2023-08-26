<h3 id="permissions">Permissions</h3>

Utilizing wildcard permissions (ex: shops.cmd.*) will allow you to quickly grant multiple permissions instead of having to include each individual permission.

The *Default* value indicates whether players will have the permission by default. If default is true or op, and you'd like to remove the permission from a player or a group, a permissions manager should be able to disallow the specific permissions.

| Permission                | Default | Description                                                                                                                                                  |
|---------------------------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| shops.*                   | false   | Grants all Shops permissions                                                                                                                                 |
| shops.cmd.*               | false   | Grants access to all non-default commands                                                                                                                    |
| shops.create.*            | false   | Grants access to create sub permissions                                                                                                                      |
| shops.update.*            | false   | Grants access to set the location and infinite funds and stock in stores or per item                                                                         |
| shops.cmd.shops           | true    | Allows a player to view Shops info                                                                                                                           |
| shops.cmd.add             | false   | Allows a player to add items to their store (see [add command](https://github.com/MrSparkzz/Shops/wiki/Commands#shop-subcommands))                           |
| shops.cmd.remove          | false   | Allows a player to remove items from their store (see [remove command](https://github.com/MrSparkzz/Shops/wiki/Commands#shop-subcommands))                   |
| shops.cmd.update          | false   | Allows a player to update items/shop attributes within their store (see [update command](https://github.com/MrSparkzz/Shops/wiki/Commands#shop-subcommands)) |
| shops.cmd.browse          | true    | Allows a player to browse items in the current store (see [browse command](https://github.com/MrSparkzz/Shops/wiki/Commands#shop-subcommands))               |
| shops.cmd.buy             | true    | Allows a player to buy from the current store (see [buy command](https://github.com/MrSparkzz/Shops/wiki/Commands#shop-subcommands))                         |
| shops.cmd.sell            | true    | Allows a player to sell to the current store (see [sell command](https://github.com/MrSparkzz/Shops/wiki/Commands#shop-subcommands))                         |
| shops.cmd.deposit         | false   | Allows a player to deposit funds to their store (see [deposit command](https://github.com/MrSparkzz/Shops/wiki/Commands#shop-subcommands))                   |
| shops.cmd.withdraw        | false   | Allows a player to withdraw funds from their store (see [withdraw command](https://github.com/MrSparkzz/Shops/wiki/Commands#shop-subcommands))               |
| shops.cmd.create          | false   | Allows a player to create a store (see [create command](https://github.com/MrSparkzz/Shops/wiki/Commands#shop-subcommands))                                  |
| shops.cmd.delete          | false   | Allows a player to delete their store (see [delete command](https://github.com/MrSparkzz/Shops/wiki/Commands#shop-subcommands))                              |
| shops.cmd.transfer        | false   | Allows a player to transfer their store to another player (see [transfer command](https://github.com/MrSparkzz/Shops/wiki/Commands#shop-subcommands))        |
| shops.create.other-player | op      | Allows a player to create stores for other players                                                                                                           |
| shops.update.inf-funds    | op      | Allows a player to update the infinite funds flag                                                                                                            |
| shops.update.inf-stock    | op      | Allows a player to update the infinite stock flag                                                                                                            |
| shops.update.location     | op      | Allows a player to update the location of their store                                                                                                        |