<h3 id="commands">Shop Commands</h3>

| Command | Subcommands                                                                                                                                                                 | Description                    |
|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------|
| /shop   | <ul><li>add</li><li>browse</li><li>buy</li><li>create</li><li>delete</li><li>deposit</li><li>sell</li><li>transfer</li><li>remove</li><li>update</li><li>withdraw</li></ul> | Interact with the current shop |
| /shops  |                                                                                                                                                                             | View the Shops plugin info     |

<h3 id="subcommands">Shop Subcommands</h3>

*To run a shop subcommand, type /shop \<subcommand\> \[ arguments... \]. <br>(Example: "/shop add emerald 5" will add 5 emeralds to the current shop)*

| Subcommand | Arguments                                                                                                                                           | Permission(s)      | Description                                                   |
|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|---------------------------------------------------------------|
| add        | \<material\> \[ \<quantity\> \| all ]<br><br>\<material\> \<customer-buy-price\> \<customer-sell-price\> \<max-quantity\> \[ \<quantity\> \| all \] | shops.cmd.add      | Allows a player to add items to their shop                    |
| remove     | \<material\> \[ \<quantity\> \| all \]                                                                                                              | shops.cmd.remove   | Allows a player to remove items from their shop               |
| update     | \[ \<material\> \| \<shop-name\> \| \<infinite-funds\> \| \<infinite-stock\> \]                                                                     | shops.cmd.update   | Allows a player to update items/shop attributes in their shop |
| browse     | \<page-number\>                                                                                                                                     | shops.cmd.browse   | Allows a player to browse items within the current shop       |
| buy        | \<material\> \[\<quantity\>\]                                                                                                                       | shops.cmd.buy      | Allows a player to buy items from the current shop            |
| sell       | \<material\> \[ \<quantity\> \| all \]                                                                                                              | shops.cmd.sell     | Allows a player to sell items to the current shop             |
| create     | \<name\>                                                                                                                                            | shops.cmd.create   | Allows a player to create a shop                              |
| delete     | \[ \<name\> \| \<uuid\> \| \<name\>~\<uuid\> \]                                                                                                     | shops.cmd.delete   | Allows a player to delete a shop                              |
| transfer   | \[ \<name\> \| \<uuid\> \| \<name\>~\<uuid\> \] \<player\>                                                                                          | shops.cmd.transfer | Allows a player to transfer a shop to another player          |
| deposit    | \<amount\>                                                                                                                                          | shops.cmd.deposit  | Allows a player to deposit funds into their shop              |
| withdraw   | \[ \<amount\> \| all \]                                                                                                                             | shops.cmd.withdraw | Allows a player to withdraw funds from their shop             |
