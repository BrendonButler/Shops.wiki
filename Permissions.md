<h3 id="permissions">Permissions</h3>

Utilizing wildcard permissions (ex: shops.cmd.*) will allow you to quickly grant multiple permissions instead of having to include each individual permission.

The *Default* value indicates who has the permission without any further setup: `true` means every player, and `op` means server operators only. To grant a permission to other players or groups, or to remove one from them, use a permissions manager.

| Permission                | Default | Description                                                                                                                                                  |
|---------------------------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| shops.*                   | op      | Grants all `/shop` subcommands and the create and update sub permissions                                                                                     |
| shops.cmd.*               | op      | Grants access to all `/shop` subcommands                                                                                                                     |
| shops.create.*            | op      | Grants access to create sub permissions                                                                                                                      |
| shops.update.*            | op      | Grants access to set the location and infinite funds and stock in stores or per item                                                                         |
| shops.cmd.shops           | true    | Allows a player to view Shops info                                                                                                                           |
| shops.cmd.add             | op      | Allows a player to add items to the current store (see [add command](https://github.com/BrendonButler/Shops/wiki/Commands#shop-subcommands))                 |
| shops.cmd.remove          | op      | Allows a player to remove items from the current store (see [remove command](https://github.com/BrendonButler/Shops/wiki/Commands#shop-subcommands))         |
| shops.cmd.update          | op      | Allows a player to update items/shop attributes within a store (see [update command](https://github.com/BrendonButler/Shops/wiki/Commands#shop-subcommands)) |
| shops.cmd.browse          | true    | Allows a player to browse items in the current store (see [browse command](https://github.com/BrendonButler/Shops/wiki/Commands#shop-subcommands))           |
| shops.cmd.buy             | true    | Allows a player to buy from the current store (see [buy command](https://github.com/BrendonButler/Shops/wiki/Commands#shop-subcommands))                     |
| shops.cmd.sell            | true    | Allows a player to sell to the current store (see [sell command](https://github.com/BrendonButler/Shops/wiki/Commands#shop-subcommands))                     |
| shops.cmd.deposit         | op      | Allows a player to deposit funds to their store (see [deposit command](https://github.com/BrendonButler/Shops/wiki/Commands#shop-subcommands))               |
| shops.cmd.withdraw        | op      | Allows a player to withdraw funds from their store (see [withdraw command](https://github.com/BrendonButler/Shops/wiki/Commands#shop-subcommands))           |
| shops.cmd.create          | op      | Allows a player to create a store (see [create command](https://github.com/BrendonButler/Shops/wiki/Commands#shop-subcommands))                              |
| shops.cmd.delete          | op      | Allows a player to delete a store (see [delete command](https://github.com/BrendonButler/Shops/wiki/Commands#shop-subcommands))                              |
| shops.cmd.transfer        | op      | Allows a player to transfer a store to another player (see [transfer command](https://github.com/BrendonButler/Shops/wiki/Commands#shop-subcommands))        |
| shops.create.other-player | op      | Allows a player to create stores for other players                                                                                                           |
| shops.update.inf-funds    | op      | Allows a player to update the infinite funds flag                                                                                                            |
| shops.update.inf-stock    | op      | Allows a player to update the infinite stock flag                                                                                                            |
| shops.update.location     | op      | Allows a player to update the location of a store                                                                                                            |