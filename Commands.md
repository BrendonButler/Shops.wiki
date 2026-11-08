<h3 id="commands">Shop Commands</h3>

| Command | Subcommands                                                                                                                                                                 | Description                    |
|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------|
| /shop   | <ul><li>add</li><li>browse</li><li>buy</li><li>create</li><li>delete</li><li>deposit</li><li>sell</li><li>transfer</li><li>remove</li><li>update</li><li>withdraw</li></ul> | Interact with the current shop |
| /shops  |                                                                                                                                                                             | View the Shops version, commit and build number |

<h3 id="subcommands">Shop Subcommands</h3>

*To run a shop subcommand, type /shop \<subcommand\> \[ arguments... \]. <br>(Example: "/shop add emerald 5" will add 5 emeralds to the current shop)*

*In the arguments below, \<angle brackets\> are required, \[square brackets\] are optional, and \| separates choices. Shop subcommands can only be run by players.*

*The "current shop" is the store the player is standing in. If they aren't in a store, it's the [default store](Configuration#definitions) for their world, if one is set.*

| Subcommand | Arguments | Permission(s) | Description |
|------------|-----------|---------------|-------------|
| add | \<material\> \<quantity \| all\><br><br>\<material\> \<customer-buy-price\> \<customer-sell-price\> \<max-quantity\> \<quantity \| all\> | shops.cmd.add | Adds stock of an item that's already in the current shop, or adds a new item with its prices and maximum quantity |
| remove | \<material\> \[quantity \| all\] | shops.cmd.remove | Moves items from the current shop to the player's inventory. Leaving out the quantity removes the item from the shop entirely |
| update | \<material\> \<customer-buy-price \| customer-sell-price \| max-quantity\> \<value\><br><br>\<material\> infinite-quantity \<true \| false\><br><br>store-name \<name\><br><br>infinite-funds \<true \| false\><br><br>infinite-stock \<true \| false\><br><br>location \<x1\> \<y1\> \<z1\> \<x2\> \<y2\> \<z2\><br><br>location \<store \| world\> \<x1\> \<y1\> \<z1\> \<x2\> \<y2\> \<z2\><br><br>location \<store\> \<world\> \<x1\> \<y1\> \<z1\> \<x2\> \<y2\> \<z2\> | shops.cmd.update<br><br>Also, for infinite-funds: shops.update.inf-funds<br><br>For infinite-stock and infinite-quantity: shops.update.inf-stock<br><br>For location: shops.update.location | Updates an item or an attribute of a shop. All forms except location with a named store apply to the current shop. Setting infinite-quantity to true requires the item to have no stock |
| browse | \[page-number\] | shops.cmd.browse | Lists the items in the current shop with their prices, 10 per page. Defaults to page 1 |
| buy | \<material\> \[quantity\] | shops.cmd.buy | Buys items from the current shop, up to 2304 at a time. Leaving out the quantity shows the price without buying |
| sell | \<material\> \[quantity \| all\] | shops.cmd.sell | Sells items to the current shop, up to 2304 at a time. Leaving out the quantity shows the price without selling |
| create | \<name\><br><br>\<name\> \<x1\> \<y1\> \<z1\> \<x2\> \<y2\> \<z2\><br><br>\<name\> \<player\><br><br>\<name\> \<player\> \<x1\> \<y1\> \<z1\> \<x2\> \<y2\> \<z2\> | shops.cmd.create<br><br>Also, for \<player\>: shops.create.other-player | Creates a shop in the player's current world, subject to the [configured limits](Configuration#definitions). A shop created without coordinates has no location until one is set with update. \<player\> must be online, or be given as a UUID |
| delete | \<name \| uuid \| name~uuid\> \[-f \| -F\] | shops.cmd.delete | Deletes a shop and pays its balance to the player running the command. Stock is not returned, so use remove first to keep it. -f skips the inventory space check, and -F also skips paying out the balance |
| transfer | \<name \| uuid \| name~uuid\> \<player\> | shops.cmd.transfer | Transfers a shop to another player, subject to their store limit unless the sender is an operator. \<player\> must be online, or be given as a UUID |
| deposit | \<amount\> | shops.cmd.deposit | Deposits funds into the current shop. Only the shop's owner can do this |
| withdraw | \<amount \| all\> | shops.cmd.withdraw | Withdraws funds from the current shop. Only the shop's owner can do this |
